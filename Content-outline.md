Site sections (an architecture for organizing information as it is developed):

## Getting Started

1. Planning

   - Reference Architectures
   - Sizing
   - Platforms
   - Availability & Reliability
   - Monitoring
   - Creating Checklists

1. Installing
   - Platforms
      - Linux
      - Windows
      - MacOS
      - Docker
   - Scripting
   - Best Practices

1. Configuration

   - Security
   - Tuning
   - High Availability / Failover

1. Developing

   - Connecting
      Basic instructions + tutorials for each key language & library *See section: Languages & Framework/Library Platforms*

   - Tooling

     Introduces tools and configuration for Postgres-friendly development work on each key language & library *See section: Languages & Framework/Library Platforms*

     Also a good home for guides on development-oriented usage of EDB-specific tooling.

   - Concepts from other database systems

     How to migrate or learn idiomatic Postgres when coming from Oracle, SQL Server, MySQL, Mongo...

   - Storing & Querying

     SQL guides and tutorials

   - Modelling 

     Guides and HOWTOs cover common needs, considerations, and tasks required to accomodate them for:

      - Normalization and denormalization
      - Indexes
      - Constraints
      - ORMs and code-first modelling
      - ETL

   - Security considerations during development

     Tutorials illustrating PostgreSQL's security model, roles and permissions; guides for setting sensible defaults during development
   
   - Testing

     Guides and HOWTOs for testing SQL, stored procedures, unit and integration testing against PostgreSQL

   - Debugging

     Guides for debugging SQL behavior and performance, debugging stored procedures, extensions and PostgreSQL itself

   - Versioning / Schema Migration

     Guides and HOWTOs for versioning queries and schemas, with examples for each key language & platform *See section: Languages & Framework/Library Platforms*

1. Maintenance

   - Monitoring
   - Tuning
   - Patching
   - Backup & Recovery

1. Upgrades

   - Planning
   - Checklists
   - Best Practices

1. Disaster Recovery (DR)

   Guides for preparation, planning and testing

## Key Languages & Framework/Library Platforms

Some tasks are primarily relevant to a subset of platforms: schema migrations are widely applicable, while mapping stored procedure results to objects is specific to ORM platforms. **Identifying the root task is therefore essential to defining structure**. This is not an exhaustive list, but following language+library platforms are among the most commonly-used when coupled with PostgreSQL.

(listed in rough order of priority based on usage):

1. Java
   1. Hibernate
   1. JDBC
   1. Spring Data
1. Python
   1. Django
   1. SQLAlchemy
   1. psycopg2
   1. Pandas    
1. JavaScript
   1. sequelize.js
   1. knex.js
   1. node-postgres
1. Ruby
   1. Rails
1. C#
   1. Npgsql
   1. Entity Framework (Core)
1. PHP
   1. PDO
   1. Laravel
   1. Doctrine
