# ONES Migration Tool

The ONES Migration Tool provides a guided path for migrating Jira and Confluence data to ONES Self-Hosted. This repository provides release information and self-service migration guidance for the ONES Migration Tool.

[Migration guide](https://docs.ones.com/import-data-into-ones/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) · [Migration Wiki](https://github.com/ONES-com/atlassian-migration-tool/wiki) · [Contact ONES](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)

> [!NOTE]
> 🎉 Starting with v3.0.0, ONES Migration Tool uses an independent versioning scheme.

## Availability

The current release is **v3.6.0 for Linux AMD64**, published on **2026-12-17**. The recommended target version is **ONES Self-Hosted 7.89.0 or later**.

The ONES Migration Tool is provided for supported ONES Self-Hosted migration projects. To obtain the appropriate package and confirm compatibility with your environment, [contact ONES](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool).

## Choose Your Migration Path

| Source | Target | Start here |
| --- | --- | --- |
| Jira Server or Data Center | ONES Self-Hosted | [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) |
| Confluence Server or Data Center | ONES Wiki Self-Hosted | [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) |
| Confluence Cloud | ONES Wiki Self-Hosted | [Atlassian Cloud Migration Guide](https://docs.ones.com/import-data-into-ones/atlassian-cloud-migration-guide/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) |
| Jira Cloud | ONES Self-Hosted | [Contact ONES before starting](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) |
| Jira or Confluence | ONES Cloud | [Contact ONES for assistance](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) |

## Before You Start

- The target deployment must be **ONES Self-Hosted**. If your deployment runs an earlier ONES version, [contact ONES](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) to confirm the appropriate tool version before starting.
- Install the tool on a server that can communicate with both the source system and the target ONES environment.
- Keep at least **20 GB of free space** available for the migration tool cache.
- The default migration tool port is `5001` for Jira. Confluence connectivity checks use `5002`.
- During migration, keep at least **15–20% CPU and memory headroom** available.
- Use stable intranet bandwidth of at least **1 Gbps**. For terabyte-scale attachments, **10 Gbps** is recommended.
- Test the migration in a non-production environment before the final migration.

See [Infrastructure and Network Requirements](https://github.com/ONES-com/atlassian-migration-tool/wiki/Infrastructure-and-Network-Requirements) for the readiness checklist.

## Migration Workflow

1. Obtain the appropriate migration tool package from ONES and extract it.
2. Start the tool and choose the product type, HTTP port, and cache path.
3. Verify connectivity between Jira or Confluence, the migration tool, and ONES.
4. Prepare the source data and create a migration task.
5. Select the target team, projects or spaces, and complete data mapping.
6. Run the migration and review its progress.
7. Copy attachments, rebuild indexes, and verify the migrated data.

The detailed operating steps are maintained in the [official migration documentation](https://docs.ones.com/import-data-into-ones/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) and summarized in this repository's [Wiki](https://github.com/ONES-com/atlassian-migration-tool/wiki).

## Migration Methods

Jira migrations can use different source-data methods depending on the source environment, migration scale, and completeness requirements.

| Method | Typical use |
| --- | --- |
| REST API | Jira Cloud, smaller migrations, or supplementary synchronization |
| Jira backup package | Repeatable, point-in-time migration from Jira Server or Data Center |
| Read-only database connection | Large Jira Server or Data Center migrations or project-scoped migration |

Review [Migration Methods: API vs. Backup vs. Database](https://docs.ones.com/import-data-into-ones/migration-methods/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool) before choosing a method.

## Documentation

- [Jira & Confluence Migration](https://docs.ones.com/import-data-into-ones/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Atlassian Cloud Migration Guide](https://docs.ones.com/import-data-into-ones/atlassian-cloud-migration-guide/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Server & Network Requirements](https://docs.ones.com/import-data-into-ones/server-network-requirements/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Migration Data Scope](https://docs.ones.com/import-data-into-ones/migration-data-scope/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Troubleshooting & Maintenance](https://docs.ones.com/import-data-into-ones/troubleshooting-maintenance/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool)
- [Repository changelog](./changelog/)

## Feedback and Support

For migration questions, planning guidance, and general feedback, [contact ONES](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool).

Use [GitHub Issues](https://github.com/ONES-com/atlassian-migration-tool/issues) for reproducible migration problems, installation problems, download problems, and documentation corrections. Do not post passwords, tokens, cookies, private URLs, customer data, or unredacted logs in public issues.

For migration assistance involving a customer environment or sensitive information, [contact ONES privately](https://ones.com/contact_us/migration/?utm_campaign=github-ones-com&utm_source=github&utm_medium=onesgithub&utm_content=ONESMigrationTool).
