/* eslint-disable vars-on-top, quotes */
const api = require('./server/routes/api');
const bodyParser = require('body-parser');
const config = require('config');
const constants = require('constants');
const dot = require('dot-object');
const express = require('express');
const fs = require('fs');
const helmet = require('helmet');
const https = require('https');
const ioRedis = require('ioredis');
const path = require('path');
const proxy = require('express-http-proxy');
const Q = require('q');
// const redis = require('redis');
const reports = require('./server/routes/reports');
const request = require('request');
const session = require('express-session');
const spawn = require('child_process').spawn;
const tls = require('tls');
const unzip = require('unzip');
const url = require('url');
const uuidv4 = require('uuid/v4');
const zip = require('zip');

const RedisStore = require('connect-redis')(session);

tls.CLIENT_RENEG_LIMIT = 0;
tls.CLIENT_RENEG_WINDOW = 1 / 0;

var app = express();

var remoteConfig;

var init = function () {
  // var client = redis.createClient(remoteConfig.session.redisConfig.port, remoteConfig.session.redisConfig.host);
  var client = new ioRedis({
    sentinels: remoteConfig.session.ioRedisConfig.sentinels,
    name: remoteConfig.session.ioRedisConfig.name,
    password: fs.readFileSync('/run/secrets/redis_password', 'utf8').replace('\n', '')
  });

  var formData = Object.assign({}, remoteConfig.microservices.oauth.formData);

  if (process.env.NODE_ENV == 'qa') {
    require('appdynamics').profile({
      accountAccessKey: fs.readFileSync('/run/secrets/app_dynamic_ac_access_key', 'utf8').replace('\n', ''),
      tierName: 'GEMS-UI',
      nodeName: process.env.HOSTNAME // The controller will automatically append the node name with a unique number
    });
  }

  if (process.env.NODE_ENV.includes("production")) {
    require('appdynamics').profile({
      accountAccessKey: fs.readFileSync('/run/secrets/app_dynamic_ac_access_key', 'utf8').replace('\n', ''),
      tierName: 'GEMS-UI',
      nodeName: process.env.HOSTNAME, // The controller will automatically append the node name with a unique number
      proxyHost: process.env.HTTP_PROXY_HOST,
      proxyPort: process.env.HTTP_PROXY_PORT
    });
  }

  var myLogger = function (req, res, next) {
    // console.log('LOGGER', req.body, req.headers, req.query);
    // Handle Logs better from here
    next();
  }

  app.use(myLogger);

  app.use(bodyParser.json({
    limit: '50mb'
  })); // support json encoded bodies

  app.use(bodyParser.urlencoded({
    parameterLimit: 1000000,
    limit: '50mb',
    extended: true
  })); // support encoded bodies

  app.use((req, res, next) => {
    req.peerCertificate = req.socket.getPeerCertificate(true);

    if (req.headers['x-nginx-ssl-dn']) {
      let tuples = req.headers['x-nginx-ssl-dn'].split(',');

      if(!req.peerCertificate.subject) {
        req.peerCertificate.subject = {};
      }

      tuples.forEach((tuple) => {
        let items = tuple.split('=');
        let key = items[0];
        let value = items[1];

        req.peerCertificate.subject[key] = value;
      }); 
    }

    next();
  });

  var cors = function (req, resp) {
    var origin = req.headers.origin;

    // allow all environments to pass throught temporarily, will remove later
    if (origin) {
      if (/dev|sit|qa/.test(process.env.NODE_ENV) || origin.endsWith(remoteConfig.cors.domainSuffix)) {
        // for development, allow all origin
        // other environment, only allow origin with .melco-resorts.com as suffixS
        resp.header('Access-Control-Allow-Origin', origin);
        resp.header('Access-Control-Allow-Methods', 'OPTIONS, GET, HEAD, PUT, PATCH, POST, DELETE');
        resp.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept, x-sid, end-point-domain, allowstationidinput, stationid, env');
        resp.header('Access-Control-Max-Age', 60);

        return true;
      } else {
        return false;
      }
    } else {
      return true;
    }
  }

  app.use(function (req, resp, next) {
    if (cors(req, resp)) {
      next();
    } else {
      resp.status(401).end();
    }
  });

  app.options('*', function (req, resp) {
    if (cors(req, resp)) {
      resp.status(200).end();
    } else {
      resp.status(401).end();
    }
  });

  // Extend this route for custom purposes.
  app.use('/api', api);

  app.use('/reports', reports);

  app.set('views', __dirname + '/views');
  app.engine('html', require('ejs').renderFile);

  // Use the session middleware
  app.use(session({
    store: new RedisStore({
      'client': client
    }),
    secret: remoteConfig.session.secret, // this will be changed to a much more dynamic key
    resave: true,
    saveUninitialized: true,
    cookie: {
      secure: true,
      sid: '',
      maxAge: 300 * 1000 // 5 minutes for now.
    }
  }));

  // Point static path to dist
  app.use(express.static(path.join(__dirname, 'dist')));

  // To protect the express endpoints from casual attacks.
  app.use(helmet());

  // Get Access Token
  var getAccessToken = function (req, res, next) {
    try {
      // Parse SID from header
      let sid = req.headers['x-sid'];

      if (typeof sid == 'undefined' || !sid) {
        // Not Authenticated
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Invalid Token'
        });
      }

      // Get all keys for the SID from storage
      client.hgetall(sid, function (err, obj) {
        if (!obj || !obj.jti) {
          // Not Authenticated if the SID doesn't have any object stored
          return res.status(401).json({
            'isAuthenticated': false,
            'message': 'Invalid Token'
          });
        }

        // Current DateTime
        var now = new Date();
        var tokenExpiresOn = new Date(obj.expiresOn);

        if (tokenExpiresOn.getTime() < (now.getTime() + 300000)) {
          // ExpiresOn is Passed current Time
          // Data To get new Token
          // Get new token
          console.log('For new token..!');
          var data = {
            headers: {
              'Authorization': remoteConfig.microservices.oauth.authorizationDigest
            },
            method: 'POST',
            json: true,
            url: remoteConfig.microservices.oauth.tokenURL,
            formData: {
              'client_id': remoteConfig.microservices.oauth.formData.client_id,
              'client_secret': remoteConfig.microservices.oauth.formData.client_secret,
              'grant_type': 'refresh_token',
              'refresh_token': obj.refresh_token
            }
          }

          request.post(data, function (err, httpResponse, body) {
            if (err || httpResponse.statusCode != 200) {
              return res.status(401).json({
                'isAuthenticated': false,
                'message': 'Invalid Token'
              });
            } else {
              // Current API hit Time + (Expires Time (Will be coming in Seconds)*1000)
              var bodyData =  JSON.parse(body);
              bodyData.expiresOn = new Date(now.getTime() + (1000 * bodyData.expires_in));

              client.hmset(sid, bodyData, function (err, res) {
                // New acccess token obtained
                console.log('New acccess token obtained');
                // set the access token expiry time to 60 mins later
                client.expire(sid, remoteConfig.expiryTime.access_token);
              });

              next();
            }
          });
        } else {
          // set the access token expiry time to 60 mins later
          client.expire(sid, remoteConfig.expiryTime.access_token);

          req.headers['Authorization'] = 'Bearer ' + obj.access_token;
          next();
        }
        // Check method ends
      });
    } catch (err) {
      console.log('[getAccessToken] error: ' + err);
      return res.status(401).json({
        'isAuthenticated': false,
        'message': 'Invalid Token'
      });
    }
  }

  // Check Permissions
  let getPermissions = (req, res) => {
    let sid = req.headers['x-sid'];

    client.hgetall(sid, function (err, obj) {
      if (!obj || !obj.jti) {
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Your current session is expired, please login again.'
        });
      }

      let options = {
        method: 'GET',
        json: true,
        headers: {
          Authorization: 'Bearer ' + obj.access_token
        },
        url: remoteConfig.microservices.permissions
      }

      // Disable Permission Check
      var disablePermissionCall = false;

      if (disablePermissionCall) {
        return res.status(200).json({
          'success': 'SUCCESS',
          'isSupervisor': true,
          'message': 'Authenticated Successfully'
        });
      } else
        request.get(options, function (err, response, body) {
          if (err) {
            return res.status(err.statusCode || 500).json(err.body || {
              message: 'Error Occured.',
              data: err
            });
          }

          return res.status(response.statusCode).json(body);
        });
    });
  }

  // Remove Session
  let removeSession = (req, res) => {
    let sid = req.headers['x-sid'];

    if (typeof sid != 'undefined') {
      client.del(sid);
    }

    req.session.destroy();

    return res.status(200).json({
      'data': sid,
      'message': 'Session Cleared'
    });
  }

  var signupSecret = fs.readFileSync('/run/secrets/signup_secret', 'utf8').replace('\n', '');

  var deviceAuthen = function (req, res, next) {
    var cert;

    try {
      cert = req.peerCertificate;
    } catch (e) {
      console.log(e);
    }

    let allowStationIdInput = req.headers['allowstationidinput'];
    let isInvalidCert = !cert || !Object.keys(cert).length;
    let stationId = req.headers['stationid'];

    if (allowStationIdInput && allowStationIdInput == signupSecret) {
      // Do nothing
    } else if (isInvalidCert && (remoteConfig.enforceCert || !stationId)) {
      return res.status(401).json({
        'isAuthenticated': false,
        'message': 'Unauthorized Device.'
      });
    }

    req.headers['X-GEMS-Console-ID'] = isInvalidCert ? '' : cert.subject.CN.toString('base64');
    req.headers['X-GEMS-Station-ID'] = stationId;

    next();
  }

  app.use('/embedToken', getAccessToken, deviceAuthen, (req, res, next) => {
    return proxy('localhost', {
      https: req.get('end-point-domain').startsWith("https://"),
      decorateRequest: function (proxyReq, originalReq) {
        let portNo = (originalReq.headers['end-point-domain'].indexOf('https://') !== -1) ? '443' : '80';
        let endpoint = originalReq.headers['end-point-domain'].replace('http://', '').replace('https://', '');

        let endpointArr = endpoint.split('/');
        let domainArr = endpointArr.shift().split(':');

        proxyReq.hostname = domainArr[0];
        proxyReq.port = (domainArr.length < 2) ? portNo : domainArr[1];
        proxyReq.path = '/' + endpointArr.join('/');

        delete originalReq.headers['end-point-domain'];
        delete proxyReq.headers['origin'];
        return proxyReq;
      }
    })(req, res, next);
  });

  app.use('/embedTokenWithUpload', getAccessToken, deviceAuthen, function (req, res) {
    let endpoint = req.headers['end-point-domain'];
    delete req.headers['end-point-domain'];

    req.pipe(request(endpoint)).pipe(res);
  });

  app.post('/cageDetail', getAccessToken, deviceAuthen, function (req, res) {
    var responseData = {};
    var uuid = uuidv4();

    client.hmset(uuid, req.body, function (err, res) {
      console.log('[cageDetail] client.hmset: ', err, res);
    });

    responseData.uuid = uuid;

    res.send({
      'uuid': uuid
    });
  });

  app.post('/logoff', removeSession);

  app.post('/permissions', getAccessToken, getPermissions);

  app.get('/token', function (req, res) {
    let sid = req.headers['x-sid'];

    if (typeof sid == 'undefined') {
      // Not Authenticated
      return res.status(401).json({
        'isAuthenticated': false,
        'message': 'Invalid Token'
      });
    }

    client.hgetall(sid, function (err, obj) {
      if (!obj || !obj.jti) {
        // Not Authenticated if the SID doesn't have any object stored
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Invalid Token'
        });
      } else {
        return res.status(200).json({
          'isAuthenticated': true,
          'message': 'Valid Token'
        });
      }
    });
  });

  app.get('/auth', getAccessToken, deviceAuthen, (req, res) => {
    console.log('/auth input', req.peerCertificate, req.headers['x-nginx-ssl-dn']);

    res.set('Authorization', req.headers.Authorization);
    res.set('X-GEMS-Console-ID', req.headers['X-GEMS-Console-ID']);
    res.set('X-GEMS-Station-ID', req.headers['X-GEMS-Station-ID']);

    console.log('/auth output', req.headers.Authorization, req.headers['X-GEMS-Console-ID'], req.headers['X-GEMS-Station-ID']);

    return res.status(200).json({
      'isAuthenticated': true,
      'message': 'Valid Token'
    });
  });

  app.use('/pxy/upload/:endpoint(*+)', getAccessToken, deviceAuthen, function (req, res) {
    // Find apiPrefix to map the actual domain. Note - endpoint should also specify environment and service name. e.g. /pxy/upload/qa/patron/api/patron-mgnt/v1
    var match = req.params.endpoint.match('(.*?)/(.*?)/(.*)')

    // match[1] = environment, i.e. dev, sit, qa ...
    // match[2] = service name, i.e. patron, itadmin ...
    let domain = remoteConfig.endpointDomains[match[2]];
    let actualApiEndpoint = match[3]

    // TODO rount to new domain
    let destination = domain + actualApiEndpoint;

    req.pipe(request(destination)).pipe(res);
  });

  app.post('/menuProfile', getAccessToken, function (req, res) {
    let sid = req.headers['x-sid'];

    client.hgetall(sid, function (err, obj) {
      if (!obj || !obj.jti) {
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Your current session is expired, please login again.'
        });
      }

      let options = {
        method: 'POST',
        url: remoteConfig.microservices.menuProfile,
        headers: {
          Authorization: 'Bearer ' + obj.access_token,
          'cache-control': 'no-cache',
          'content-type': 'application/json'
        },
        body: req.body,
        json: true
      }

      request(options, function (err, response, body) {
        if (err) {
          return res.status(err.statusCode || 500).json(err.body || []);
        }

        if (body && body.data) {
          return res.status(200).json(body.data);
        } else {
          return res.status(response.statusCode).json(body);
        }
      });
    });
  });

  app.get('/resources/*', function (request, response) {
    console.log('GET file: ' + __dirname + url.parse(request.url).pathname);
    var filePath = decodeURI(__dirname + url.parse(request.url).pathname);

    var fileStat = fs.stat(filePath, function (err, stats) {
      if (err) {
        response.writeHead(404);
        response.end();
        return null;
      }

      response.writeHead(200, {
        'Content-Type': 'text/plain',
        'Content-Length': stats.size
      });

      var stream = fs.createReadStream(filePath);

      stream.on('data', function (chunk) {
        response.write(chunk);
      });

      stream.on('end', function () {
        response.end();
      });

      stream.on('error', function () {
        response.end();
      });
    });
  });

  app.get('/vik', function (req, res) {
    // check the timestamp of vik resource is latest or not
    console.log(req.session.vikversion ? req.session.vikversion : 'no past vikversion');
    request.get('http://techrefresh-storage-api/api/storage/v1/vikversion', function (error, response, body) {
      var latestVikVersion = body;

      if (response.statusCode == 200) {
        if (req.session.vikversion == undefined || (req.session.vikversion && latestVikVersion > req.session.vikversion)) {
          var fileUrl = 'http://techrefresh-storage-api/api/storage/v1/vik';
          var output = __dirname + '/vik-resource.zip';
          var dir = __dirname + '/resources';

          request.get(fileUrl)
            .on('error', function (error) {
              res.end('ERROR get ZIP File failed');
            })
            .pipe(fs.createWriteStream(output))
            .on('close', function () {
              fs.exists(output, function (exists) {
                if (exists) {
                  if (!fs.existsSync(dir)) {
                    fs.mkdirSync(dir);
                    fs.createReadStream(output).pipe(unzip.Extract({
                      path: __dirname + '/resources'
                    }));

                    req.session.vikversion = latestVikVersion;
                    console.log('Vik resources updated, now the version is ' + latestVikVersion);

                    res.end('SUCCESS ZIP File extracted');
                  } else {
                    rimraf(dir, function () {
                      console.log('old resources removed.');
                      fs.mkdirSync(dir);
                      fs.createReadStream(output).pipe(unzip.Extract({
                        path: __dirname + '/resources'
                      }));

                      req.session.vikversion = latestVikVersion;
                      console.log('Vik resources updated, now the version is ' + latestVikVersion);

                      res.end('SUCCESS ZIP File extracted');
                    });
                  }
                } else {
                  res.writeHead(400, {
                    'Content-Type': 'text/plain'
                  });

                  res.end('ERROR can not download the ZIP File');
                }
              });
            });
        } else {
          console.log('do nothing');
          res.end('Checked, the vik resources version is the latest');
        }
      } else {
        res.end('ERROR get vik version failed');
      }
    }).on('error', function (error) {
      res.end('ERROR get vik version failed');
    });
  });

  function returnSupervisor(options, req, res, name) {
    request.get(options, function (err, response, permissionsBody) {
      if (err) {
        return res.status(err.statusCode || 500).json(err.body || {
          message: 'Error Occured.',
          data: err
        });
      }

      var responseData = {};
      var responseStatus = 401;

      // Authentication
      if (response.statusCode === 200) {
        responseStatus = 200;
        // User authentication was success
        responseData.status = 'SUCCESS';

        var resourcePermissions = [];
        var rolePermissions = permissionsBody['data']['rolePermissions'];

        if (rolePermissions && rolePermissions.push) {
          for (var rolePermission of rolePermissions) {
            if (rolePermission.resourcePermissions && rolePermission.resourcePermissions.push) {
              resourcePermissions = resourcePermissions.concat(rolePermission.resourcePermissions);
            }
          }
        }

        // Set Default Value to not supervisor user.
        responseData.isSupervisor = false;
        responseData.message = 'No Supervisor Privilages for the user';

        if (resourcePermissions.length > 0) {
          // check if contain the required permission
          if (req.body.requiredPermission) {
            if (resourcePermissions.some((perimission) => perimission && perimission.id === req.body.requiredPermission)) {
              responseData.isSupervisor = true;
              responseData.message = 'Authenticated Successfully';
              responseData.user = response.body.data.user;
              responseData.name = name;
            }
          } else {
            // no specific permission required
            responseData.isSupervisor = true;
            responseData.message = 'Authenticated Successfully';
            responseData.user = response.body.data.user;
            responseData.name = name;
          }
        }
      } else {
        // User credentials are invalid and not authenticated
        responseStatus = 200;
        responseData.status = 'FAILED';
        responseData.isSupervisor = false;
        responseData.message = 'User is not a supervisor or equivalent.';
      }

      return res.status(responseStatus).json(responseData);
    });
  }

  // Supervisor Login
  app.post('/supervisorAccess', function (req, finalRes) {
    let requestBody = req.body;

    if (typeof requestBody.username == 'undefined' || typeof requestBody.password == 'undefined') {
      return finalRes.status(401).json({
        'isAuthenticated': false,
        'message': 'Invalid message body, please dont send post body as form data, just use url encoded body parameter'
      });
    }

    formData.username = requestBody.username;
    formData.password = requestBody.password;

    request.post({
      headers: {
        'Authorization': remoteConfig.microservices.oauth.authorizationDigest
      },
      url: remoteConfig.microservices.oauth.tokenURL,
      formData: formData
    }, (err, res, tokenBody) => {
      var token = JSON.parse(tokenBody);
      var name = token.name;

      let options = {
        method: 'GET',
        json: true,
        headers: {
          Authorization: 'Bearer ' + token.access_token
        },
        url: remoteConfig.microservices.permissions
      }

      // Check if User Login SuccessFull
      if (token.error) {
        return finalRes.status(200).json({
          'status': 'FAILED',
          'isSupervisor': false,
          'message': token.error_description
        });
      }

      returnSupervisor(options, req, finalRes, name);
    });
  });

  // User Login
  app.post('/access', function (req, res) {
    var requestBody = req.body;

    if (typeof requestBody.username == 'undefined' || typeof requestBody.password == 'undefined') {
      console.error('Invalid Request Body'); // change this message during production to make it more generic than specific.
      return res.status(401).json({
        'isAuthenticated': false,
        'message': 'Error - OAUTH server is unhappy about the credentials :)'
      });
    }

    formData.username = requestBody.username;
    formData.password = requestBody.password;
    formData.station = requestBody.station;

    request.post({
      headers: {
        'Authorization': remoteConfig.microservices.oauth.authorizationDigest
      },
      url: remoteConfig.microservices.oauth.tokenURL,
      formData: formData
    }, function optionalCallback(err, httpResponse, body) {
      if (err || httpResponse.statusCode != 200) {
        var bodyData = typeof body == 'string' ? JSON.parse(body) : null;
        console.error('Error - OAUTH server is unhappy about the credentials :) ', err);
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Error - OAUTH server is unhappy about the credentials :)',
          'error_description': bodyData ? bodyData.error_description : ''
        });
      }

      var bodyData = JSON.parse(body);
      req.session.sid = bodyData.jti;

      var callback = () => {
        var now = new Date();
        // Current Time + (Expires Time (Will be coming in Seconds)*1000)
        bodyData.expiresOn = new Date(now.getTime() + (1000 * bodyData.expires_in));

        var response = {
          'isAuthenticated': true,
          'sid': bodyData.jti,
          'userName': bodyData.displayName,
          'userID': bodyData.name,
          'userDepartmentID': bodyData.department,
          'stationID': stationId
        }

        if (req.body.isSupervisor) {
          // do nothing for now
          response.isSupervisorAuthenticated = true;
        } else {
          // Session is set with access token object in the redis cluster.
          client.hmset(bodyData.jti, bodyData, function (err, res) {
            console.log('[access] client.hmset: ', err, res);
            // set the access token expiry time to 60 mins later
            client.expire(response.sid, remoteConfig.expiryTime.access_token);
          });
        }

        request.get({
          headers: {
            'Authorization': 'Bearer ' + bodyData.access_token
          },
          url: remoteConfig.microservices.permissions
        }, function optionalCallback(err, httpResponse, body) {
          if (err || httpResponse.statusCode != 200) {
            console.error('Error - Unable to obtain permission resources ', err);
            return res.status(401).json({
              'isAuthenticated': false,
              'message': 'Error - Unable to obtain permission resources'
            });
          }

          var permissionBodyData = JSON.parse(body);
          response['permissionObj'] = permissionBodyData.data;

          if (!response.userName) {
            response['userName'] = '';
          }

          return res.status(200).json(response);
        });
      }

      try {
        var cert = req.peerCertificate;
      } catch (e) {
        console.log(e);
      }

      var itadminPath = remoteConfig.endpointDomains.itadmin + 'api/itadmin/v1';

      var isInvalidCert = !cert || !Object.keys(cert).length;
      var stationId = formData.station;

      if (isInvalidCert && !stationId) {
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Unauthorized Device.'
        });
      } else if (isInvalidCert) {
        request.get({
          // headers: {
          //   'Authorization': 'Bearer ' + bodyData.access_token
          // },
          url: itadminPath + '/device/queryByStationId/' + stationId
        }, function optionalCallback(err, httpResponse, body) {
          if (err || httpResponse.statusCode != 200) {
            console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
            return res.status(httpResponse.statusCode).json({
              'isAuthenticated': false,
              'message': 'Unable to obtain device by station ID: ' + stationId
            });
          }

          if (httpResponse.statusCode == 200 && JSON.parse(body).payload && JSON.parse(body).payload.length == 0) {
            return res.status(401).json({
              'isAuthenticated': false,
              'message': 'Unable to obtain device by station ID: ' + stationId
            });
          }

          callback();
        });
      } else {
        var consoleId = req.peerCertificate.subject.CN.toString('base64');

        request.get({
          // headers: {
          //   'Authorization': 'Bearer ' + bodyData.access_token
          // },
          url: itadminPath + '/device/queryByConsoleId/' + consoleId
        }, function optionalCallback(err, httpResponse, body) {
          if (err || httpResponse.statusCode != 200) {
            console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
            return res.status(httpResponse.statusCode).json({
              'isAuthenticated': false,
              'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
            });
          }

          var responseBody = JSON.parse(body);

          if (responseBody.payload && responseBody.payload.length) {
            stationId = responseBody.payload[0].stationId;
            callback();
          } else {
            return res.status(401).json({
              'isAuthenticated': false,
              'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
            });
          }
        });
      }
    });
  });

  // User Login by x-sid
  app.post('/accessBySid', function (req, res) {
    var requestBody = req.body;

    // Get all keys for the SID from storage
    client.hgetall(requestBody.sid, function (err, obj) {
      if (!obj || !obj.jti) {
        // Not Authenticated if the SID doesn't have any object stored
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Invalid Token'
        });
      }

      var bodyData = obj;
      req.session.sid = bodyData.jti;

      var now = new Date();
      // Current Time + (Expires Time (Will be coming in Seconds)*1000)
      bodyData.expiresOn = new Date(now.getTime() + (1000 * bodyData.expires_in));

      var response = {
        'isAuthenticated': true,
        'sid': bodyData.jti,
        'userName': bodyData.displayName,
        'userID': bodyData.name,
        'userDepartmentID': bodyData.department,
        'stationID': requestBody.station
      }

      if (req.body.isSupervisor) {
        // do nothing for now
        response.isSupervisorAuthenticated = true;
      } else {
        // Session is set with access token object in the redis cluster.
        client.hmset(bodyData.jti, bodyData, function (err, res) {
          console.log('[accessBySid] client.hmset: ', err, res);
          // set the access token expiry time to 60 mins later
          client.expire(response.sid, remoteConfig.expiryTime.access_token);
        });
      }

      request.get({
        headers: {
          'Authorization': 'Bearer ' + bodyData.access_token
        },
        url: remoteConfig.microservices.permissions
      }, function optionalCallback(err, httpResponse, body) {
        if (err || httpResponse.statusCode != 200) {
          console.error('Error - Unable to obtain permission resources ', err);
          return res.status(401).json({
            'isAuthenticated': false,
            'message': 'Error - Unable to obtain permission resources'
          });
        }

        var permissionBodyData = JSON.parse(body);
        response['permissionObj'] = permissionBodyData.data;

        if (!response.userName) {
          response['userName'] = '';
        }

        return res.status(200).json(response);
      });
    });
  });

  app.post('/convertPdf', function (req, res) {
    request.post({
      url: 'http://techrefresh-gems-pdf-nodejs:9000/convertPdf',
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: req.body,
      json: true
    }, function (err, httpResponse, body) {
      if (err) {
        res.contentType('application/json');
        return res.status(500).json(err);
      } else {
        res.contentType('application/json');
        return res.status(httpResponse.statusCode).json(body);
      }
    });
  });

  app.post('/savePdf', function (req, res) {
    request.post({
      url: 'http://techrefresh-gems-pdf-nodejs:9000/savePdf',
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: req.body,
      json: true
    }, function (err, httpResponse, body) {
      if (err) {
        res.contentType('application/json');
        return res.status(500).json(err);
      } else {
        res.contentType('application/json');
        return res.status(httpResponse.statusCode).json(body);
      }
    });
  });

  app.post('/printPdf', getAccessToken, function (req, res) {
    request.post({
      url: 'http://techrefresh-gems-pdf-nodejs:9000/printPdf',
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': req.headers.Authorization
      },
      body: req.body,
      json: true
    }, function (err, httpResponse, body) {
      if (err) {
        res.contentType('application/json');
        return res.status(500).json(err);
      } else {
        res.contentType('application/json');
        return res.status(httpResponse.statusCode).json(body);
      }
    });
  });

  app.post('/ftpPatronPhoto', function (req, res) {
    console.log('ftpPatronPhoto');
    console.log(req);

    var pdfData = req.body.message;
    var htmlStrings = [];
    var htmlstring = `
          <html>
          <head>
              <meta charset='UTF-8'>
              <title>Print tab</title>
              <style>
              </style>
          </head>
          <body>` + pdfData + `</body>
          </html>`;

    htmlStrings.push(encodeURIComponent(htmlstring));

    for (var i = 0; i < htmlStrings.length; i++) {
      htmlStrings[i] = decodeURIComponent(htmlStrings[i]);
    }

    var printCount = 0;
    var errors = '';
    var dir = 'ftpPatronPhoto';

    if (!fs.existsSync(dir)) {
      fs.mkdirSync(dir);
    }

    var jobCount = 0;
    convertPDF(jobCount);

    function convertPDF(jobCount) {
      var uuid = req.body.user;
      var htmlFile = dir + '/registration_' + uuid + '.html';
      var pdfFile = dir + '/registration_' + uuid + '.pdf';

      // Write htmlString to an HTML file
      fs.writeFile(htmlFile, htmlStrings[jobCount], function (err) {
        if (err) {
          return console.log('Unable to write file: ' + err);
        }
      });
    }

    res.end(JSON.stringify({
      name: 'Printed PDF'
    }));
  });

  app.get('/client', function (req, res) {
    // Obtain certificate details
    try {
      var cert = req.peerCertificate;
    } catch (e) {
      console.log(e);
    }

    if (!cert || !Object.keys(cert).length) {
      // Handle the bizarre and probably not-real case that a certificate was
      // validated but we can't actually inspect it
      return res.status(401).send('Certificate information could not be retrieved.');
    }

    res.contentType('application/json');
    res.send({
      'cid': cert.subject.CN.toString('base64')
    });
  });

  app.get('/stationId', function (req, res) {
    // Obtain certificate details
    try {
      var cert = req.peerCertificate;
    } catch (e) {
      console.log(e);
    }

    let itadminPath = remoteConfig.endpointDomains.itadmin + 'api/itadmin/v1';

    let allowStationIdInput = req.headers['allowstationidinput'];
    let isInvalidCert = !cert || !Object.keys(cert).length;

    if (allowStationIdInput && allowStationIdInput == signupSecret) {
      return res.status(200).json({
        'stationId': ''
      });
    } else if (isInvalidCert) {
      if (remoteConfig.enforceCert) {
        // Handle the bizarre and probably not-real case that a certificate was
        // validated but we can't actually inspect it
        return res.status(401).json({
          'isAuthenticated': false,
          'message': 'Unauthorized Device.'
        });
      } else {
        return res.status(200).json({
          'stationId': ''
        });
      }
    } else {
      var consoleId = req.peerCertificate.subject.CN.toString('base64');

      request.get({
        // headers: {
        //   'Authorization': req.headers.Authorization
        // },
        url: itadminPath + '/device/queryByConsoleId/' + consoleId
      }, function optionalCallback(err, httpResponse, body) {
        res.contentType('application/json');

        if (err || httpResponse.statusCode != 200) {
          console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
          return res.status(httpResponse.statusCode).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
          });
        }

        var responseBody = JSON.parse(body);

        if (responseBody.payload && responseBody.payload.length) {
          return res.status(200).json({
            'stationId': responseBody.payload[0].stationId
          });
        } else {
          return res.status(401).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
          });
        }
      });
    }
  });

  app.get('/device', getAccessToken, function (req, res) {
    var cert;

    try {
      cert = req.peerCertificate;
    } catch (e) {
      console.log(e);
    }

    let itadminPath = remoteConfig.endpointDomains.itadmin + 'api/itadmin/v1';

    let allowStationIdInput = req.headers['allowstationidinput'];
    let isInvalidCert = !cert || !Object.keys(cert).length;
    let stationId = req.headers['stationid'];

    if (allowStationIdInput && allowStationIdInput == signupSecret) {
      request.get({
        // headers: {
        //   'Authorization': req.headers.Authorization
        // },
        url: itadminPath + '/device/queryByStationId/' + stationId
      }, function optionalCallback(err, httpResponse, body) {
        res.contentType('application/json');

        if (err || httpResponse.statusCode != 200) {
          console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
          return res.status(httpResponse.statusCode).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by station ID: ' + stationId
          });
        }

        return res.status(200).json(JSON.parse(body).payload);
      });
    } else if (isInvalidCert && (remoteConfig.enforceCert || !stationId)) {
      return res.status(401).json({
        'isAuthenticated': false,
        'message': 'Unauthorized Device.'
      });
    } else if (isInvalidCert) {
      request.get({
        // headers: {
        //   'Authorization': req.headers.Authorization
        // },
        url: itadminPath + '/device/queryByStationId/' + stationId
      }, function optionalCallback(err, httpResponse, body) {
        res.contentType('application/json');

        if (err || httpResponse.statusCode != 200) {
          console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
          return res.status(httpResponse.statusCode).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by station ID: ' + stationId
          });
        }

        return res.status(200).json(JSON.parse(body).payload);
      });
    } else {
      var consoleId = req.peerCertificate.subject.CN.toString('base64');

      request.get({
        // headers: {
        //   'Authorization': req.headers.Authorization
        // },
        url: itadminPath + '/device/queryByConsoleId/' + consoleId
      }, function optionalCallback(err, httpResponse, body) {
        res.contentType('application/json');

        if (err || httpResponse.statusCode != 200) {
          console.error('Error - Unable to obtain device with status error code: ' + httpResponse.statusCode, err);
          return res.status(httpResponse.statusCode).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
          });
        }

        var responseBody = JSON.parse(body);

        if (responseBody.payload && responseBody.payload.length) {
          return res.status(200).json(responseBody.payload);
        } else {
          return res.status(401).json({
            'isAuthenticated': false,
            'message': 'Unable to obtain device by console ID: ' + cert.subject.CN.toString('base64')
          });
        }
      });
    }
  });

  app.get('/environment', (req, res) => {
    return res.status(200).json({
      'environment': process.env.NODE_ENV
    });
  });

  app.get('/health', (req, res) => {
    console.log(`Health check from ${req.ip}`)
    return res.status(200).json({
      'status': 'UP'
    });
  });

  // Catch all other routes and return 404
  app.get('/*', (req, res) => {
    return res.status(404).json({
      'message': 404
    });
  });

  const port = process.env.PORT || remoteConfig.expressServer.port;

  // app.listen(port, function () {
  //   console.log('App Started on PORT ' + port);
  // });

  var keyLocation = '/run/secrets/melco-resorts-ca-key';
  var certLocation = '/run/secrets/melco-resorts-ca-pem';

  var tlsOptions = {
    key: fs.readFileSync(keyLocation),
    cert: fs.readFileSync(certLocation),
    requestCert: true,
    rejectUnauthorized: false
  }

  https.createServer(tlsOptions, app).listen(8443, function () {
    console.log('App HTTPS Started on PORT ' + 8443);
    console.log('SSL cert location: ' + certLocation);
  });
}

request.get({
  // url: 'http://10.58.4.11:8098/techrefresh-nodejs-dev/nodejs/techrefresh'
  url: 'http://techrefresh-config-server/techrefresh-nodejs-' + process.env.NODE_ENV + '/nodejs' + (process.env.NODE_ENV.includes("production") ? 'marketing' : 'techrefresh')
}, function (err, httpResponse, body) {
  if (err || !body) {
    console.log('Use local config file');
    remoteConfig = config;
  } else {
    const configObj = JSON.parse(body);

    if (configObj.propertySources[0].name.indexOf('techrefresh-nodejs-' + (process.env.NODE_ENV || 'dev') + '.yml') != -1) {
      remoteConfig = dot.object(configObj.propertySources[0].source);
      console.log(remoteConfig);
    } else {
      console.log('Use local config file');
      remoteConfig = config;
    }
  }

  init();
});