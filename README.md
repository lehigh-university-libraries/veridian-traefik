# Veridian bot protection with traefik + captcha-protect + cloudflare turnstile

In August 2026 Lehigh University Libraries' self-hosted Veridian instance was being overwhelmed by bot web traffic.

To keep the service stable, we removed the default apache config and instead have web traffic served via [traefik](https://github.com/traefik/traefik) with the [captcha-protect](https://github.com/libops/captcha-protect) plugin enabled. Apache is still used to serve CGI-BIN, but moved to `127.0.0.1:8080` and traefik proxies to that port.

This was the first service where we installed traefik outside of docker. In our case, it was on a Debian Trixie VM hosted on-prem. This general pattern could potentially be used for other non-docker services.

HTTPS requests are rate limited per client IP before CAPTCHA protection: 20 requests per second on average, with a burst capacity of 200. This also applies to clients that have passed CAPTCHA and routes or clients exempt from CAPTCHA. Excess requests receive HTTP 429. Traefik uses the connecting client's IP because it receives public traffic directly.

## Clone this repo

Some config files might be easier to just copy into place from this repo. So check out this repo

```
cd ~/
git clone https://github.com/lehigh-university-libraries/veridian-traefik
```

## Install traefik on the VM

Put the traefik confs in place and edit the hostnames in `/etc/traefik/dynamic/*.yml` to match your hostnames

```
sudo cp ~/veridian-traefik/etc/traefik /etc/traefik
```

Create an unprivileged user to run traefik as

```
sudo useradd \
  --system \
  --home /var/lib/traefik \
  --shell /usr/sbin/nologin \
  traefik
sudo mkdir -p /var/lib/traefik /var/log/traefik
sudo chown -R traefik:traefik /var/lib/traefik /var/log/traefik
sudo chown -R root:traefik /etc/traefik
sudo chmod 750 /etc/traefik
sudo chmod 640 /etc/traefik/traefik.yml
sudo chmod 640 /etc/traefik/traefik.env
```

Put the binary and systemd unit in place (may need to change the arch from linux / amd64 depending on your CPU)
```
curl -sL \
   https://github.com/traefik/traefik/releases/download/v3.7.12/traefik_v3.7.12_linux_amd64.tar.gz \
    -o traefik_v3.7.12_linux_amd64.tar.gz
echo 'c3b2634fc5421626641e2f4256108c08078a9b2662f649d770af78e5e5d729a2  traefik_v3.7.12_linux_amd64.tar.gz' \
  | sha256sum -c -
tar -zxvf traefik_v3.7.12_linux_amd64.tar.gz
sudo mv traefik /usr/local/bin/
sudo chown root:traefik /usr/local/bin/traefik
rm traefik_v3.7.12_linux_amd64.tar.gz
sudo cp ~/veridian-traefik/etc/systemd/system/traefik.service /etc/systemd/system/traefik.service
```

## Install captcha-protect traefik plugin

Instead of using traefik's plugin downloader, just clone [the captcha-protect repo](https://github.com/libops/captcha-protect) on disk and reference it in the traefik config. This avoids needing to download the plugin every time traefik service starts.

```
sudo mkdir -p /var/lib/traefik/plugins-local/src/github.com/libops
sudo git clone https://github.com/libops/captcha-protect.git /var/lib/traefik/plugins-local/src/github.com/libops/captcha-protect
sudo git -C /var/lib/traefik/plugins-local/src/github.com/libops/captcha-protect checkout 2c1b95bf1adca1cace71d9ce079c11936e26b86d
```

## Create a Cloudflare Turnstile widget

Go to https://dash.cloudflare.com, sign up or login, and create a turnstile widget for your Veridian site. Populate the site/secret keys in [/etc/traefik/traefik.env](./etc/traefik/traefik.env).

## Configure TLS

Traefik uses SET's host-delivered certificate and key directly:

- `/etc/ssl/certs/le/lib.lehigh.edu.pem` (full chain)
- `/etc/ssl/private/le/lib.lehigh.edu.key`

Ensure the `traefik` user can read both files, including after SET replaces them:

```
sudo -u traefik test -r /etc/ssl/certs/le/lib.lehigh.edu.pem
sudo -u traefik test -r /etc/ssl/private/le/lib.lehigh.edu.key
```

SET's wildcard certificate updater invokes `/usr/local/sbin/local-cert-hook`
after delivering the certificate pair. The supplied [hook](./usr/local/sbin/local-cert-hook)
touches `/etc/traefik/dynamic/veridian.yml`, which Traefik watches with
`providers.file.watch: true`. This reloads the certificate without restarting
Traefik. Updating the PEM or key alone does not trigger a reload.

Inspect any existing host hook first. If one exists, preserve its actions and
add the supplied hook's `test` and `touch` commands using
`sudo vim.tiny /usr/local/sbin/local-cert-hook`. If none exists, install it:

```
sudo install -o root -g root -m 0750 \
  ~/veridian-traefik/usr/local/sbin/local-cert-hook \
  /usr/local/sbin/local-cert-hook
```

After confirming SET invokes the hook only after both files are ready, test it:

```
sudo /usr/local/sbin/local-cert-hook
sudo journalctl -u traefik --since '2 minutes ago'
```

## Configure apache

Turn off the TLS conf for veridian.

```
sudo a2dissite veridian-ssl.conf
```

Put the apache conf in place (being sure to update `ServerName` and you have veridian site enabled in apache)
```
sudo cp /etc/apache2/sites-enabled/veridian.conf /etc/apache2/sites-enabled/veridian.bak
sudo cp ~/veridian-traefik/etc/apache2/sites-enabled/veridian.conf /etc/apache2/sites-enabled/veridian.conf
```

Ensure `/etc/apache/ports.conf` only listens on `127.0.0.1:8080`

```
sudo cp /etc/apache2/ports.conf /etc/apache2/ports.bak
sudo cp ~/veridian-traefik/etc/apache2/ports.conf /etc/apache2/ports.conf
```

## Style challenge page

When human visitors first visit your site, they will be challenged with a Cloudflare Turnstile widget. You may want to style the webpage that presents this challenge. To do so, you can edit the challenge go template HTML file. We created ours by copying the HTML from our Veridian site homepage and add the two HTML sections in [this repo's challenge.tmpl.html](./etc/traefik/challenge.tmpl.html)

```
    <!-- Start captcha-protect-->
    ...
    <!-- End captcha-protect-->
```

```
sudo vim.tiny /etc/traefik/challenge.tmpl.html
```

## Go live

Once you have everything configured, restart apache to have it stop binding port 80/443 and start traefik.

```
sudo systemctl restart apache2
sudo systemctl start traefik
sudo systemctl enable traefik
```

## Configuration checks

GitHub Actions runs on pull requests and pushes. It starts Traefik with the real CAPTCHA plugin, temporary TLS certificates, test Turnstile keys, and a dummy backend. It checks startup, HTTPS routing, both hostname redirects, CAPTCHA rendering, exempt routes, and per-IP rate limiting, including spoofed forwarded headers. A separate Debian Trixie job checks Apache configuration syntax with the required modules enabled. No production secrets or server access are needed.

Run the proxy check locally on Linux amd64 with Python 3, Git, OpenSSL, internet access, IPv6 loopback, and ports 8080, 18080, and 18443 available:

```
python3 ci/smoke.py
```

Keep the Traefik version/checksum and CAPTCHA plugin commit in `ci/smoke.py` aligned with the installation instructions above and the deployed versions. Configure branch protection to require the `smoke` and `apache` checks before merging; the workflow does not deploy changes.

These checks do not exercise Veridian CGI, a completed browser CAPTCHA, production certificate validity/permissions, systemd restrictions, or real traffic capacity. Before deploying, retain the previous configuration for rollback and check the public site and Traefik logs immediately after copying the new files.
