const api = require('./server/routes/api');
const bodyParser = require('body-parser');
const config = require("config");
const dot = require("dot-object");
const express = require('express');
const fs = require('fs');
const helmet = require('helmet');
const path = require('path');
const phantom = require('phantom');
const http = require('http');
const request = require('request');
const spawn = require('child_process').spawn;
const url = require('url');
const uuidv4 = require('uuid/v4');
const zip = require('zip');

var app = express();

var remoteConfig;

var init = function () {
  var myLogger = function (req, res, next) {
    // console.log('LOGGER', req.body, req.headers, req.query);
    // Handle Logs better from here
    next();
  }

  app.use(myLogger)

  app.use(bodyParser.json({
    limit: '50mb'
  })); // support json encoded bodies

  app.use(bodyParser.urlencoded({
    parameterLimit: 100000,
    limit: '50mb',
    extended: true
  })); // support encoded bodies

  // To protect the express endpoints from casual attacks.
  app.use(helmet());

  app.post('/convertPdf', function (req, res) {
    console.log('Going to convert pdf');
    var pageWidth = req.body.pageWidth;
    var pageHeight = req.body.pageHeight;
    var htmlStrings = req.body.htmlStrings;

    for (var i = 0; i < htmlStrings.length; i++) {
      htmlStrings[i] = decodeURIComponent(htmlStrings[i]);
    }

    var dir = 'convertjobs';

    if (!fs.existsSync(dir)) {
      fs.mkdirSync(dir);
    }

    var jobCount = 0;
    var bArray = [];

    convertPDF();

    function convertPDF() {
      var uuid = uuidv4();
      console.log('Converting job: ' + uuid);
      var htmlFile = dir + '/printslip_' + uuid + '.html';
      var pdfFile = dir + '/printslip_' + uuid + '.pdf';

      if (jobCount < htmlStrings.length) {
        // Write htmlString to an HTML file
        fs.writeFile(htmlFile, htmlStrings[jobCount], function (err) {
          if (err) return console.log('Unable to write file: ' + err);
        });

        // Use Phantom to convert HTML to PDF
        var _ph, _page, _outObj;
        phantom.create().then((ph) => {
          _ph = ph;
          return _ph.createPage();
        }).then((page) => {
          _page = page;
          return _page.open(htmlFile);
        }).then((status) => {
          return _page.property('content')
        }).then((content) => {
          _page.property('paperSize', {
            width: pageWidth,
            height: pageHeight
          });

          _page.render(pdfFile).then((temp) => {
            // Read PDF data to call print service
            fs.readFile(pdfFile, function (err, data) {
              if (err) return console.log('Unable to read file: ' + err);

              bArray.push(Array.from(new Uint8Array(data)));

              // Delete the temporary files
              fs.unlink(htmlFile, function (err) {
                if (err) return console.log('Unable to delete HTML file: ' + err);
              });

              fs.unlink(pdfFile, function (err) {
                if (err) return console.log('Unable to delete PDF file: ' + err);
              });

              // Self-call next print job
              console.log('jobCount: ' + jobCount);
              console.log('htmlStrings.length: ' + htmlStrings.length);

              jobCount++;
              convertPDF(jobCount);
            });
          });

          var promise = _page.close();
          promise.then(() => {
            _ph.exit();
          });
        }).catch((e) => {
          console.log(e);
          if (_page) {
            var promise = _page.close();
            promise.then(() => {
              _ph && _ph.exit();
            });
          } else {
            _ph && _ph.exit();
          }
        });
      } else {
        // Output byteArray
        return res.status(200).json({
          'bArray': bArray
        });
      }
    }
  });

  app.post('/savePdf', function (req, res) {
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
    var dir = 'mobilesignup';

    if (!fs.existsSync(dir)) {
      fs.mkdirSync(dir);
    }

    if (!fs.existsSync(dir + '/' + req.body.property)) {
      fs.mkdirSync(dir + '/' + req.body.property);
      var jobCount = 0;
      convertPDF(jobCount);
    } else {
      var jobCount = 0;
      convertPDF(jobCount);
    }

    function convertPDF(jobCount) {
      var uuid = req.body.user;
      var htmlFile = dir + '/' + req.body.property + '/registration_' + uuid + '.html';
      var pdfFile = dir + '/' + req.body.property + '/registration_' + uuid + '.pdf';

      // Write htmlString to an HTML file
      fs.writeFile(htmlFile, htmlStrings[jobCount], function (err) {
        if (err) return console.log('Unable to write file: ' + err);
      });

      // Use Phantom to convert HTML to PDF
      var _ph, _page, _outObj;
      phantom.create().then((ph) => {
        _ph = ph;
        return _ph.createPage();
      }).then((page) => {
        _page = page;
        return _page.open(htmlFile);
      }).then((status) => {
        return _page.property('content')
      }).then((content) => {
        _page.property('paperSize', {
          width: 595,
          height: 842
        });

        // creates 'pdf'
        _page.render(pdfFile);

        var promise = _page.close();
        promise.then(() => {
          _ph.exit().then(setTimeout(zipIt, 300));
        });
      }).catch((e) => {
        console.log(e);
        if (_page) {
          var promise = _page.close();
          promise.then(() => {
            _ph && _ph.exit();
          });
        } else {
          _ph && _ph.exit();
        }
      });
    }

    function zipIt() {
      var pwd = req.body.user + req.body.property;
      // var zipPath = __dirname + '/printedPdfs' + '/registration_zip_' + req.body.user + '.zip';   // changed 'printedPdfs' to 'mobilesignup'
      var zipPath = __dirname + '/mobilesignup/' + req.body.property + '/registration_zip_' + req.body.user + '.zip';
      var pdfPath = __dirname + '/mobilesignup/' + req.body.property + '/registration_' + req.body.user + '.pdf';

      console.log('---Zip start---');
      var zip = spawn('zip', ['-jP', pwd, zipPath, pdfPath]);

      zip.on('error', function (err) {
        console.log('Zip error');
        res.end(JSON.stringify({
          result: 'PDF zip error'
        }));
      });

      zip.on('exit', function (code) {
        // res.end('Zipped success: ' + code);
        console.log('Zip exit');
        fs.stat(zipPath, function (err, stats) {
          if (err) {
            res.end(JSON.stringify({
              error: err
            }));
          } else {
            res.end(JSON.stringify({
              result: 'PDF zip exit',
              pdfPath: pdfPath,
              zipPath: zipPath
            }));
          }
        });
      });

      zip.on('end', function (code) {
        // res.end('Zipped success: ' + code);
        console.log('Zip end');
        res.end(JSON.stringify({
          result: 'PDF zip ended'
        }));
      });
      console.log('---Zip end---');
    }
  });

  app.post('/printPdf', function (req, res) {
    console.log('Going to print pdf');
    var pageWidth = req.body.pageWidth;
    var pageHeight = req.body.pageHeight;
    var printerName = req.body.printerName;
    var user = req.body.user;
    var paperSize = req.body.paperSize;
    var htmlStrings = req.body.htmlStrings;
    var doNotPrint = typeof req.body.doNotPrint == "undefined" ? false : req.body.doNotPrint;

    for (var i = 0; i < htmlStrings.length; i++) {
      htmlStrings[i] = decodeURIComponent(htmlStrings[i]);
    }

    var printCount = 0;
    var errors = '';
    var dir = 'printjobs';

    if (!fs.existsSync(dir)) {
      fs.mkdirSync(dir);
    }

    var jobCount = 0;
    convertPDF(jobCount);

    function convertPDF(jobCount) {
      var uuid = uuidv4();
      console.log('Printing job: ' + uuid);
      var htmlFile = dir + '/printslip_' + uuid + '.html';
      var pdfFile = dir + '/printslip_' + uuid + '.pdf';

      // Write htmlString to an HTML file
      fs.writeFile(htmlFile, htmlStrings[jobCount], function (err) {
        if (err) return console.log('Unable to write file: ' + err);
      });

      // Use Phantom to convert HTML to PDF
      var _ph, _page, _outObj;
      phantom.create().then((ph) => {
        _ph = ph;
        return _ph.createPage();
      }).then((page) => {
        _page = page;
        return _page.open(htmlFile);
      }).then((status) => {
        // _page.paperSize = { width: pageWidth, height: pageHeight, margin: '0' };
        _page.property('viewportSize', { width: pageWidth, height: pageHeight });
        // _page.property('paperSize', { width: pageWidth, height: pageHeight });

        _page.render(pdfFile).then(() => {
          var promise = _page.close();
          promise.then(() => {
            console.log('_ph.exit() called');
            _ph.exit();
          });

          if (!doNotPrint) {
            // Read PDF data to call print service
            fs.readFile(pdfFile, function (err, data) {
              if (err) return console.log('Unable to read file: ' + err);

              var arrayData = new Uint8Array(data);
              var reqData = {
                headers: {
                  'Content-Type': 'application/json',
                  'Authorization': req.headers.authorization
                },
                method: 'POST',
                url: remoteConfig.endpointDomains.printing + 'api/proxy/v1/printer/printerjobs',
                json: true,
                body: {
                  'correlationId': '1',
                  'data': {
                    'printerName': printerName,
                    'noOfCopy': '1',
                    'user': user,
                    'jobName': 'job01',
                    'pageLayout': 'POTRAIT',
                    'fileName': pdfFile,
                    'paperSize': paperSize,
                    'contentType': 'PDF',
                    'fitToPage': false,
                    'otherPrintAttributes': {},
                    'data': Array.from(arrayData)
                  }
                }
              }

              request.post(reqData, function optionalCallback(err, httpResponse, body) {
                if (err || httpResponse.statusCode != 200) {
                  console.error('Print Job [' + printCount + '] Failed', err);
                  console.error('Response', httpResponse);
                  console.error('Body', body);
                  // errors = errors.concat('Print Job [' + printCount + '] Failed\n');
                  errors = 'Print Failed';
                }

                printCount++;

                if (htmlStrings.length == printCount) {
                  if (errors.length != 0) {
                    return res.status(400).json([{
                      'message': errors
                    }]);
                  } else {
                    return res.status(200).json({
                      'message': 'Print Success',
                      'htmlPath': 'https://gemsv2-' + process.env.NODE_ENV + '-nodejsproxy.melco-resorts.com' + '/getSlipPdf/printslip_' + uuid + '.html',
                      'pdfPath': 'https://gemsv2-' + process.env.NODE_ENV + '-nodejsproxy.melco-resorts.com' + '/getSlipPdf/printslip_' + uuid + '.pdf'
                    });
                  }
                }
              });

              // Delete the temporary files
              fs.unlink(htmlFile, function (err) {
                if (err) return console.log('Unable to delete HTML file: ' + err);
              });

              fs.unlink(pdfFile, function (err) {
                if (err) return console.log('Unable to delete PDF file: ' + err);
              });

              // Self-call next print job
              jobCount++;

              if (htmlStrings.length > jobCount) {
                convertPDF(jobCount);
              }
            });
          } else {
            return res.status(200).json({
              'message': 'Print Success',
              'htmlPath': 'https://gemsv2-' + process.env.NODE_ENV + '-nodejsproxy.melco-resorts.com' + '/getSlipPdf/printslip_' + uuid + '.html',
              'pdfPath': 'https://gemsv2-' + process.env.NODE_ENV + '-nodejsproxy.melco-resorts.com' + '/getSlipPdf/printslip_' + uuid + '.pdf'
            });
          }
        });
      }).catch((e) => {
        console.log(e);
        if (_page) {
          var promise = _page.close();
          promise.then(() => {
            _ph && _ph.exit();
          });
        } else {
          _ph && _ph.exit();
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
    return res.status(200).json({
      'status': "UP"
    });
  });

  // Catch all other routes and return 404
  app.get('/*', (req, res) => {
    return res.status(404).json({
      'message': 404
    });
  });

  http.createServer(app).listen(9000, function () {
    console.log('App HTTP Started on PORT ' + 9000);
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