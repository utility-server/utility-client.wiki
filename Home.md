## Utility Client Documentation

### Summary

**Utility Client** is a versatile tool designed to streamline the management of your Utility Server's configuration. It empowers you to download logs, monitor stats, manage cache, whitelist IPs, and much more. The client operates in two modes: direct command mode from the bash and interactive mode with its own shell.

### Table of Contents

1. **Introduction**
    - Overview
    - Purpose
    - Modes of Operation

2. **Setting Up Utility Client on Linux**
    - Download Utility Client
    - Install Utility Client

3. **Configuring Utility Client**
    - Running the `-setConfig` Command
    - Required Information for Configuration

4. **Managing Multiple Configurations**
    - Configuring Multiple Clients
    - Reviewing Loaded Configuration
    - Listing and Loading Clients

5. **Reloading Server Cache Configuration**
    - Command for Reloading Configuration

6. **Cache Management**
    - Purging Full Cache
    - Purging URL-Specific Cache
    - Updating Time To Live (TTL)
    - Cache Warmup

7. **Whitelisting IPs**
    - Command for Whitelisting IPs

8. **Viewing Stats**
    - Command for Viewing Stats

9. **User Account Management**
    - Activating an Account
    - Logging In and Out
    - Requesting Password Reset

10. **Client Onboarding**
    - Initiating Client Onboarding

11. **Downloading and Monitoring Logs**
    - Downloading Log Reports
    - Fetching Live Logs

12. **Updating and Managing Keys**
    - Pushing Access and Secret Keys
    - Rotating Access and Secret Keys

13. **Validating Transactions**
    - Command for Validating Transactions

14. **Viewing Available Plans**
    - Command for Showing Available Plans

15. **Updating Utility Client**
    - Command for Updating to Latest Version

16. **Session Management**
    - Terminating Active Sessions

17. **Viewing User Information**
    - Displaying Logged-In User
    - Displaying Utility Client Version

18. **Help**
    - Showing Detailed Usage Information

### Detailed Sections

1. **Introduction**

   **Utility Client** is a versatile tool designed to streamline the management of your Utility Server's configuration. It empowers you to download logs, monitor stats, manage cache, whitelist IPs, and much more. The client operates in two modes:
   - **Direct Command Mode:** Run commands directly from the bash shell.
   - **Interactive Mode:** Start Utility Client's own shell to accept direct commands.

2. **Setting Up Utility Client on Linux**

   **Download Utility Client:**

   ```bash
   $ wget https://github.com/utility-server/utility-client/raw/main/UtilityClient-Debin-amd64-3.02.deb
   ```

   **Install Utility Client:**

   ```bash
   $ sudo dpkg -i UtilityClient-Debin-amd64-3.02.deb
   ```

3. **Configuring Utility Client**

   Use the `-setConfig` command to configure Utility Client. Here’s how to execute it:

   ```bash
   $ utility-client -setConfig
   ```

   **Prompts:**

   Upon running the command, you’ll be prompted to provide the following information:

   * Registered Domain (e.g., [www.yourbusiness.com](https://www.yourbusiness.com))
   * ClientID (Your Client ID)
   * End Point (As shared)
   * Access Key (Access Key as shared)
   * Client Secret (Client Secret as shared)
   * SitemapURL (e.g., [https://www.mydomain.com/sitemap.xml](https://www.mydomain.com/sitemap.xml))
   * ConcurrentThread (Number of Concurrent Threads)

4. **Managing Multiple Configurations**

   **Configuring Multiple Clients:**

   Follow the steps mentioned in "Configuring Utility Client" for each client. Each configuration will generate a separate file named `common-client-[CLIENT ID].conf`. The last configured client will be preloaded and activated by default.

   **Reviewing Loaded Configuration:**

   ```bash
   $ utility-client -printConfig
   ```

   **Listing and Loading Clients:**

   ```bash
   # List all configurations
   $ utility-client -loadClient=<LIST>

   # Load a specific configuration
   $ utility-client -loadClient="<CLIENT ID>"
   ```

5. **Reloading Server Cache Configuration**

   ```bash
   $ utility-client -reloadMyConf
   ```

6. **Cache Management**

   **Purging Full Cache:**

   ```bash
   $ utility-client -purgeAllCache
   ```

   **Purging URL-Specific Cache:**

   ```bash
   # Purge cache for a single URL
   $ utility-client -purgeURLCache <URI>

   # Purge cache for multiple URLs from a file
   $ utility-client -purgeURLCache ./path/to/URLlist_FILE
   ```

   **Updating Time To Live (TTL):**

   ```bash
   $ utility-client -updateTTL=<TTL>
   ```

   **Cache Warmup:**

   ```bash
   # Warmup cache from Sitemap.xml
   $ utility-client -warmupCache

   # Warmup cache from a URL list file
   $ utility-client -warmupCache ./path/to/URLlist_FILE
   ```

7. **Whitelisting IPs**

   ```bash
   $ utility-client -whitelistIPs <Space separated IPV4 and IPV6>
   ```

8. **Viewing Stats**

   ```bash
   $ utility-client -getStats=<MONTH>
   ```

9. **User Account Management**

   **Activating an Account:**

   ```bash
   $ utility-client -activateAccount
   ```

   **Logging In and Out:**

   ```bash
   # Log in
   $ utility-client -login

   # Log out
   $ utility-client -logout
   ```

   **Requesting Password Reset:**

   ```bash
   $ utility-client -resetPassword
   ```

10. **Client Onboarding**

    **Initiating Client Onboarding:**

    ```bash
    $ utility-client -onboardClient
    ```

11. **Downloading and Monitoring Logs**

    **Downloading Log Reports:**

    ```bash
    $ utility-client -downloadLogReport
    ```

    **Fetching Live Logs:**

    ```bash
    $ utility-client -fetchLiveLogs
    ```

12. **Updating and Managing Keys**

    **Pushing Access and Secret Keys:**

    ```bash
    # Push a new access key
    $ utility-client -pushAccessKey

    # Push a new secret key
    $ utility-client -pushSecretKey
    ```

    **Rotating Access and Secret Keys:**

    ```bash
    # Rotate the access key
    $ utility-client -rotateAccessKey

    # Rotate the secret key
    $ utility-client -rotateSecretKey
    ```

13. **Validating Transactions**

    ```bash
    $ utility-client -validateTxn=<transaction>
    ```

14. **Viewing Available Plans**

    ```bash
    $ utility-client -showPlans
    ```

15. **Updating Utility Client**

    ```bash
    $ utility-client -update
    ```

16. **Session Management**

    ```bash
    $ utility-client -terminateSession
    ```

17. **Viewing User Information**

    **Displaying Logged-In User:**

    ```bash
    $ utility-client -whoami
    ```

    **Displaying Utility Client Version:**

    ```bash
    $ utility-client -ver
    ```

18. **Help**

    ```bash
    $ utility-client -help
    ```

### Operating Modes

1. **Direct Command Mode**

   Run commands directly from the bash shell:

   ```bash
   $ utility-client -command arguments
   ```

2. **Interactive Mode**

   Start Utility Client's own shell to accept direct commands. To enter interactive mode:

   ```bash
   $ utility-server
   ```

   The prompt will change to:

   ```bash
   ֎> -command arguments
   ```