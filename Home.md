## Utility Client Manual

**Utility Client** is a versatile command-line tool designed to manage Utility Server's operations, including configuration management, client onboarding, caching, logging, and system monitoring. It supports both standard CLI and an interactive shell mode.

---

#### 1.   [Installation](Installation)
#### 2.   [Execution Modes](Execution-Modes)
#### 3.   [Configuration](Configuration)
#### 4.   [Client Management](Client-Management)
#### 5.   [Cache Management](Cache-Management)
#### 6.   [Log Management](Log-Management)
#### 7.   [User & Security Operations](User-And-Security-Operations)
#### 8.   [Statistics & Plans](Statistics-And-Plans)
#### 9.   [Session Management](Session-Management)
#### 10.   [Miscellaneous](Miscellaneous)
#### 11.   [Command Reference](Command-Reference)

---

## Command Reference

| Command                    | Description                                      |
|----------------------------|--------------------------------------------------|
| -activateAccount           | Activate an account using email ID              |
| -assignNewPlan             | Assign a new plan to a client                   |
| -clearHistory              | Clear all historical commands (interactive)     |
| -downloadLogReport         | Download log reports                            |
| -fetchLiveLogs             | Fetch live system logs                          |
| -getStats=<MONTH>          | Retrieve monthly stats                          |
| -help                      | Show help info                                  |
| -history                   | Show past commands (interactive only)           |
| -listClients               | List all configured clients                     |
| -loadClient=<...>          | Load or switch to a specific client             |
| -login                     | Login to your account                           |
| -logout                    | Logout from current session                     |
| -myOrders                  | View your confirmed orders                      |
| -onboardClient             | Start onboarding a new client                   |
| -printConfig               | Display current config                          |
| -purgeAllCache             | Clear all cache data                            |
| -purgeURLCache             | Purge specific URLs from cache                  |
| -pushAccessKey             | Set a new access key                            |
| -pushSecretKey             | Set a new secret key                            |
| -reloadMyConf              | Reload cached configs                           |
| -resetPassword             | Trigger password reset                          |
| -rotateAccessKey           | Rotate access key                               |
| -rotateSecretKey           | Rotate secret key                               |
| -setActiveModule           | Set the active module                           |
| -setConfig                 | Configure Utility Client                        |
| -showPlans                 | List available plans                            |
| -sitemap                   | Manage sitemap (Add, Update, Flush, etc.)       |
| -terminateSession          | End all active sessions                         |
| -update                    | Update Utility Client (requires `sudo`)         |
| -updateTTL=<TTL>           | Set TTL for cached entries                      |
| -validateTxn=<txn>         | Validate a transaction ID                       |
| -ver                       | Display Utility Client version                  |
| -warmupCache               | Prefetch & warm cache                           |
| -whitelistIPs              | Whitelist IPs for access                        |
| -whoami                    | Show current logged-in user                     |

