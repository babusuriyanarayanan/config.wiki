{
  "project": {
    "version": "1.0.0-beta.25.5",
    "name": "lazy-route"
  },
  "apps": [{
    "root": "src",
    "outDir": "dist",
    "assets": [
      "assets",
      "fonts",
      "favicon.ico",
      "app/locale",
      "app/app.config.json",
      "app/common/hotKey.json",
      "app/feature.config.json",
      "app/modules/TechRefresh/share/asset",
      "app/modules/auth/auth.workflow.json",
      "app/modules/global/global.workflow.json",
      "app/modules/dashboard/dashboard.workflow.json",
      "app/modules/TechRefresh/patron-management/components/registration/patron-management-registration.workflow.json",
      "app/modules/TechRefresh/patron-management/components/edit-patron/patron-management-edit-patron.workflow.json",
      "app/modules/TechRefresh/patron-management/components/stop-code/patron-management-stop-code.workflow.json",
      "app/modules/TechRefresh/patron-management/components/account-maintenance/patron-management-account-maintenance.workflow.json",
      "app/modules/TechRefresh/credit-control/components/credit-facility/credit-control-credit-facility.workflow.json",
      "app/modules/TechRefresh/credit-control/components/configuration/credit-control-configuration.workflow.json",
      "app/modules/TechRefresh/loyalty/components/loyalty-comp/loyalty-comp.workflow.json",
      "app/modules/TechRefresh/loyalty/components/loyalty-vip-privilege/loyalty-vip-privilege.workflow.json",
      "app/modules/TechRefresh/loyalty/components/loyalty-point-adjustment/loyalty-point-adjustment.workflow.json",
      "app/modules/TechRefresh/loyalty/components/loyalty-configuration/loyalty-configuration.workflow.json",
      "app/modules/TechRefresh/promotion/components/promotion-coupon/promotion-coupon.workflow.json",
      "app/modules/TechRefresh/promotion/components/promotion-voucher/promotion-voucher.workflow.json",
      "app/modules/TechRefresh/promotion/components/promotion-configuration/promotion-configuration.workflow.json",
      "app/modules/TechRefresh/direct-offer/components/configuration/direct-offer-configuration.workflow.json",
      "app/modules/TechRefresh/direct-offer/components/offer/direct-offer-offer.workflow.json",
      "app/modules/TechRefresh/share/themes/print-slip"
    ],
    "index": "index.html",
    "main": "main.ts",
    "test": "test.ts",
    "tsconfig": "../tsconfig-aot.json",
    "prefix": "app",
    "mobile": false,
    "styles": [
      "../node_modules/primeng/resources/primeng.min.css",
      "../node_modules/primeng/resources/themes/omega/theme.css",
      "libs/vendor/bootstrap/css/bootstrap.min.css",
      "libs/vendor/font-awesome/css/font-awesome.min.css",
      "libs/vendor/magnific-popup/magnific-popup.css",
      "app/scss/custom.scss",
      "app/styles.css",
      "custom.scss",
      "styles.css"
    ],
    "scripts": [
      "../node_modules/jquery/dist/jquery.min.js",
      "libs/vendor/bootstrap/js/bootstrap.min.js",
      "libs/vendor/scrollreveal/scrollreveal.min.js",
      "libs/vendor/magnific-popup/jquery.magnific-popup.min.js",
      "libs/js/creative.min.js",
      "libs/js/qrcode.js",
      "libs/js/JsBarcode.all.min.js",
      "libs/js/jsonTocsv.js"
    ],
    "environmentSource": "environments/environment.ts",
    "environments": {
      "dev": "environments/environment.ts",
      "sit": "environments/environment.prod.ts",
      "qa": "environments/environment.prod.ts",
      "prod": "environments/environment.prod.ts",
      "prod-new": "environments/environment.prod.ts",
      "trn": "environments/environment.prod.ts"
    }
  }],
  "addons": [],
  "packages": [],
  "e2e": {
    "protractor": {
      "config": "./protractor.conf.js"
    }
  },
  "test": {
    "karma": {
      "config": "./karma.conf.js"
    }
  },
  "defaults": {
    "styleExt": "css",
    "prefixInterfaces": false,
    "inline": {
      "style": false,
      "template": false
    },
    "spec": {
      "class": false,
      "component": true,
      "directive": true,
      "module": false,
      "pipe": true,
      "service": true
    }
  }
}