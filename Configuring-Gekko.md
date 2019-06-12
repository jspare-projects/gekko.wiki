The Platform Gekko uses the `config.js` as a base config file and can be extended. To help with the process of containerization was introduced a several environment variables helping when loading the configurations.

Follow simple table with the environment variables available to be used:

| Config Path                      | Variable                          | Default Value             |
|----------------------------------|-----------------------------------|---------------------------|
| config.api.host                  | GEKKO_API_HOST                    | 127.0.0.1                 |
| config.api.port                  | GEKKO_API_PORT                    | 3000                      |
| config.api.timeout               | GEKKO_API_TIMEOUT                 | 12000                     |
| config.adapter                   | GEKKO_ADAPTER                     | mongodb                   |
| config.mongodb.connectionString  | GEKKO_MONGODB_CONNECTION          | mongodb://localhost/gekko |
| config.redisBeacon.enabled       | GEKKO_REDIS_BEACON_ENABLED        | false                     |
| config.redisBeacon.port          | GEKKO_REDIS_BEACON_PORT           | 6379                      |
| config.redisBeacon.host          | GEKKO_REDIS_BEACON_HOST           | 127.0.0.1                 |
| config.redisBeacon.channelPrefix | GEKKO_REDIS_BEACON_CHANNEL_PREFIX | ''                        |
| config.workspaceSync.enabled     | GEKKO_WORKSPACE_SYNC_ENABLED      | true                        |
| config.workspaceSync.syncInMilis | GEKKO_WORKSPACE_SYNC_IN_MILIS     | 1000 * 60 * 60 * 24       |
| config.workspaceSync.scm         | GEKKO_WORKSPACE_SCM               | 'https://bitbucket.org/jspare-wallet-platform/gekko-strategies.git'                        |
| config.workspaceSync.scmUser     | GEKKO_WORKSPACE_SCM_USER          | ''                        |
| config.workspaceSync.scmPassword | GEKKO_WORKSPACE_SCM_PASSWORD      | ''                        |