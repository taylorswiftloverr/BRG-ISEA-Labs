Lab 3A DNS and HTTPS
I connected a DuckDNS hostname to my Azure Ubuntu server, published the Apache default page, and enabled HTTPS with a Let's Encrypt certificate. The screenshots record the configuration and test results during the lab.
Checking Apache and DNS
The server was isea-ubuntu, accessed as azureuser. Its recorded public IPv4 address was 172.197.168.91. I enabled Apache and checked its service state and local HTTP response before testing the public hostname.
systemctl is-active apache2
curl -I http://localhost

The results were active and HTTP/1.1 200 OK. This established that Apache responded on the server itself; the next check was whether the hostname resolved to the intended public address.
<img width="633" height="293" alt="image" src="https://github.com/user-attachments/assets/161800ef-dda7-43a2-8a2e-36fdd1f4cb1d" />
Figure 1. Apache is active and the localhost HTTP request returns 200 OK on the Azure VM.
dig +short jay-isea-lab2026.duckdns.org A

I configured the DuckDNS A record to point to the VM. The dig answer was 172.197.168.91, matching the address used during the lab. An A record maps a hostname to an IPv4 address.
<img width="634" height="59" alt="image" src="https://github.com/user-attachments/assets/ff28a64d-3787-4505-b439-ce55056937ea" />
Figure 2. The DuckDNS hostname resolves to the recorded Azure public IP.

Reaching the public website
I opened http://jay-isea-lab2026.duckdns.org in a browser. The Apache default page loaded through the public hostname. The Azure network rule allowed TCP ports 80 and 443 for web traffic, while administrative SSH access remained restricted to my client IP.
<img width="628" height="490" alt="image" src="https://github.com/user-attachments/assets/b1cfc914-7817-42f5-88b1-ff5cc24444d6" />
Figure 3. The public hostname displays Apache's default page over HTTP before certificate installation.
The browser displayed Not secure because this connection used HTTP. Reaching the page confirmed that name resolution and the HTTP service worked together from that browser. It did not yet establish an encrypted connection. I kept this screenshot as the starting point before adding HTTPS.



Installing the certificate
I used Certbot's Apache integration to request and install the certificate. The redirect option requested that HTTP visitors be sent to HTTPS.
sudo certbot --apache \
  -d jay-isea-lab2026.duckdns.org --redirect

<img width="636" height="231" alt="image" src="https://github.com/user-attachments/assets/bd2ca178-6976-4dc7-a075-caa1bf16edf2" />
Figure 4. Certbot reports successful certificate issuance, Apache deployment and scheduled renewal.
Certbot reported an expiry of 28 February 2027 for the certificate issued during this lab. It saved the public certificate chain as fullchain.pem and deployed the Apache SSL configuration. It also reported that a background renewal task had been set up.
I learned that certificate installation depends on the domain and network configuration being correct first. HTTP-01 validation uses port 80 to check control of the domain endpoint, while HTTPS traffic uses port 443. The private key must remain protected and must not be uploaded to GitHub.
The command requested redirection, but these screenshots do not include a separate HTTP redirect response. I would verify the redirect status and Location header in a follow-up check instead of assuming that the option alone proves the result.

Verification and reflection
curl -I --max-time 15 https://jay-isea-lab2026.duckdns.org
sudo certbot renew --dry-run
<img width="636" height="281" alt="image" src="https://github.com/user-attachments/assets/88417881-f85e-4f1b-b87f-ba11f572b73d" />
Figure 5. HTTPS returns HTTP/1.1 200 OK and Certbot reports that all simulated renewals succeeded.
The HTTPS request succeeded without disabling certificate verification. The renewal dry run also passed. This checked the renewal process without replacing the production certificate; it does not guarantee that future renewals will succeed if the domain or server settings change.
This lab taught me to test each layer separately: the service, DNS, public HTTP access and HTTPS. That makes troubleshooting more focused because a working service does not automatically mean the public hostname is reachable. It also showed why maintenance matters after the initial setup: certificates expire, addresses can change and scheduled jobs can fail.
For a real deployment, I would monitor certificate expiry and renewal failures, check DNS again after any IP change, and capture the HTTPS page with its full address bar as browser evidence. I would also test redirection explicitly. HTTPS protects data in transit, but it does not replace patching, access control or checks on the application itself.
