# Installed Software

The [ContainerFile](https://github.com/rhvall/MinaDevContainer/blob/Release/Containerfile) at the root of the [MDC repository](https://github.com/rhvall/MinaDevContainer) provided installs the following software and dependencies in the Mina Developer Container:

- Ubuntu 20.04: The base operating system for the container.
- Git (version 2.25.1): A distributed version control system used for cloning repositories and managing source code.
- ca-certificates (version 20230311ubuntu0.20.04.1): Certificates for verifying the authenticity of SSL connections.
- Curl (version 7.68.0-1ubuntu2.18): A command-line tool for making HTTP requests.
- libcurl4 (version 7.68.0-1ubuntu2.18): A library for client-side URL transfers.
- Unzip (version 6.0-25ubuntu1.1): A utility for extracting compressed files in ZIP format.
- SSH (version 8.2p1-4ubuntu0.7): Secure Shell protocol for secure remote access to the container.
- Node.js (version 18.16.0): A JavaScript runtime used for server-side and command-line applications.
- zkapp-cli (version 0.7.5): Command-line interface for managing Mina's zkApps.
- [MinaDevContainer repository](https://github.com/rhvall/MinaDevContainer): Clones the MinaDevContainer repository from GitHub to reference [zkAppExamples](https://github.com/rhvall/zkAppExamples)

Additionally, the Dockerfile performs the following configurations and actions:

- Sets the default frontend for package installation to noninteractive mode.
- Exposes port 20188 for SSH access to the container.
- Exposes port 3000 for the zkAppUI example.
- Sets environment variables for the Node.js version and updates the PATH variable.
- Configures SSH server settings, including password authentication and root login.
- Creates a .ssh directory and an authorized_keys file for SSH access.
- Clones the `MinaDevContainer` repository using Git and the specified branch.
- Installs NVM (Node Version Manager) and sets it up for the specified Node.js version.
- Installs zkapp-cli globally using npm.
- Grants executable permissions to the installation scripts.
- Executes the InstallMina.sh and InstallzkAppExamples.sh scripts from the MinaDevContainer repository to install Mina and zkApp examples, respectively.

Note: The specific versions mentioned in the Dockerfile may vary depending on the time of installation and availability of newer versions.