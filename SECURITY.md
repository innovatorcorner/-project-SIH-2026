# Security and Responsible Disclosure

## Electrical and laboratory safety
This project concerns electrical test equipment and potentially hazardous energy. Repository documentation and source code are not permission to build, energize or operate a test circuit. Hazardous work requires competent supervision, an approved risk assessment, suitable facilities and engineered protection.

Do not bypass, defeat or software-disable a physical protection device or safety interlock. Do not treat a Raspberry Pi, general-purpose operating system, application process or network connection as the sole protective safety controller.

## Software security
- Keep secrets in local environment configuration or an approved secret manager.
- Validate data received over serial, network or removable media.
- Use least-privilege access for services and accounts.
- Record software dependencies and versions.
- Review third-party licenses before adding dependencies.
- Do not store personal/operator data unless necessary and appropriately protected.

## Reporting a vulnerability
Report suspected security issues privately to the repository maintainer through the GitHub account associated with this project. Do not publish credentials or sensitive operational details in a public issue. Rotate exposed credentials immediately; deleting a file in a later commit does not invalidate a leaked secret.
