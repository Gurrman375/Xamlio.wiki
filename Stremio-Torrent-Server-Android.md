Running Stremio Streaming Server with HTTPS inside **Podroid’s** Alpine VM requires passing your **phone’s LAN IP** as `IPADDRESS` so `tsaridas/stremio-docker` generates an HTTPS certificate for its assigned `*.stremio.rocks` domain, then resolving that hostname locally on your network.

### Prerequisites & Network Notes

* **Use your phone’s LAN IP for `IPADDRESS`:** Do not use the VM’s internal IP or `localhost`. Set a **DHCP reservation** on your router for your phone’s MAC/IP so the address—and your generated certificate domain—stay consistent.
* **Port 8080 instead of 443:** Keep port `8080` (`Host port 8080` → `VM port 8080`) rather than `443`.
* **Local name resolution:** Because the generated `*.stremio.rocks` hostname points to a private LAN IP, devices need a way to resolve it locally—either via a **router/LAN DNS record** (works on unrooted Android phones without editing system files) or a **`hosts` file entry** (`/etc/hosts` on Linux/macOS, `C:\Windows\System32\Drivers\etc\hosts` on Windows) on desktop clients.
* **Keep the VM running:** Leave Podroid’s Alpine VM running while streaming, and avoid forwarding port `8080` to the public internet unless you have properly secured access.

1. **Start the VM and Launch the Container with HTTPS:** Podroid App & Terminal.
Open **Podroid**, tap **Start VM**, wait until the status shows **Ready!**, and open the terminal. If you already have an HTTP `stremio` container, remove and recreate it so the new environment variables take effect while keeping the `stremio-data` volume intact:

```sh
podman rm -f stremio 2>/dev/null || true
podman run -d --name stremio \
  -e NO_CORS=1 \
  -e AUTO_SERVER_URL=1 \
  -e IPADDRESS=192.168.1.50 \
  -v stremio-data:/root/.stremio-server \
  -p 8080:8080 \
  tsaridas/stremio-docker:latest

```

**Replace `192.168.1.50` with your phone’s actual Wi-Fi/LAN IP address.**

*Verification:* Running `podman ps` in the terminal lists `stremio` with status `Up` and port `8080->8080/tcp`.


2. **Forward Port 8080 in Podroid:** Settings → Port forwards.
In Podroid, navigate to **Settings → Port forwards → Add** and configure **Host port `8080`**, **VM port `8080`**, and protocol **TCP**.
*Verification:* The port `8080` rule appears as active/enabled in Podroid’s port forwarding list.


3. **Locate the Generated HTTPS Hostname:** Podman Terminal.
Inspect `/root/.stremio-server` inside the container to find the `.pem` certificate filename generated for your `IPADDRESS`:

```sh
podman exec stremio ls -la /root/.stremio-server

```

The hostname embedded in the `.pem` filename (typically `<ip-dashed>.<id>.stremio.rocks`) is your HTTPS domain.
*Verification:* You see a `.pem` certificate file listed under `/root/.stremio-server` and can read its exact `<generated-hostname>`.


4. **Map the Hostname to Your Phone’s LAN IP:** Router / LAN DNS or hosts file.
Create a local DNS A record pointing `<generated-hostname>` to your phone’s LAN IP on your router or local DNS server so unrooted Android clients can resolve it. On Linux, macOS, or Windows clients, you can alternatively add `<phone-LAN-IP> <generated-hostname>` to the local `hosts` file.
*Verification:* Running `nslookup <generated-hostname>` or `ping <generated-hostname>` from a client on the LAN resolves to your phone’s IP address.


5. **Verify HTTPS and Connect Stremio:** Browser & Stremio Settings.
Open `https://<generated-hostname>:8080` in a browser on a client using that DNS/hosts mapping to confirm the HTTPS endpoint responds cleanly, then enter `https://<generated-hostname>:8080` in **Stremio’s streaming-server setup**.
*Verification:* The browser loads the HTTPS endpoint without a host mismatch, and Stremio shows the streaming server connected at `https://<generated-hostname>:8080`.