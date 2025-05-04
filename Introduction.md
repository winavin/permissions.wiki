Welcome to the documentation for the Permissions package—a lightweight, Enum-driven Roles & Permissions system tailored for Laravel applications. This package is designed to facilitate robust access control across multi-model and multi-team architectures without relying on database-stored role or permission definitions.

## Overview

The Permissions package offers a developer-centric approach to managing roles and permissions by leveraging PHP 8.1+ Enums. This design choice promotes type safety, clarity, and maintainability in defining access controls within your Laravel application.

## Key Features

- **Enum-Driven Definitions**: Utilizes PHP Enums to define roles and permissions, enhancing code readability and reducing reliance on database configurations.

- **Multi-Model Support**: Accommodates multiple user models, allowing for flexible integration in applications with diverse authentication requirements.

- **Multi-Team Architecture**: Supports polymorphic team associations, enabling users to belong to multiple teams with distinct roles and permissions.

- **Database Independence**: Eliminates the need for database-stored role and permission records, simplifying setup and reducing potential migration issues.

