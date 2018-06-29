version: "3.4"
services:
  techrefresh-gems-nodejs:
    image: 724852579066.dkr.ecr.ap-southeast-1.amazonaws.com/melco-techrefresh/techrefresh-nodejs:{{IMAGE_TAG}}
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      restart_policy:
        condition: on-failure
      resources:
        limits:
          memory: "2048M"
    ports:
      - "8443:8443"
    healthcheck:
      test: ["CMD", "curl", "-f", "-k", "--key", "/run/secrets/nodejs_health_key", "--cert", "/run/secrets/nodejs_health_cert", "https://localhost:8443/health"]
      interval: 30s
      timeout: 5s
      start_period: 1m
      retries: 3
    volumes:
      - "/g2-data/mobilesignup:/usr/app/mobilesignup"
    environment:
      - NODE_ENV=dev
    labels:
      com.mce.techrefresh-gems-ui.version: "{{BUILD_VERSION}}"
      lang: "nodejs"
    secrets:
      - melco-resorts-ca-key
      - melco-resorts-ca-pem
      - nodejs_health_key
      - nodejs_health_cert
      - redis_password
      - signup_secret
secrets:
  melco-resorts-ca-key:
    external: true
  melco-resorts-ca-pem:
    external: true
  nodejs_health_key:
    external: true
  nodejs_health_cert:
    external: true
  redis_password:
    external: true
  signup_secret:
    external: true
