<a id="system-creating-site-cli"></a>
# Create a site on a local system using the CLI
<!--ASSEMBLY-->

Using the skupper command-line interface (CLI) allows you to create and manage Skupper sites from the context of the current user.

A typical workflow is to create a site, link sites together, and expose services to the application network.

A *local system* includes Docker, Podman or Linux system.

If you require more than one site, specify a unique namespace when using  `skupper`, for example `skupper --namespace second-site ...`.


<a id="system-checking-cli"></a>
## Check the Skupper CLI and environment
<!--PROCEDURE-->

Installing the skupper command-line interface (CLI) provides a simple method to get started with Skupper.

**Procedure**

1. Install the Skupper CLI.

2. Verify the installation.
   ```bash
   skupper version
   
   COMPONENT               VERSION
   cli                     {{skupper_cli_version}}
   ```

3. For podman sites:

   Ensure the Podman socket is available. To enable it:
   ```bash
   systemctl --user enable --now podman.socket
   ```
   Enable lingering to ensure the site persists over logouts:
   ```bash
   loginctl enable-linger <username>
   ```

<a id="system-creating-simple-site-cli"></a>
## Create a simple site using the CLI on local systems
<!--PROCEDURE-->

Use the Skupper CLI to create a site on a local system.

**Prerequisites**

* The `skupper` CLI is installed.

By default, all sites are created with the namespace `default`.
On non-Kubernetes sites, you can create multiple sites per-user by specifying a *namespace*, for example:

```bash
skupper site create systemd-site -p linux -n linux-ns
skupper site create docker-site -p docker -n docker-ns
```

**Procedure**

1. Set the `SKUPPER_PLATFORM` for type of site you want to install:

   * `podman`
   * `docker`
   * `linux`

2. Install the controller for Podman and Docker sites:

   ```bash
   skupper system install
   ```
   This runs a container to support site, link and service operations.
   This feature is not available on Linux local system sites (systemd).

   **Optional:** Enable the dynamic system controller to automatically process YAML resources and commands:
   ```bash
   export SKUPPER_SYSTEM_RELOAD_TYPE=auto
   skupper system install
   ```
   Alternatively, you can enable this feature with:
   ```bash
   skupper system install --reload-type auto
   ```
   With this feature enabled, you can create sites, links, connectors and listeners without needing a system reload to apply your configuration.

   When `--reload-type auto` is used, a `skupper-site-service-enabler.service` systemd unit is also installed. This service monitors Skupper namespace directories and automatically enables, starts, and restarts site services when changes are detected. The enabler service is removed when you run `skupper system uninstall`.

   For rootless (non-root) installations, the enabler runs as a user systemd service. To ensure it starts on boot and persists across logouts, enable lingering for your user:
   ```bash
   loginctl enable-linger <username>
   ```

   **Note:** When the dynamic system controller is enabled, the `skupper system start`, `skupper system reload`, and `skupper system stop` commands are not needed as configuration changes are automatically applied.

3. Create a site:

   ```bash
   skupper site create <site-name>
   ```
   For example:
   ```bash
   skupper site create my-site
   
   Waiting for status...
   Site "my-site" is ready.
   ```
   While the site is created, the site is not running at this point.
   To run the site:
   ```bash
   skupper system start
   ```

<a id="system-deleting-site-cli"></a>
## Delete a site using the CLI on local systems
<!--PROCEDURE-->

Delete a Skupper site on a local system by using the CLI.

**Prerequisites**

* The `skupper` CLI is installed.

**Procedure**

1. Enter the following command to delete a site:
   ```bash
   skupper site delete <sitename>
   skupper system stop
   ```

2. You can also uninstall the controller after deleting all existing sites:
   ```bash
   skupper system uninstall
   ```

<a id="system-creating-site-bundle"></a>
## Provision and deploy site bundles
<!--PROCEDURE-->

Create a site bundle when you want to prepare a site on one system and install it on a remote host.

Sometimes, you might want to create all the configuration for a site and apply it automatically to a remote host.
To support this, Skupper allows you create a bundle as a `.tar.gz` archive or a shell script to start the remote site.


**Prerequisites**

* The `skupper` CLI is installed. The CLI is not required on the remote site.

**Procedure**

1. Set the `SKUPPER_PLATFORM` for type of site you want to install:

   * `podman`
   * `docker`
   * `linux`

2. Install the controller for Podman and Docker sites:

   ```bash
   skupper system install
   ```
   This runs a container to support site, link and service operations.
   This feature is not available on Linux local system sites (systemd).

   **Optional:** Enable the Dynamic System Controller to automatically process YAML resources:
   ```bash
   export SKUPPER_SYSTEM_RELOAD_TYPE=auto
   skupper system install
   ```
   With this feature enabled, you can create sites, links, connectors and listeners without needing a system reload to apply your configuration.

   When `--reload-type auto` is used, a `skupper-site-service-enabler.service` systemd unit is also installed. This service monitors Skupper namespace directories and automatically enables, starts, and restarts site services when changes are detected. For rootless installations, enable lingering so the service persists across logouts:
   ```bash
   loginctl enable-linger <username>
   ```

   **Note:** When the dynamic system controller is enabled, the `skupper system start`, `skupper system reload`, and `skupper system stop` commands are not needed as configuration changes are automatically applied.

3. Create a site:

   ```bash
   skupper site create <site-name>
   ```
   For example:
   ```bash
   skupper site create remote-site
   
   Waiting for status...
   Site "remote-site" is ready.
   ```
   While the site is created, the site is not running and that is not a requirement for this usecase.

4. Create the bundle:
   ```bash
    skupper system generate-bundle remote-site
   ```
   By default, the bundle is a `.tar.gz` archive.
   To generate a shell script instead, use `--type shell-script`:
   ```bash
    skupper system generate-bundle --type shell-script remote-site
   ```

   **Link access in bundles:** If the site was created with `--enable-link-access`, the bundle automatically includes a `RouterAccess` using ports 55671 (inter-router) and 45671 (edge) with loopback SANs (`127.0.0.1`, `localhost`). A warning is printed when this happens. This default is sufficient for local testing, but if other sites must reach this site via an external hostname or IP address, provide an explicit `RouterAccess` YAML in an input directory and pass it with `--input`:
   ```yaml
   apiVersion: skupper.io/v2alpha1
   kind: RouterAccess
   metadata:
     name: remote-site-access
   spec:
     roles:
       - name: inter-router
         port: 55671
       - name: edge
         port: 45671
     subjectAlternativeNames:
       - my-host.example.com
       - 203.0.113.10
   ```
   ```bash
    skupper system generate-bundle --input ./bundle-input remote-site
   ```

   The output shows the location of the generated bundle, for example:
   ```text
   Site "remote-site" has been created (as a distributable bundle)
   Installation bundle available at: /home/user/.local/share/skupper/bundles/remote-site.tar.gz
   Default namespace: default
   Default platform: podman
   ```
5. Transfer the bundle to the remote location.

   For a `.tar.gz` bundle, uncompress the file in an appropriate location:
   ```bash
   tar -xzvf remote-site.tar.gz
   ```

6. Start the site:

   For a `.tar.gz` bundle:
   ```bash
   install.sh
   ```

   For a shell script bundle, run the script directly:
   ```bash
   bash remote-site.sh
   ```
   The site is now running, you can verify with `skupper site status` if the CLI is installed at that location.


[cli-ref]: https://skupperproject.github.io/refdog/commands/index.html
