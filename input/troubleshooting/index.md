<a id="troubleshooting"></a>
# Troubleshoot link failures and resolve routing issues
<!--ASSEMBLY-->

Diagnose and resolve issues with your application network by checking site status, verifying links, and collecting diagnostic data.

A typical troubleshooting workflow is to check all the sites and create debug tar files.

<a id="checking-sites"></a>
## Check sites
<!--PROCEDURE-->

Check site, connector, listener, and link status to confirm that the application network is operating correctly.

Using the `skupper` command-line interface (CLI) provides a simple method to get started with troubleshooting Skupper.

**Procedure**

1. Check the controller on Kubernetes.
   On Kubernetes the controller must be installed before you attempt to create an application network.
2. Check the site status for a cluster:

   ```bash
   skupper site status

   NAME    STATUS  MESSAGE
   west    Ready   OK
   ```

   The output shows:

   - Sites exist in the specified namespace on Kubernetes.
   - On other platforms, the status shows all sites for the user.

   On Kubernetes, you can also check the resource, for example:

   ```bash
   kubectl get site -o yaml
   
   apiVersion: v1
   items:
   - apiVersion: skupper.io/v2alpha1
     kind: Site
     metadata:
       annotations:
         kubectl.kubernetes.io/last-applied-configuration: |
           {"apiVersion":"skupper.io/v2alpha1","kind":"Site","metadata":{"annotations":{},"name":"west","namespace":"default"}}
       creationTimestamp: "2025-02-24T09:33:51Z"
       generation: 1
       name: west
       namespace: default
       resourceVersion: "701"
       uid: d6bc9342-6f7e-4f9a-a643-053a6a0e2335
     status:
       conditions:
       - lastTransitionTime: "2025-02-24T09:33:51Z"
         message: OK
         observedGeneration: 1
         reason: Ready
         status: "True"
         type: Configured
       - lastTransitionTime: "2025-02-24T09:34:21Z"
         message: OK
         observedGeneration: 1
         reason: Ready
         status: "True"
         type: Ready
       - lastTransitionTime: "2025-02-24T09:34:21Z"
         message: OK
         observedGeneration: 1
         reason: Ready
         status: "True"
         type: Running
       controller:
         name: skupper-controller
         namespace: default
         version: 2.1.1-rc1
       defaultIssuer: skupper-site-ca
       message: OK
       network:
       - id: d6bc9342-6f7e-4f9a-a643-053a6a0e2335
         name: west
         namespace: default
         platform: kubernetes
         version: 2.1.1-rc1
       sitesInNetwork: 1
       status: Ready
   kind: List
   metadata:
     resourceVersion: ""
   ```

   If this command fails, check the controller.

3. Check connectors and listeners:

   ```bash
   skupper connector status
   
   NAME    STATUS  ROUTING-KEY     SELECTOR        HOST    PORT    HAS MATCHING LISTENERMESSAGE
   backend Ready   backend         app=backend             8080    true                 OK
   ```

   The output shows:

   - There is one connector, named `backend`.
   - The connector uses the `backend` routing key and port `8080`.

   This result shows that you can create a listener using the `backend` routing key and port `8080` on a different site to access the `backend` service.

**Additional resources**

- [Checking links](#checking-links)
- [Creating a Skupper debug tar file](#debug-dump)

<a id="checking-links"></a>
## Check links
<!--PROCEDURE-->

Check link status to confirm that sites can exchange traffic across the application network.

You must link sites before you can expose services on the network.

> **NOTE:**
> By default, tokens expire after 15 minutes and you can only use a token once.
> Generate a new token if the link is not connected.


**Procedure**

1. Check the link status:

   ```bash
   skupper link status -n east
   
   NAME                                            STATUS  COST    MESSAGE
   west-48b5feee-89e9-4a53-b8d0-e94304cc951f       Ready   1       OK
   ```

   A link exists from the specified site to another site, meaning a token from another site was applied to the specified site.

   The status of the link must be `Ready` to allow service traffic.

   > **NOTE:**
   > You must run `skupper link status` on a linking site.

   If you use this command on a connecting site, there is a message:

   ```
   skupper link status -n west

   There are no link resources in the namespace
   ```

**Additional resources**

- [Checking sites](#checking-sites)
- [Creating a Skupper debug tar file](#debug-dump)

<a id="debug-dump"></a>
## Create a Skupper debug tar file
<!--PROCEDURE-->

Create a debug tar file containing diagnostic information about a Skupper site to troubleshoot issues or share with support.

The `skupper debug dump` command creates a compressed tarball (`.tar.gz`) containing logs, configurations, and resource status from a site. The output file is named using the pattern `<filename>-<namespace>-<datetime>.tar.gz`. If no filename is provided, it defaults to `skupper-dump`.

This procedure applies to both Kubernetes and local system sites.

**Procedure**

1. Create the debug tar file for a site:

   ```bash
   skupper debug dump
   ```

   Or specify a custom filename:

   ```bash
   skupper debug dump mysite-debug
   ```

   The command creates a file such as `skupper-dump-default-20250526-143022.tar.gz`.

2. Extract the tar file to examine its contents:

   ```bash
   mkdir skupper-dump
   tar -xzf skupper-dump-default-20250526-143022.tar.gz -C skupper-dump
   cd skupper-dump
   ```

3. Check the Skupper and platform versions:

   - `/versions/kubernetes.yaml` - Kubernetes version (on Kubernetes platforms)
   - `/versions/skupper.yaml` - Versions of Skupper components

4. Check the site configuration and ingress:

   - `/site-namespace/resources/Site-<name>.yaml` - Site specification and status
   - `/site-namespace/resources/RouterAccess-<name>.yaml` - Ingress and access type configured for the site

5. Check linking and service configuration:

   - `/site-namespace/resources/Link-<name>.yaml` - Link status between sites
   - `/site-namespace/resources/Accessgrant-<name>.yaml` - Access grants for tokens
   - `/site-namespace/resources/AccessTokens-<name>.yaml` - Token usage information
   - `/site-namespace/resources/Connector-<name>.yaml` - Connector configuration and status
   - `/site-namespace/resources/Listener-<name>.yaml` - Listener configuration and status

   You may notice resources that contain labels prefixed with `internal.skupper.io/`.

   > **NOTE:**
   > Labels prefixed with `internal.skupper.io/` are **internal-only**. They are subject to change without notice in future versions of Skupper. Do not modify, delete, or build automation that depends on the state or existence of these labels.

**Verification**

- Verify the tar file exists in the current directory by running `ls -l skupper-dump*.tar.gz`.
- Verify the extracted directory contains the expected subdirectories: `versions/`, `site-namespace/`.

**Additional resources**

- [Checking sites](#checking-sites)
- [Checking links](#checking-links)
- [Check certificate expiry](#debug-cert-expiry)
- [Inspect and clean up stale TCP connections](#debug-connections)
- [Troubleshooting the Dynamic System Controller](#dynamic-system-controller)

<a id="debug-cert-expiry"></a>
## Check certificate expiry
<!--PROCEDURE-->

Use `skupper debug cert-inspect` to decode and display X.509 certificates managed by Skupper, including their validity periods, so you can identify expired or soon-to-expire certificates before they cause connection failures.

**Procedure**

1. List all certificates in the namespace with their validity periods:

   ```bash
   skupper debug cert-inspect
   ```

   Review the `Not Before` and `Not After` fields in the output to find certificates that have expired or are close to expiry.

2. Inspect a specific certificate by name for full details:

   ```bash
   skupper debug cert-inspect skupper-local-server
   ```

   The output includes the subject, issuer, SANs, and validity period.

3. To inspect a certificate file directly (for example, from a `skupper debug dump` archive):

   ```bash
   skupper debug cert-inspect --file /path/to/tls.crt
   ```

4. To get the output in a structured format for scripting:

   ```bash
   skupper debug cert-inspect -o yaml
   skupper debug cert-inspect skupper-local-server -o json
   ```

**Additional resources**

- [Creating a Skupper debug tar file](#debug-dump)

<a id="debug-connections"></a>
## Inspect and clean up stale TCP connections
<!--PROCEDURE-->

Use `skupper debug conn` to inspect live TCP connections through the router and identify or close connections that are idle or stuck.

**Procedure**

1. Check whether any router ports carry an unexpectedly high number of connections:

   ```bash
   skupper debug conn --list-ports
   ```

   The output shows each port with its inbound and outbound connection counts and the correlated routing key and resource. Counts that are much higher than expected may indicate leaked or stale connections.

   > **NOTE:** On Kubernetes, the port shown is the router-internal allocated port (such as `1024`), not the `spec.port` value from the Listener resource.

2. List active connections to look for large idle times:

   ```bash
   skupper debug conn
   ```

   Each row shows the TCP state, idle time in seconds, routing key, and correlated resource name. Connections with idle times significantly above normal traffic patterns may be orphaned.

   To narrow the output, filter by routing key, TCP state, or resource kind:

   ```bash
   skupper debug conn --routing-key backend:8080
   skupper debug conn --state FIN-WAIT-2
   skupper debug conn --kind listener,connector
   ```

3. Close idle connections that exceed the idle threshold:

   > **WARNING:** `--execute` closes matching connections immediately. Each closed connection also closes the other leg of its flow on the connector's port. Run the command without `--execute` first to review what will be closed.

   ```bash
   skupper debug conn --idle-threshold 3600 --execute
   ```

   To target a specific port or routing key:

   ```bash
   skupper debug conn --port 1024 --idle-threshold 14400 --execute
   skupper debug conn --routing-key backend:8080 --idle-threshold 7200 --execute
   ```

   To get machine-readable output for scripting:

   ```bash
   skupper debug conn --output json
   skupper debug conn --list-ports --output json
   ```

**Additional resources**

- [Creating a Skupper debug tar file](#debug-dump)
- [Checking sites](#checking-sites)

<a id="dynamic-system-controller"></a>
## Troubleshoot the Dynamic System Controller
<!--PROCEDURE-->

Diagnose issues with the Dynamic System Controller on Docker and Podman platforms when YAML (YAML Ain't Markup Language) resources are not being automatically detected or processed.

By default, the reload type is set to `manual`, meaning resources must be processed by using `skupper system start` and `skupper system reload` for subsequent changes.

**Procedure**

1. Verify the controller is configured for auto-reload:

   Check the system controller container logs:
   ```bash
   podman logs <username>-skupper-controller
   # or
   docker logs <username>-skupper-controller
   ```

   Look for the configuration line:
   ```
   INFO System Reload: type=auto
   ```

2. Monitor resource detection:

   When the controller detects a new resource file, it logs:
   ```
   Resource has been created: backend.yaml
   ```

   If you do not see this message after copying a YAML file to the `/input/resources` directory, check:
   - The file is in the correct directory for the namespace
   - The file has valid YAML syntax
   - The file has correct permissions

3. Verify resource processing:

   Check that files copied to the `/input/resources` directory appear in the `/runtime/resources` directory after processing.

   Check the status of resources using the CLI:
   ```bash
   skupper connector status
   skupper listener status
   skupper link status
   ```

4. Review controller logs for errors:

   Look for processing errors or validation failures:
   ```bash
   podman logs <username>-skupper-controller | grep -i error
   # or
   docker logs <username>-skupper-controller | grep -i error
   ```

**Additional resources**

- [Creating a Skupper debug tar file](#debug-dump)
- [Checking sites](#checking-sites)

