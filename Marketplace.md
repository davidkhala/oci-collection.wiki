## OpenVPN
- default port `943`
- Admin  UI: https://<ip>:943/admin
- Client UI: https://<ip>:943/
### Change the random generated default password for your openvpn administrative user
1. Sign in to the Admin Web UI.
2. Click **User Management > User Permissions**.
3. Click **More Settings** for the **openvpn** username.
4. Enter the new password in the **Change Password** field.
5. Click **Save Settings** and **Update Running Server**.

**You cannot connect OpenVPN with its own client App**
> The OpenVPN protocol is not one that is built into the Android operating system for Android devices.
See in https://openvpn.net/vpn-server-resources/connecting-to-access-server-with-android/
