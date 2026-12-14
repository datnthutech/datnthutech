## Hi, I'm Dat (Nguyen Tien Dat)

Backend engineer working mainly in **Java and Spring Boot**, based in Nhon Trach, Dong Nai, Vietnam (UTC+7). I have spent 9 years building enterprise web systems, most of them around **third-party API integration** in hotel booking and e-commerce: syncing rooms, rates and inventory with partners, and keeping those syncs working when the other side goes down.

Open to **remote backend roles**, contract or full-time.

### What I work with
- **Backend:** Java 21, Spring Boot 3, Spring Data JPA, Spring Security, Gradle
- **Data:** PostgreSQL, MySQL, Redis, Flyway
- **Integration:** REST partner APIs (OTA, e-commerce), retry and queueing for unreliable upstreams
- **Delivery:** Docker Compose, GitHub Actions, Caddy, self-hosted VPS
- **AI:** n8n workflows and chatbots with LLM prompts and structured output (for example a Microsoft Teams leave-request assistant), embeddings

### Selected projects
| Project | What it is | Stack |
|---|---|---|
| [ticket-cache-benchmark](https://github.com/datnthutech/ticket-cache-benchmark) | Two-level cache (Caffeine + Redis) with a distributed lock on a ticket API; about 38,000 req/s in local load tests (vs failing at 2,000 without cache), plus Go, Rust and .NET ports compared on one harness | Java 21, Spring Boot 3, MySQL, Redis, Redisson, Prometheus, Grafana, wrk |
| [family-tree-web](https://github.com/datnthutech/family-tree-web) | Genealogy web app for several family lines: role-based access (admin, editor, viewer), edit history with restore, Excel import, encrypted daily backups | Java 21, Spring Boot 3, PostgreSQL, Flyway, Testcontainers, S3-compatible storage, Docker, Caddy, GitHub Actions |
| [clean-my-mac](https://github.com/datnthutech/clean-my-mac) | Disk-usage and safe-cleanup desktop app for macOS and Windows, built and screenshotted in CI | Swift, SwiftUI, C#, .NET 8, WinUI 3 |
| [vn-travel-blog](https://github.com/datnthutech/vn-travel-blog) | Static family travel blog with an MCP server so an AI assistant can publish posts | Astro, TypeScript, Node.js, Docker |

### Currently learning
Spring internals (proxies, transactions), SQL performance, and evaluating RAG pipelines.

### Contact
[LinkedIn](https://www.linkedin.com/in/nguyen-dat-56697b192/) · datnthutech@gmail.com
