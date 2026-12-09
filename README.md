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
![License](https://img.shields.io/badge/License-MIT-green.svg)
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

We believe that reliable IT infrastructure and data protection
should be accessible to organizations regardless of their
size, financial resources or technical expertise.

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
- Self-hosted infrastructure and data management.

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

The PHP web application provides a centralized interface
for managing backup operations and accessing infrastructure
information.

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
| Version control | Git and GitHub |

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
├── LICENSE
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
- Basic knowledge of system administration and networking.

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

Inspect service logs when troubleshooting:

```bash
docker compose logs
```

The original deployment was designed for a specific
academic environment. Additional network, database,
domain and credential configuration may be required
for a clean installation.

These instructions provide a starting point for
experimentation and are not a fully validated
production deployment procedure.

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

Sensitive environment variables should be stored in
a local `.env` file and must never be committed to
a public repository.

The `.env.example` file provides a configuration
template without operational credentials.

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

## Project Reach and Potential Impact

SecureTECH addresses practical infrastructure challenges
that affect small businesses, independent system
administrators and technical education environments.

Its modular architecture provides a foundation for
exploring how self-hosted and open-source technologies
can support reliable data protection without depending
entirely on expensive proprietary solutions.

Potential beneficiaries include:

- Small and medium-sized businesses.
- Independent system administrators.
- IT infrastructure professionals.
- Cybersecurity and networking students.
- Developers interested in self-hosted infrastructure.
- Educational institutions and technical training environments.

The project currently has limited public adoption and
does not yet have established download, dependency or
production usage metrics.

Our objective is to increase its practical value through
better documentation, improved security, reusable
automation components and continued development.

## Development Roadmap

The following improvements represent potential
future development objectives.

### Security and Reliability

- [ ] Improve authentication and authorization.
- [ ] Strengthen secrets management.
- [ ] Improve backup and recovery workflows.
- [ ] Enhance API security.
- [ ] Improve error handling and operational reliability.

### Infrastructure and Automation

- [ ] Optimize Docker deployments.
- [ ] Introduce automated testing.
- [ ] Implement continuous integration.
- [ ] Improve cross-platform installation procedures.
- [ ] Develop reusable infrastructure automation utilities.
- [ ] Extend monitoring and failure notifications.

### Accessibility and Documentation

- [ ] Improve accessibility and user experience.
- [ ] Simplify installation and configuration.
- [ ] Expand technical documentation.
- [ ] Make infrastructure management more intuitive
      for users without advanced technical knowledge.

### Artificial Intelligence Integration

- [ ] Explore privacy-focused AI-assisted backup diagnostics.
- [ ] Investigate intelligent infrastructure monitoring.
- [ ] Explore automated technical assistance.
- [ ] Evaluate resource-efficient, self-hosted AI solutions.
- [ ] Investigate permission-aware access to infrastructure
      information.

These AI-related capabilities are research and development
objectives, not currently implemented features.

The long-term objective is to evolve SecureTECH into
a more secure, maintainable and reusable infrastructure
project that can benefit the developer community.

## Open-Source Philosophy

SecureTECH is intended to encourage learning,
collaboration and responsible technological development.

We believe that open-source software can play an important
role in making advanced infrastructure technologies more
accessible to individuals and organizations with limited
financial or technical resources.

By sharing reusable software, documentation and practical
infrastructure implementations, we aim to contribute
to an ecosystem where developers can learn from each
other, improve existing solutions and build more
accessible technology.

Our approach prioritizes:

- Privacy and responsible data management.
- Security-conscious software development.
- Resource efficiency.
- Accessibility and usability.
- Maintainability and transparency.
- Knowledge sharing and community collaboration.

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

Potential areas of contribution include:

- Security improvements.
- Infrastructure optimization.
- Cross-platform compatibility.
- Automated testing.
- Documentation.
- Backup reliability.
- Accessibility.
- Monitoring and observability.

To contribute:

1. Fork the repository.
2. Create a dedicated branch for your changes.
3. Implement and document your improvements.
4. Test your changes in an isolated environment.
5. Submit a pull request describing your contribution.

Please use [GitHub Issues](https://github.com/ocreusS/securetech/issues)
to report problems or propose improvements.

Do not publish passwords, API keys, private keys or
other sensitive information in issues or pull requests.

## License

SecureTECH is released under the MIT License.

See the [LICENSE](LICENSE) file for more information.

Third-party components remain subject to their
respective licenses.

---

**SecureTECH — Making data protection and infrastructure
automation more accessible.**
