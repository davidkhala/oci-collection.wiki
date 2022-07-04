### Network Command Center
Network Path Analyzer
- it based on [batfish](https://github.com/batfish/batfish)

### Restriction
- The VNC server is not directly accessible from clients outside of this VM.
  - An SSH tunnel should be used to enable external and secure access to the VNC server.
  - By default, the listen port for VNC session :1 is 5901, session :2 is 5902, and so on.
  - `ssh -i <path_to_private_key> -L 5901:localhost:5901 opc@<VM_IP_address> -N`


