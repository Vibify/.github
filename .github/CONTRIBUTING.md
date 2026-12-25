# Contributing to Vibify

This guide applies to every Vibify repository. In the commands, replace `<Name>` with the name of the repository, for example `Posts`.

## Workflow

1. Branch off `development` using the `feature/<short-description>` naming convention.
2. Make your changes, keeping each commit focused.
3. Make sure the checks below pass locally.
4. Open a pull request against `development` and fill in the template.

CI must pass (the **All Checks Passed** check) before a pull request is merged.

To release, open a pull request from `development` to `master`. Once it is merged, push the version tag described in the README of the repository from `master`.

## Local Checks

For the .NET code:

```bash
cd server
dotnet tool restore
dotnet build Vibify.<Name>.sln --configuration Release
dotnet format Vibify.<Name>.sln --verify-no-changes
dotnet test Vibify.<Name>.sln --configuration Release   # requires Docker for Testcontainers
```

The build treats warnings as errors and enforces code style, so a clean build is required. Restoring packages needs the token described in the repository's README. Vibify.Common has no runnable tests.

For `docker/docker-compose.yml`:

```bash
docker compose -f docker/docker-compose.yml config --quiet
```

For the nginx configuration in Vibify.Gateway:

```bash
docker build --tag gateway-svc .
docker run --rm gateway-svc nginx -t
```

## Conventions

- **Architecture:** dependencies point inwards (Presentation → Infrastructure → Application → Domain → Events), and each layer may also use its `Vibify.Common` package.
- **Feature folders:** code is grouped by feature (`Features/<Feature>/...`), not by technical type.
- **Cross-service communication:** services share only their `Events` packages and communicate through Kafka.
- **Packages:** versions are managed centrally in `server/Directory.Packages.props`. Don't add `Version` attributes to `PackageReference` items.
- **Tests:** add tests to the matching `*.Tests.Unit`, `*.Tests.Integration` or `*.Tests.Functional` project for the layer you change.
