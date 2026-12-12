---
title: The Server, SSH and the Firewall
---

# The Server, SSH and the Firewall

A **VPS** (virtual private server) is a Linux machine you rent, with a public IP address. Anyone on the internet can find it within minutes of it appearing, and automated scanners will start trying passwords on it almost immediately. This lesson gets you a server that is set up properly and locked down **before** your application goes on it.

Your provider is your choice (see decision record #2). Control panels differ and change, so this lesson describes what to do and why, and you find the matching buttons in your provider's documentation.

## 1. Create the server

Settings to choose:

| Setting | Choose | Why |
|---|---|---|
| **Operating system** | Ubuntu LTS (the latest long-term-support release) | Well supported, and what most tutorials assume |
| **Size** | At least 2 GB of memory | Your memory budget from lesson 1 |
| **Region** | Close to your users | Lower latency |
| **Authentication** | **SSH key**, not a password | See section 2 |
| **Static (reserved) IP** | Yes | Without it, the IP can change on a restart and your domain would point at nothing |

Write down the IP address. Most providers charge a small amount for a static IP that is **not attached** to a server, so remove it if you delete the server.

## 2. SSH keys

SSH is how you control the server. A **key pair** replaces the password: a *private key* that stays on your laptop and never leaves it, and a *public key* that you give to the server. The server can verify you hold the private key without it ever being sent.

Create a key on your laptop (if you don't have one for this):

```bash
ssh-keygen -t ed25519 -C "myproject-server"
# Accept the default location, and set a passphrase.
```

This makes `~/.ssh/id_ed25519` (**private, never share it**) and `~/.ssh/id_ed25519.pub` (public). Paste the **public** key into your provider's "SSH keys" setting when creating the server.

Make connecting easy with a shortcut:

```
# ~/.ssh/config
Host myproject
    HostName <YOUR_SERVER_IP>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

```bash
ssh myproject
```

Some providers' default user is `ubuntu`, others `root`, so check your provider's page. If the private key is rejected with a "permissions are too open" error, run `chmod 600 ~/.ssh/id_ed25519` (on Windows, the key file must only be readable by you).

> **Back up your private key somewhere safe.** If you lose it and have no other way in, you're locked out of the server and have to rebuild it.

## 3. Basic setup

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone UTC          # servers should keep UTC
sudo apt install -y git curl ufw unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades    # answer Yes: installs security updates automatically
```

### Add swap

Small servers run out of memory under spikes, and Linux kills a process when that happens, often your database. Swap is disk used as emergency memory. It is slow, but it turns a crash into a slowdown:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h                                    # the Swap line should show 2.0Gi
```

Swap is a safety net and not a substitute for enough memory. If `docker stats` shows you using swap regularly, you need a bigger server.

## 4. A deploy user, and locking down SSH

Don't run everything as the default or root account. Create a dedicated user for deployment:

```bash
sudo adduser deploy                        # set a password you'll use only for sudo
sudo usermod -aG sudo deploy
sudo mkdir -p /home/deploy/.ssh
sudo cp ~/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh && sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

**Open a second terminal and test it before going any further:**

```bash
ssh deploy@<YOUR_SERVER_IP>
sudo whoami                                # should print: root
```

Only when that works, disable password logins and root login. Bots try common passwords against every server on the internet, and keys make them useless.

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf <<'EOF'
PasswordAuthentication no
PermitRootLogin no
EOF
sudo sshd -t                               # checks the config. No output means it is valid
sudo systemctl reload ssh
sudo sshd -T | grep -E "passwordauthentication|permitrootlogin"
# expect: passwordauthentication no  and  permitrootlogin no
```

Two things go wrong here:

- **The file name matters.** SSH uses the **first** value it finds, and it reads the files in that folder in alphabetical order. Cloud images often ship a file such as `50-cloud-init.conf` that **enables** password login. Naming yours `00-...` makes yours win. That's why you check with `sshd -T` instead of assuming.
- **Keep your current session open** while you test the new rules from a second terminal. If the config is wrong and you close the only session, you're locked out.

From now on, connect as `deploy`. Update your `~/.ssh/config` (`User deploy`).

## 5. The firewalls

There are **two** firewalls, and a port must be open in **both** to be reachable:

```
   Internet
      │
      ▼
┌──────────────────────────────┐
│ 1. Provider's firewall       │   In your provider's control panel. Runs BEFORE
│    (cloud / network firewall)│   traffic reaches your server
└──────────────────────────────┘
      │
      ▼
┌──────────────────────────────┐
│ 2. ufw, on the server itself │
└──────────────────────────────┘
      │
      ▼
   Your containers
```

**Layer 1.** In your provider's panel, allow inbound **22** (SSH), **80** (HTTP) and **443** (HTTPS), and nothing else. Some providers call this "firewall", "security group" or "networking". Where possible, restrict port 22 to your own IP address.

**Layer 2.** Configure `ufw` on the server:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

> **Allow `OpenSSH` *before* `ufw enable`.** If you enable the firewall without it, you lock yourself out of a machine you can only reach over SSH. (Most providers have a browser-based console as a way back in.)

### The Docker and ufw trap

Learn this before you start any containers.

**Docker bypasses ufw.** When Compose publishes a port (`ports: "5432:5432"`), Docker adds its own network rules, and they run *before* ufw's rules. So a database port published on a server "protected" by ufw can still be open to the whole internet. Scanners find exposed databases within minutes, and there are documented cases of unprotected databases being held to ransom the same day they went online.

Your defences, in order:

1. **Don't publish the port at all.** Containers on the same Compose network reach each other by service name. Your `db` and `redis` have no `ports:` in production. This is the real defence.
2. **Bind to loopback** when you must publish: `127.0.0.1:5432:5432`. Only the server itself can connect, and you reach it from your laptop with an SSH tunnel.
3. **Keep the provider's firewall (layer 1) closed.** It sits upstream of Docker's rules, so it still protects you. It's the safety net, not the plan.

**Prove it after your first deploy, from your laptop, not the server:**

```bash
nc -zv <YOUR_SERVER_IP> 5432      # expect: refused or timed out
nc -zv <YOUR_SERVER_IP> 6379      # expect: refused or timed out
nc -zv <YOUR_SERVER_IP> 8000      # expect: refused or timed out
nc -zv <YOUR_SERVER_IP> 443       # expect: succeeded
```

(On Windows, use `Test-NetConnection <IP> -Port 5432` in PowerShell.) Only 22, 80 and 443 should answer. The milestone rubric checks exactly this.

## 6. Install Docker

Use Docker's official repository (check [docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/) if a step has changed):

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Let the `deploy` user run Docker without `sudo`:

```bash
sudo usermod -aG docker deploy
# Log out and back in for it to take effect, then:
docker run --rm hello-world
docker compose version
```

> **Being in the `docker` group is the same as being root** on that machine, because anyone who can start containers can mount the whole file system. That's acceptable for one trusted deploy user. It's why you protect that user's SSH key carefully, and why the CI pipeline's key in week 3 gets scoped tightly.

## 7. Get your code onto the server

Your repository is probably private, so the server needs permission to read it. Create a **deploy key**, a key pair used only by this server, with **read-only** access to this one repository:

```bash
# on the server, as deploy
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -C "myproject-server" -N ""
cat ~/.ssh/github_deploy.pub
```

In GitHub, open your repository, then **Settings, Deploy keys, Add deploy key**. Paste the public key and leave **Allow write access unchecked**.

```
# ~/.ssh/config on the server
Host github.com
    IdentityFile ~/.ssh/github_deploy
    IdentitiesOnly yes
```

```bash
git clone git@github.com:<you>/<repo>.git app
cd app
```

A deploy key can only read that one repository, so if the server is compromised, the attacker doesn't get your whole GitHub account. That's the reason to prefer it over copying your own credentials onto the server.

**Never commit `.env`. Create it directly on the server** (lesson 6), and restrict it: `chmod 600 .env`.

## 8. Optional hardening

- **fail2ban** bans IPs that repeatedly fail to log in: `sudo apt install -y fail2ban`. Useful, though with password login disabled it mostly cuts log noise.
- **A snapshot** of the finished server (from your provider's panel) is a cheap way back if you break something later. Take one now, and note the cost, since snapshots are often billed.
- **Monitoring** comes in week 3.

## Checkpoint

You can do all of these before moving on:

- [ ] `ssh myproject` logs you in as `deploy` using your key
- [ ] `sudo sshd -T` shows `passwordauthentication no` and `permitrootlogin no`
- [ ] A static IP is attached, and written down
- [ ] The provider's firewall allows only 22, 80, 443. `ufw status` shows the same
- [ ] `free -h` shows swap, and security updates are automatic
- [ ] `docker run --rm hello-world` works as `deploy`, without `sudo`
- [ ] The repository clones onto the server with a read-only deploy key
- [ ] You can explain, in one sentence, why publishing a database port is dangerous even with ufw on

## Gotchas

| Symptom | Likely cause |
|---|---|
| `Permission denied (publickey)` | Wrong user, wrong key, or the public key isn't in `authorized_keys` for that user |
| Locked out after enabling ufw | `OpenSSH` wasn't allowed first. Use your provider's browser console to fix it |
| Password login still works | A cloud-init file overrides yours. Name yours `00-...` and check with `sshd -T` |
| Site unreachable though ufw allows 443 | The provider's firewall (layer 1) doesn't. Both must allow it |
| `docker: permission denied` | You haven't logged out and in since adding `deploy` to the `docker` group |
| Server freezes or processes die at random | Out of memory. Check `free -h` and `docker stats`, add swap or upgrade |
| IP address changed after a restart | No static IP attached |

## Apply to your project

- [ ] Server created to the spec in your decision record #2
- [ ] Locked down as in the checkpoint above, with your SSH private key backed up safely
- [ ] A read-only deploy key set up, and the repository cloned
- [ ] Docker working for `deploy`
- [ ] Note any real cost you've incurred (server, static IP, snapshot) and add it to your decision record

## Key Takeaways

- **Keys, not passwords.** Turn off password and root login, and verify with `sshd -T`.
- **Test from a second terminal** before closing your only session.
- **Two firewalls, and a port must be open in both.**
- **Docker bypasses ufw.** The real defence is not publishing database ports, and you prove it from outside.
- **Use a deploy user and a read-only deploy key.** Limit what a compromise can reach.
- **Swap and automatic security updates** are cheap insurance on a small server.

Next, you'll point a domain at the server, set up NGINX and HTTPS, and put your project live.
