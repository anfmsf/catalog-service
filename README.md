# catalog-service

This repository was split from the `platform-backend` monorepo.

## Build

```bash
mvn -DskipTests clean package
```

## Run

```bash
mvn -pl catalog-service spring-boot:run
```

## Notes

- This module still depends on shared artifact `com.marketplace.platform:common-library:1.0.0-SNAPSHOT` (except `common-library` itself).
- Publish/install `common-library` before running dependent services.
