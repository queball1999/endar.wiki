Welcome to the Endar Developer Guide. This resource is designed to help contributors and developers get started with the project, understand its architecture, and contribute effectively. Whether you’re setting up a local development environment or exploring advanced customization options, this guide has you covered.

### Table of Contents

1. [Introduction](#introduction)
2. [Development Environment Setup](#development-environment-setup)
3. [Codebase Overview](#codebase-overview)
4. [API Reference](#api-reference)
5. [Contributing Guidelines](#contributing-guidelines)
6. [Helpful Resources](#helpful-resources)

## Introduction

Endar is a scalable Remote Monitoring and Management (RMM) tool designed to provide compliance management and system monitoring. It is an open-source project aimed at supporting small to medium-sized businesses. The development environment is configured for ease of use, enabling contributors to quickly get started with improving and customizing the platform.

For more details on the project, check out the [main README](https://github.com/queball1999/endar).

## Development Environment Setup

To start contributing, the first step is to set up your local development environment. This includes configuring Docker, Python dependencies, and `.env` variables. For detailed instructions, refer to the [Development Environment Setup Guide](https://github.com/queball1999/endar/wiki/Setup-Developer-Environment).

## Codebase Overview

Understanding the structure of the Endar codebase will help you navigate and contribute more effectively. Here's a quick breakdown:

- **`/agent`**: Code for the Endar agent deployed on endpoints (Windows, Linux, MacOS).
- **`/app`**: Backend application logic, including APIs and database models.
- **`/certs`**: Contains SSL certs for the server.
- **`/img`**: Images referenced in README file.
- **`/server-config`**: Scripts to configure the server, such as setting up the database or generating certs.
- **`/tools`**: Scripts and utilities for compliance validation and enforcement.
- **`docker-compose.*.yml`**: Docker Compose configurations for production, development, and testing environments.
- **`config.py`**: Configuration file for the codebase, including environment-specific settings

## API Reference

Endar's API powers its core functionalities and agent communication. The API is designed to be RESTful and extendable for custom integrations.

For a detailed list of endpoints and usage instructions, see the [API Reference Guide]() (coming soon).

## Contributing Guidelines

We welcome contributions to Endar! If you'd like to get involved, here are the steps to follow:

1. Fork the repository and create a feature branch.
2. Follow the coding standards and best practices outlined in the [Contributing Guidelines]() (coming soon).
3. Submit a pull request with a clear description of your changes.

Before starting, please review the open [issues](https://github.com/queball1999/endar/issues) and [project roadmap](https://github.com/queball1999/endar/projects?query=is%3Aopen).

## Helpful Resources

- [Getting Started Guide](https://github.com/queball1999/endar/wiki/Getting-Started): Quick start instructions for setting up the server and agents.
- [Discord Community](https://discord.gg/ZXAsScpe): Join the discussion for questions, feedback, and collaboration.
- [Roadmap](https://github.com/queball1999/endar/projects?query=is%3Aopen): See the current roadmap and planned features.

Feel free to open an issue or reach out on Discord if you have any questions or need assistance. Happy coding!