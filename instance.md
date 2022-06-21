## Run commands
requires
- Enable Plugin `Compute Instance Run Command` managed by Oracle Cloud Agent
- IAM: `Allow dynamic-group <instance principal dynamic group> to use instance-agent-command-execution-family in TENANCY where request.instance.id=target.instance.id`
  - Debug by `tail -f /var/log/oracle-cloud-agent/plugins/runcommand/runcommand.log`
- One of supported OS [Oracle Linux, CentOS, Windows Server]
- timeout for a script: The default is one hour. The maximum is 24 hours.
- Default parrallel: 2, up to 5 maximum 
   - To change the default, update the run command configuration file in `cat /etc/oracle-cloud-agent/plugins/runcommand/config.yml`
- Command orchestration is not supported.


[Reference](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/runningcommands.htm)
- troubleshoot
  - log in `tail -f /var/log/oracle-cloud-agent/plugins/runcommand/runcommand.log`
  - `sudo systemctl restart oracle-cloud-agent`
### limitation
- instance use a systemd service(oracle-cloud-agent) to poll command, but the interval is 180s
## instance metadata
[Document](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/gettingmetadata.htm)

### Endpoints
- curl http://169.254.169.254/opc/v1/instance/
- curl http://169.254.169.254/opc/v1/instance/metadata/
- curl http://169.254.169.254/opc/v1/instance/metadata/<"key-name">/

### oci cli extention
`oci-metadata --json`