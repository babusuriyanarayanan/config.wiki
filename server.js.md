var express = require("express");
var path = require("path");
var config = require("config");
var fs = require("fs");
var bodyParser = require("body-parser");
var dot = require("dot-object");
var request = require("request");

var app = express();

var remoteConfig;

var init = function () {
  if (process.env.NODE_ENV == "qa") {
    require("appdynamics").profile({
      accountAccessKey: fs.readFileSync("/run/secrets/app_dynamic_ac_access_key", "utf8").replace("\n", ""),
      tierName: "FRAMEWORK-UI",
      nodeName: process.env.HOSTNAME // The controller will automatically append the node name with a unique number
    });
  }

  if (process.env.NODE_ENV.includes("production")) {
    require("appdynamics").profile({
      accountAccessKey: fs.readFileSync("/run/secrets/app_dynamic_ac_access_key", "utf8").replace("\n", ""),
      tierName: "FRAMEWORK-UI",
      nodeName: process.env.HOSTNAME, // The controller will automatically append the node name with a unique number
      proxyHost: process.env.HTTP_PROXY_HOST,
      proxyPort: process.env.HTTP_PROXY_PORT
    });
  }

  // parse application/x-www-form-urlencoded
  app.use(bodyParser.urlencoded({ extended: true }));

  // parse application/json
  app.use(bodyParser.json())
  app.set("views", __dirname + "/views");
  app.engine("html", require("ejs").renderFile);

  // Point static path to dist
  app.use(express.static(path.join(__dirname, "dist")));

  // Catch all static json files
  app.get("/app/*", (req, res) => {
    res.sendFile(path.join(__dirname, `src/app/${req.params[0]}`));
  });

  // Get app config from remote config
  app.get("/appConfig", (req, res) => {
    return res.status(200).json({
      "envName": process.env.NODE_ENV,
      "defaultCurrency": remoteConfig.defaultCurrency,
      "endpointDomains": remoteConfig.endpointDomains
    });
  });

  // Return FE latest version
  app.get("/appVersion", (req, res) => {
    return res.status(200).json({
      "BUILD_VERSION": process.env.BUILD_VERSION
    });
  });

  // Catch all other routes and return the index file
  app.get("/*", (req, res) => {
    res.cookie("x-sid", "", { expires: new Date(), secure: true });
    res.cookie("station", "", { expires: new Date(), secure: true });

    res.sendFile(path.join(__dirname, "dist/index.html"));
  });

  app.post("/PatronManagement/Registration", (req, res) => {
    res.cookie("x-sid", req.body.xsid, { expires: new Date(Number(new Date()) + 10000), secure: true });
    res.cookie("station", req.body.station, { expires: new Date(Number(new Date()) + 10000), secure: true });

    if (typeof req.body.patronId != "undefined" && req.body.patronId != null && req.body.patronId != "") {
      res.cookie("patronId", req.body.patronId, { expires: new Date(Number(new Date()) + 10000) });

      if (typeof req.body.patronEnquiryTab != "undefined" && req.body.patronEnquiryTab != null && req.body.patronEnquiryTab != "") {
        res.cookie("patronEnquiryTab", req.body.patronEnquiryTab, { expires: new Date(Number(new Date()) + 10000) });
      }
    } else if (typeof req.body.reportName != "undefined" && req.body.reportName !== null && req.body.reportName !== "") {
      res.cookie("reportName", req.body.reportName, { expires: new Date(Number(new Date()) + 10000) });
    } else {
      res.cookie("patronId", "", { expires: new Date() });
      res.cookie("patronEnquiryTab", "", { expires: new Date() });
      res.cookie("reportName", "", { expires: new Date() });
    }

    res.sendFile(path.join(__dirname, "dist/index.html"));
  });

  const port = process.env.PORT || remoteConfig.expressServer.port;

  app.listen(port, function () {
    console.log("App Started on PORT " + port);
  });
}

request.get({
  // url: "http://10.58.4.11:8098/techrefresh-nodejs-dev/nodejs/techrefresh"
  url: "http://techrefresh-config-server/techrefresh-nodejs-" + process.env.NODE_ENV + "/nodejs/" + (process.env.NODE_ENV.includes("production") ? "marketing" : "techrefresh")
}, function (err, httpResponse, body) {
  if (err || !body) {
    console.log("Use local config file");
    remoteConfig = config;
  } else {
    const configObj = JSON.parse(body);

    if (configObj.propertySources[0].name.indexOf("techrefresh-nodejs-" + (process.env.NODE_ENV || "dev") + ".yml") != -1) {
      remoteConfig = dot.object(configObj.propertySources[0].source);
      console.log(remoteConfig);
    } else {
      console.log("Use local config file");
      remoteConfig = config;
    }
  }

  init();
});