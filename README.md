# Travis Nintai

**Senior Oracle DBA | Cloud Database Engineer, Oracle and AWS**

Senior Oracle Database Administrator with 10+ years running enterprise Oracle environments (11g through 26ai): RAC, Data Guard, ASM, RMAN, OEM, Exadata, GoldenGate, and CDB/PDB multitenant architecture. Oracle-to-AWS migration lead, on-prem to EC2 and RDS using DMS, Data Pump, and CloudFormation. Also work across PostgreSQL and SQL Server, and build MySQL labs and reference tooling.

## Focus areas

- Oracle database administration and engineering
- High availability and disaster recovery (RAC, Data Guard, Multi-AZ RDS)
- Performance tuning (AWR, ASH, ADDM, SQL tuning)
- Backup and recovery (RMAN, point-in-time recovery)
- Oracle-to-AWS database migration
- Database automation (Bash, PowerShell, Ansible)
- Database security hardening (TDE, TLS, STIG compliance)
- Multi-platform DBA: PostgreSQL, MySQL, SQL Server

## Selected repositories

- [oracle-dba-toolkit](https://github.com/Travis-Nintai/oracle-dba-toolkit): daily monitoring utilities, health checks, tablespace pressure, sessions, backup status
- [oracle-performance-tuning](https://github.com/Travis-Nintai/oracle-performance-tuning): AWR/ASH analysis, top-SQL and session diagnostics, execution plan analysis, high-CPU troubleshooting runbook
- [oracle-rman-backup-recovery](https://github.com/Travis-Nintai/oracle-rman-backup-recovery): RMAN backup strategy, recovery readiness checks, restore validation workflow, and point-in-time recovery runbook
- [oracle-dataguard-ha-dr](https://github.com/Travis-Nintai/oracle-dataguard-ha-dr): Data Guard standby monitoring, broker operations, protection modes, and switchover/failover runbooks
- [oracle-to-aws-migration](https://github.com/Travis-Nintai/oracle-to-aws-migration): Oracle to AWS migration, migration readiness check, DMS and Data Pump workflows, EC2 versus RDS comparison, and cutover checklist
- [oracle-edition-based-redefinition-lab](https://github.com/Travis-Nintai/oracle-edition-based-redefinition-lab): Edition-Based Redefinition lab, online application upgrades with editions, editioned PL/SQL, editioning views, crossedition triggers, and cutover with rollback
- [postgresql-dba-toolkit](https://github.com/Travis-Nintai/postgresql-dba-toolkit): PostgreSQL health checks, blocking-session monitor, backup and recovery, streaming replication status and setup, vacuum and bloat checks, EXPLAIN ANALYZE query tuning, connection management and logging review, pg_stat_statements workload analysis, and an RDS PostgreSQL readiness check with AWS notes, with a Bash runner with logging and exit codes
- [sqlserver-dba-toolkit](https://github.com/Travis-Nintai/sqlserver-dba-toolkit): SQL Server health checks, backup verification from msdb history, log-shipping monitoring, blocking and deadlock analysis, wait statistics, index maintenance, TempDB checks, Always On monitoring, AWS hosting inventory with an RDS versus EC2 decision guide, Agent job health, database file and capacity checks, login, user, and role security review, Query Store health and top query check, restore readiness with log chain continuity, and index usage health (missing, unused, and write-heavy indexes)
- [mysql-dba-toolkit](https://github.com/Travis-Nintai/mysql-dba-toolkit): MySQL health check, replication status tested on a local source/replica pair, slow query analysis from statement digests, InnoDB status checks, Performance Schema wait, I/O, and memory analysis, schema and index health check, mysqldump backup with binary log point-in-time recovery, and an RDS MySQL readiness check with AWS notes, built and tested as a local lab
- [database-security-hardening](https://github.com/Travis-Nintai/database-security-hardening): cross-platform hardening audits and guides, starting with SQL Server (version and support status, authentication mode, login auditing, surface area configuration, TDE, connection encryption, SQL Server Audit, and linked servers), now with a MySQL hardening audit (version and support status including the MySQL 8.0 end of life, authentication plugins, accounts and privileges, password policy, encryption, audit logging, and risky settings) and a PostgreSQL hardening audit (version and support status including the PostgreSQL 14 end of life, pg_hba.conf authentication, roles and password state, TLS, audit logging, WAL archiving, and risky settings)
