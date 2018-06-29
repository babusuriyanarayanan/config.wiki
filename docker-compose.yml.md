version: "3.4"
services:
  {{SERVICE_NAME}}:
    image: 724852579066.dkr.ecr.ap-southeast-1.amazonaws.com/melco-crown/techrefresh-gems-ui:{{IMAGE_TAG}}
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: any
      resources:
        limits:
          memory: "2048M"
    ports:
      - "{{HOST_PORT}}:9000"
    environment:
      - NODE_ENV=dev
      - BUILD_VERSION={{BUILD_VERSION}}
    labels:
      com.mce.techrefresh-gems-ui.version: "{{BUILD_VERSION}}"
      lang: "nodejs"
    secrets:
      - config_server_key
      - config_server_properties
secrets:
  config_server_key:
    external: true
  config_server_properties:
    external: true
