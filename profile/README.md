<p align="center">
  <img src="https://raw.githubusercontent.com/Vibify/.github/master/assets/banner.png" alt="Vibify: share posts, follow people and chat in real time">
</p>

Vibify is a social media platform built as .NET 11 microservices. Each service lives in its own repository, owns its data, and shares only its event contracts with the others.

## Repositories

| Repository | Purpose | CI |
|---|---|---|
| [Vibify.Identity](https://github.com/Vibify/Vibify.Identity) | Users, authentication, email confirmation and password reset | [![CI](https://github.com/Vibify/Vibify.Identity/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Identity/actions/workflows/ci.yml) |
| [Vibify.Posts](https://github.com/Vibify/Vibify.Posts) | Posts, comments and likes | [![CI](https://github.com/Vibify/Vibify.Posts/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Posts/actions/workflows/ci.yml) |
| [Vibify.Chats](https://github.com/Vibify/Vibify.Chats) | Chats and real-time messaging | [![CI](https://github.com/Vibify/Vibify.Chats/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Chats/actions/workflows/ci.yml) |
| [Vibify.Follows](https://github.com/Vibify/Vibify.Follows) | Follower relationships and real-time notifications | [![CI](https://github.com/Vibify/Vibify.Follows/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Follows/actions/workflows/ci.yml) |
| [Vibify.Gateway](https://github.com/Vibify/Vibify.Gateway) | The nginx gateway in front of all services | [![CI](https://github.com/Vibify/Vibify.Gateway/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Gateway/actions/workflows/ci.yml) |
| [Vibify.Common](https://github.com/Vibify/Vibify.Common) | Shared building blocks and test helpers, published as NuGet packages | [![CI](https://github.com/Vibify/Vibify.Common/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Common/actions/workflows/ci.yml) |
| [Vibify.Infrastructure](https://github.com/Vibify/Vibify.Infrastructure) | Docker Compose stacks that run the whole platform | [![CI](https://github.com/Vibify/Vibify.Infrastructure/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Infrastructure/actions/workflows/ci.yml) |

## Architecture

```mermaid
flowchart TB
    client([Client]) --> gateway[Gateway]
    gateway --> identity[Identity]
    gateway --> posts[Posts]
    gateway --> chats[Chats]
    gateway --> follows[Follows]
    identity -- user events --> kafka[[Kafka]]
    kafka --> posts
    kafka --> chats
    kafka --> follows
```

Every service follows Clean Architecture with commands and queries kept separate. Identity announces user changes on Kafka, and the other services keep their own copy of the users they need, so they never call Identity directly.

| Area | Technology |
|---|---|
| Services | .NET 11, ASP.NET Core, MediatR, SignalR |
| Messaging | Kafka, MassTransit |
| Data | MongoDB, Redis |
| Observability | OpenTelemetry, Grafana |
| Testing | xUnit, NSubstitute, Testcontainers |
| Delivery | Docker, GitHub Actions, GitHub Packages |

## Get started

- **Run the whole platform:** follow [Vibify.Infrastructure](https://github.com/Vibify/Vibify.Infrastructure#run-the-full-stack).
- **Work on one service:** clone its repository and run `docker compose up --build`. It starts with everything it depends on. The README explains the package token you need first.
- **Report a vulnerability:** use the private report form on the Security tab of the affected repository.
