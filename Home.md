## Why This Package?

In the Laravel ecosystem, popular packages like [santigarcor/laratrust](https://github.com/santigarcor/laratrust), [spatie/laravel-permission](https://github.com/spatie/laravel-permission), [JosephSilber/bouncer](https://github.com/JosephSilber/bouncer), have become go-to solutions for implementing roles and permissions. However, these packages are primarily designed around a database-first approach, tightly coupling roles and permissions with database entries and often assuming a single-team model. While effective for many use cases, this architecture can become limiting in more complex or code-driven applications.

The Permissions package was developed to address these limitations by offering a modern, developer-centric alternative that emphasizes flexibility, simplicity, and type safety.

## Key Advantages

### 1. Code-First, Enum-Driven Architecture

In many applications, roles and permissions are static by nature—they are not meant to be created or modified dynamically. Defining these as database records introduces unnecessary complexity and overhead. This package eliminates the need for dedicated ```roles``` and ```permissions``` tables by leveraging PHP 8.1+ Enums, allowing developers to define access rules clearly and consistently in code.

### Multi-Team Support via Polymorphic Relationships

Existing solutions typically support only a single team model, requiring workarounds like parent-child relationships within a model to simulate multiple scopes. For example, consider a scenario where an Organization has many Branches, and a user may have permissions for a single branch or the entire organization. Traditional packages struggle with this structure, often forcing developers to choose one model (Organization or Branch) as the team.

This package introduces multiple teams support, by using separate tables and enums (Roles and Permissions) enabling multiple models (e.g., Organization, Branch, Project) to serve as teams. Users can have different roles and permissions across various team types without compromising architecture or maintainability.