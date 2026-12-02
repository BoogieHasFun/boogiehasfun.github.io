# Hosted on: 
  - https://boogiehas.fun

# Self-hosting
### Local hosting w/ python
  1. Get Python if you don't have it for some reason
  2. Start the local server: `python -m http.server` or `python3 -m http.server`, or `py -m http.server` 
  3. Access the website with `localhost:8080` on the computer running the website (the server), to access the website on another device you must find the servers local IP and go to `[server_local_IP]:8080` (device and server must be on the same network)
### Finding your local ip
  Windows: Run `ipconfig` in CMD or Powershell, look for an adapter named something like `Wireless LAN adapter Wi-Fi:` or `Ethernet adapter Ethernet:` with `IPv4 Address.....` under it
  <br>Linux: Run `ip address`, can be shortened to `ip a`  
  <br>MacOS: run `ifconfig`  
  if that don't work search it up
