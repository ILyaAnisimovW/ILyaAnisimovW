<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Ilya Anisimov — Java and Spring Boot backend developer" src="assets/header-light.svg" width="840">
</picture>

# Backend development and automation

I'm Ilya, a backend developer focused on **Java and Spring Boot**.
I build APIs, Telegram bots and tools that automate recurring work.

## What I work on

- Video upload, asynchronous processing and HLS playback.
- Authentication, permissions and API contracts.
- Scheduled data collection and Telegram notifications.
- Documenting service boundaries, data models and failure scenarios.

## Core stack

**Java · Spring Boot · Spring Security · Spring Data JPA**  
PostgreSQL · RabbitMQ · Docker Compose · Gradle

Also used in my projects: JavaScript, TypeScript, Node.js, Cloudflare Workers, NestJS, React and Keycloak.

## Selected projects

### [Freelance Radar](https://github.com/ILyaAnisimovW/freelance-radar-runner)

Telegram bot that collects public freelance listings, removes duplicates and sends new projects to a private chat. A Cloudflare Worker checks sources every five minutes, with a persistent delivery queue.

**JavaScript / Cloudflare Workers / Durable Objects / Telegram Bot API**

### [Решись · Flight Price Forecast](https://github.com/ILyaAnisimovW/reshis-flight-pricing)

A student project that estimates passenger demand and potential ticket sales for five routes. The Spring Boot API calculates how demand changes with price and returns forecasts that the browser plots.

**Java / Spring Boot / Spring Security / H2**

### [Video Service](https://github.com/ILyaAnisimovW/VideoService)

Video backend with multipart uploads, an FFmpeg worker and protected HLS playback.
Includes API contracts and architecture documentation. Backend MVP code is in place;
end-to-end validation is still pending.

**Java / Spring Boot / PostgreSQL / RabbitMQ / MinIO**

### [Gourmet Box](https://github.com/ILyaAnisimovW/KEY_Region_Stage)

Access-control module for a food marketplace: Keycloak sign-in, JWT validation,
roles and venue-level permissions. Includes a React access screen and HTTP/SQL tests.
Box and order endpoints are planned.

**TypeScript / NestJS / PostgreSQL / Keycloak / React**

### [MAK — flower landing page](https://github.com/ILyaAnisimovW/flowers_lending)

A flower-shop landing page with a bouquet catalogue, interactive product displays
and scroll animations.

**JavaScript / CSS / Vite / GSAP**

## Contact

[Telegram: @AugustLB1](https://t.me/AugustLB1) · Discord: `ilyacd1057`
