## Postgres

Define `postgres` service

```yml
services:
  postgres:
    image: postgres:alpine
    container_name: ${COMPOSE_PROJECT_NAME:-default}-postgres
    environment:
      POSTGRES_DB: laravel
      POSTGRES_USER: laravel
      POSTGRES_PASSWORD: laravel
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - default
    healthcheck:
      test: pg_isready -U spinupwp-api
    labels:
      traefik.enable: false
```

Mount the `postgres` service volume

```yml
volumes:
  postgres-data:
```

Update related services dependencies

```yml
depends_on:
  postgres:
    condition: service_healthy
```

## Elasticsearch

Define `elasticsearch` service

```yml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.8.0
    container_name: ${COMPOSE_PROJECT_NAME:-default}-elasticsearch
    environment:
      bootstrap.memory_lock: "true"
      ES_JAVA_OPTS: -Xms512m -Xmx512m
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data
    networks:
      - default
      - laravel
    healthcheck:
      test: nc -z localhost 9200
    labels:
      traefik.port: 9200
      traefik.docker.network: laravel
      traefik.frontend.rule: Host:elasticsearch.${COMPOSE_PROJECT_NAME:-default}.localtest.me
      traefik.frontend.priority: 4
```

Mount the `elasticsearch` service volume

```yml
volumes:
  elasticsearch-data:
```