## Creating a server
`mongod` is a primary daemon service for a MongoDB system. It handles:
- Connection requests
- Persisting your data
A **daemon** is a computer program that runs as a background service. The have a **d** appended to their name, hence `mongod`.

> [!NOTE]
> `systemctl` (stands for "system control") command is used to check services that are running on our machine.

### Useful commands
- `sudo systemctl status mongod` checks the status of mongo server
- `sudo systemctl start mongod` starts the server
- `sudo systemctl stop mongod` stops the server
- `sudo systemctl restart mongod` restarts the server

`/ect/mongod.conf` is a configuration file for `mongod` (after changing settings the server has to be restarted).

### Logs
- `db.serverCmdLineOpts().parsed.systemLog.path` locate the logs
- `show logs` shows tag logs
- `show log <tag>` show logs for a particular tag
- `show log` defaults to `global` logs

## Self-Managed Backup & Recovery
Recovery Point Objective (**RPO**) - maximum acceptable amount of data loss that a business can tolerate in the event of a disruption, expressed as an amount of time
Recovery Time Objective (**RTO**) - maximum amount of time that a business can tolerate after an outage before the disruption makes normal business operations intolerable.