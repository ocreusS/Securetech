# SecureTECH

### Self-hosted backup automation, recovery and infrastructure monitoring for small and medium-sized businesses.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Restic](https://img.shields.io/badge/Backup-Restic-blue)
![MinIO](https://img.shields.io/badge/Storage-MinIO-red)
![WireGuard](https://img.shields.io/badge/VPN-WireGuard-88171A)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-orange)

## Overview

SecureTECH is a self-hosted backup management and monitoring
platform developed as a collaborative final-year project in
Advanced IT Systems and Network Administration (ASIX/ASIR)
in Spain.

The project addresses a critical challenge faced by small
and medium-sized businesses: implementing reliable,
accessible and affordable data protection without requiring
expensive enterprise-grade infrastructure or dedicated
IT departments.

SecureTECH combines automated endpoint backups, encrypted
snapshot storage, centralized reporting and an authenticated
web interface into a modular infrastructure solution.

The project was successfully implemented and tested in
a virtualized academic environment.

## Mission

Our goal is to make infrastructure automation, cybersecurity
and data protection more accessible to students, independent
system administrators, developers and small organizations.

SecureTECH explores how existing technologies can be
integrated into an intuitive and resource-conscious solution
that reduces the complexity of backup administration.

## Key Features

- Automated and scheduled endpoint backups.
- On-demand backup requests through a centralized web panel.
- Windows and Ubuntu client support.
- Encrypted and deduplicated Restic snapshots.
- S3-compatible object storage powered by MinIO.
- Centralized backup metadata stored in PostgreSQL.
- Administrator and customer access separation.
- Grafana dashboards for backup activity and monitoring.
- Private client connectivity through WireGuard.
- Backup restoration and recovery validation.
- Containerized server infrastructure using Docker Compose.

## Architecture

```mermaid
flowchart TD
    A[Administrator / Customer] --> B[Nginx]
    B --> C[PHP Web Panel and API]
    C <--> D[(PostgreSQL)]
    B --> E[Grafana]
    D --> E

    subgraph Endpoints
        F[Ubuntu Client]
        G[Windows Client]
    end

    F <--> H[WireGuard VPN]
    G <--> H
    H <--> C
    H --> I[(MinIO Object Storage)]
```

The server-side services are organized through Docker
Compose, while WireGuard provides private connectivity
in the original lab deployment.

Restic operates on the endpoints and creates encrypted
snapshots stored in MinIO.

PostgreSQL manages backup metadata and execution results,
while Grafana provides centralized monitoring.

## Technology Stack

| Component | Technology |
| --- | --- |
| Container infrastructure | Docker and Docker Compose |
| Web application | PHP |
| Web server | Nginx |
| Database | PostgreSQL |
| Object storage | MinIO |
| Backup engine | Restic |
| Monitoring | Grafana |
| Private networking | WireGuard |
| Linux automation | Bash and cron |
| Windows automation | PowerShell and Task Scheduler |

## Backup Workflow

1. A scheduled client job or web-based request initiates
   a backup operation.
2. On-demand requests are recorded in PostgreSQL.
3. The endpoint agent retrieves available work through
   the API.
4. Restic creates an encrypted snapshot of the configured
   data directory.
5. Backup data is stored in MinIO.
6. The endpoint reports execution results to the API.
7. The database, web panel and Grafana dashboards reflect
   the updated backup status.

## Repository Structure

```text
securetech/
├── app/
├── db/
│   └── init/
├── grafana/
├── nginx/
├── php/
├── server-config/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Related Repositories

The complete academic implementation includes a central
server and separate endpoint configurations.

| Component | Repository |
| --- | --- |
| Central server | [SecureTECH](https://github.com/ocreusS/securetech) |
| Ubuntu client | [Ubuntu Agent](https://github.com/DhayanOsorio/securetech-cliente-ubuntu) |
| Windows client | [Windows Agent](https://github.com/DhayanOsorio/securetech-cliente-windows) |

Review the original lab configurations and replace
environment-specific credentials before deploying them.

## Getting Started

### Prerequisites

- Linux server or virtual machine.
- Git.
- Docker.
- Docker Compose v2.
- Ubuntu or Windows test endpoints.

### Server Setup

Clone the repository:

```bash
git clone https://github.com/ocreusS/securetech.git
cd securetech
```

Create a local environment configuration:

```bash
cp .env.example .env
```

Configure unique credentials and review the PostgreSQL,
MinIO, Grafana, Nginx and WireGuard configurations before
starting the services.

Validate the Docker Compose configuration:

```bash
docker compose config --quiet
```

Build and start the infrastructure:

```bash
docker compose up -d --build
```

Check the service status:

```bash
docker compose ps
```

The original deployment was designed for a specific
academic environment. Additional network, database,
domain and credential configuration may be required
for a clean installation.

## Security Considerations

SecureTECH incorporates several security-oriented
design principles:

- Encrypted backup snapshots.
- VPN-based endpoint connectivity.
- Authenticated web access.
- Administrator and customer separation.
- API authentication.
- Dedicated database access for monitoring.
- Environment-based configuration.

The project remains an academic prototype and has
not undergone a formal production security audit.

Do not reuse historical laboratory credentials.
Review all server and client configurations before
deploying the platform.

Always validate backup restoration using non-sensitive
test data before relying on the system.

## Project Validation

The original implementation was tested using Windows
and Ubuntu virtual machines.

Validation included:

- Infrastructure connectivity.
- Automated and on-demand backup operations.
- Encrypted snapshot creation.
- API communication.
- Database reporting.
- Monitoring dashboards.
- File restoration.
- Server redeployment.

No production adoption figures or formal security
certifications are claimed.

## Development Roadmap

The following improvements represent potential
future development objectives:

- [ ] Improve authentication and authorization.
- [ ] Strengthen secrets management.
- [ ] Improve backup and recovery workflows.
- [ ] Optimize Docker deployments.
- [ ] Introduce automated testing.
- [ ] Implement continuous integration.
- [ ] Improve cross-platform installation procedures.
- [ ] Extend monitoring and failure notifications.
- [ ] Develop reusable infrastructure automation utilities.
- [ ] Explore privacy-focused AI-assisted backup diagnostics.
- [ ] Improve accessibility and user experience.

The long-term objective is to evolve SecureTECH into
a more secure, maintainable and reusable infrastructure
project that can benefit the developer community.

## Project Status

SecureTECH originated as an academic infrastructure
implementation.

Its current public adoption is limited, and further
development is required before production deployment.

The repository is intended to provide a practical
foundation for learning, experimentation and future
improvements in self-hosted backup infrastructure.

## Contributors

SecureTECH was collaboratively developed by:

- [ocreusS](https://github.com/ocreusS)
- [DhayanOsorio](https://github.com/DhayanOsorio)

Developed as part of the Advanced IT Systems and
Network Administration vocational qualification
in Spain.

## Contributing

Constructive feedback, bug reports, documentation
improvements and technical suggestions are welcome.

Please use GitHub Issues to report problems or
propose improvements.

## License

See the LICENSE file, if present, for the applicable
licensing terms.

Third-party components remain subject to their
respective licenses.

---

**SecureTECH — Making data protection and infrastructure
automation more accessible.**
