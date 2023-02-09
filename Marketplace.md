# Grafana dashboards marketplace
- There are also a number of [pre-built dashboards](https://grafana.com/grafana/dashboards/?search=OCI) for monitoring most OCI components available
## OpenVPN
- default port `943`
- Admin  UI: https://\<FQDN\>:943/admin
- Client UI: https://\<FQDN\>:943/
### Change the random generated default password for your openvpn administrative user
1. Sign in to the Admin Web UI.
2. Click **User Management > User Permissions**.
3. Click **More Settings** for the **openvpn** username.
4. Enter the new password in the **Change Password** field.
5. Click **Save Settings** and **Update Running Server**.

### post-install
1. change hostname: The configured hostname or IP address is used to inform the VPN clients of the identity of the Access Server needs to set up a VPN with. By default, this is configured to the private IP address of the instance the Access Server is running on. This needs to be changed by logging into the Admin web portal. VPN clients will be unable to connect to the Access Server if this is not changed to the public IP address of the Access Server or a hostname that resolves to the public IP address of the Access Server.
  1. **Configuration** -> **Network Settings**


**You cannot connect OpenVPN with its own client App**
> The OpenVPN protocol is not one that is built into the Android operating system for Android devices.
See in https://openvpn.net/vpn-server-resources/connecting-to-access-server-with-android/
