version: "3.4"
services:
  techrefresh-gems-ui:
    image: 724852579066.dkr.ecr.ap-southeast-1.amazonaws.com/melco-crown/techrefresh-gems-ui:{{IMAGE_TAG}}
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 60s
        order: start-first
      restart_policy:
        condition: any
      resources:
        limits:
          memory: "2048M"
          cpus: "1"
    ports:
      - "34200:9000"
    environment:
      - NODE_ENV=production
      - APPDYNAMICS_AGENT_ACCOUNT_NAME=melcoresortsprod
      - APPDYNAMICS_AGENT_APPLICATION_NAME=MRE-G2-MKTG-UI
      - APPDYNAMICS_CONTROLLER_HOST_NAME=melcoresortsprod.saas.appdynamics.com
      - APPDYNAMICS_CONTROLLER_PORT=443
      - APPDYNAMICS_CONTROLLER_SSL_ENABLED=true
      - HTTP_PROXY_HOST=10.102.246.27
      - HTTP_PROXY_PORT=8080
      - BUILD_VERSION={{BUILD_VERSION}}
    labels:
      com.mce.techrefresh-gems-ui.version: "{{BUILD_VERSION}}"
      lang: "nodejs"
    secrets:
      - app_dynamic_ac_access_key
      - config_server_key
      - config_server_properties
secrets:
  app_dynamic_ac_access_key:
    external: true
  config_server_key:
    external: true
  config_server_properties:
    external: true
