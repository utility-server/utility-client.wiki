## Utility Client Manual

**Utility Client** is a versatile command-line tool designed to manage Utility Server's operations, including configuration management, client onboarding, caching, logging, and system monitoring. It supports both standard CLI and an interactive shell mode.

---

#### 1.   [Installation](#installation)
#### 2.   [Execution Modes](#execution-modes)
#### 3.   [Configuration](#configuration)
#### 4.   [Client Management](#client-management)
#### 5.   [Cache Management](#cache-management)
#### 6.   [Log Management](#log-management)
#### 7.   [User & Security Operations](#user--security-operations)
#### 8.   [Statistics & Plans](#statistics--plans)
#### 9.   [Session Management](#session-management)
#### 10.   [Miscellaneous](#miscellaneous)
#### 11.   [Command Reference](#command-reference)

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

