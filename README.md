# Paperless-ngx: search your bills, letters and receipts on your own server

These are the files and commands from my Paperless-ngx video, in the same order and with the same step numbers. I install Paperless with Docker, put it behind HTTPS, let it sort new papers and collect bills from email, and get an email before my insurance renews. Then I back everything up and restore it on a second machine.

▶️ Video: https://youtu.be/4nZM5oCfD34

I ran it in my lab in December 2026 with these versions:

| Software | Version |
|---|---|
| Ubuntu | 26.04.1 LTS |
| Docker | 29.10.2, with Docker Compose 5.8.1 |
| Paperless-ngx | 3.6.3 |
| PostgreSQL | 18.7 |
| Valkey | 9.2.2 |
| Nginx Proxy Manager | 2.17.1 |
| Ollama (optional part) | 0.40.25 |

A few parts come from the official documentation or an earlier video and not from this lab. Those say so where they start.

## Contents

- [What you need](#what-you-need)
- [The files](#the-files)
- [Step 1: Get the files](#step-1-get-the-files)
- [Step 2: Set your passwords](#step-2-set-your-passwords)
- [Step 3: Start it](#step-3-start-it)
- [Step 4: Add HTTPS](#step-4-add-https)
- [Step 5: Put your papers in](#step-5-put-your-papers-in)
- [Step 6: Let it sort them](#step-6-let-it-sort-them)
- [Step 7: Collect bills from email](#step-7-collect-bills-from-email)
- [Step 8: Get a reminder](#step-8-get-a-reminder)
- [Step 9: Add a second person](#step-9-add-a-second-person)
- [Optional: local AI](#optional-local-ai)
- [Step 10: Back it up, and test the backup](#step-10-back-it-up-and-test-the-backup)
- [Step 11: Run the backup every night](#step-11-run-the-backup-every-night)
- [Update Paperless](#update-paperless)
- [If something goes wrong](#if-something-goes-wrong)
- [What this doesn't cover](#what-this-doesnt-cover)

## What you need

You need a computer that stays on, with Linux and Docker on it. The commands here are from Ubuntu. For the restore in step 10 you need a second one.

My server was a virtual machine with 2 cores of an Intel Core i9-14900K and 4 GB of memory. With Paperless running and nothing to do, about half of the memory was still available. I haven't measured it on a mini PC or a Raspberry Pi, and a slower processor needs longer to read a scan.

Put in your own values wherever you see these:

| On this page | What it is |
|---|---|
| `your-user` | your Linux username on the server |
| `your-server-ip` | the IP address of the server Paperless runs on |
| `your-newserver-ip` | the IP address of the second machine, called `newserver` in the video |
| `paperless.yourname.duckdns.org` | the web address of your Paperless |

Give both machines a fixed IP address, or reserve one for them in your router.

If your processor is very old, check it first. Paperless 3 needs a processor feature called SSE4.2:

```bash
grep -o -m1 sse4_2 /proc/cpuinfo
```

If it prints `sse4_2`, you're fine. If it prints nothing on an Intel or AMD processor, Paperless 3 won't run on it.

### Docker

[My Nginx Proxy Manager video](https://youtu.be/U9tIwCmWctc) installs Docker at the start. This is the command:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

## The files

| File here | Where it goes | What you change |
|---|---|---|
| [compose.yaml](compose.yaml) | `/opt/stacks/paperless/compose.yaml` | nothing |
| [docker-compose.env](docker-compose.env) | `/opt/stacks/paperless/docker-compose.env` | the secret key, the date order, and later the web address and the email lines |
| [.env](.env) | `/opt/stacks/paperless/.env` | the database password |
| [npm.compose.yaml](npm.compose.yaml) | `/opt/stacks/npm/compose.yaml`, only if you don't have a proxy yet | nothing |
| [smb-scans.conf](smb-scans.conf) | at the end of `/etc/samba/smb.conf` | the username |
| [ollama.compose.yaml](ollama.compose.yaml) | `/opt/stacks/ollama/compose.yaml`, only for the AI part | the IP address |
| [crontab.txt](crontab.txt) | at the end of `crontab -e` | nothing |

If your papers put the day first, delete the line `PAPERLESS_DATE_ORDER=MDY` from my ready `docker-compose.env`, because it's already switched on there.

## Step 1: Get the files

If the machine doesn't have Docker yet, install it first with the command under [Docker](#docker).

Sign in to your server from your own computer:

```bash
ssh your-user@your-server-ip
```

The first `sudo` command asks for your Linux password. Nothing shows up while you type a password in the terminal, and that's normal.

### Run Docker without sudo

This adds your user to the `docker` group, so you don't need `sudo` for every Docker command:

```bash
sudo usermod -aG docker $USER
```

```bash
exit
```

Log in again, because the group only counts from your next login. Then check that this works:

```bash
docker ps
```

A user in the `docker` group has full control of the server, the same as with `sudo`, so only add yourself.

### The folders

```bash
sudo mkdir -p /opt/stacks/paperless
```

```bash
sudo chown $USER:$USER /opt/stacks/paperless
cd /opt/stacks/paperless
mkdir -p data media pgdata redis export consume
```

| Folder | What is in it |
|---|---|
| `media` | your papers |
| `pgdata` | the database |
| `export` | the backup |
| `consume` | the folder Paperless watches for new files |
| `data`, `redis` | files Paperless needs for itself |

Paperless expects your user number to be 1000, which it is if you're the first user on the server. `id` shows it. If you have another number, remove the `#` in front of `USERMAP_UID` and `USERMAP_GID` in `docker-compose.env` once you've downloaded it below, and put in your two numbers. That's from the official file, and I haven't tested it with another number.

### Download the three ready-made files

```bash
U=https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.3/docker/compose
curl -fsSL -o compose.yaml $U/docker-compose.postgres.yml
curl -fsSL -o docker-compose.env $U/docker-compose.env
curl -fsSL -o .env $U/.env
ls -a
```

The downloads print nothing when they work. You need `ls -a` to see `.env`, because a plain `ls` hides files that start with a dot. If you closed the window in between, go back into the folder and run the `U=` line again.

## Step 2: Set your passwords

### The secret key

This makes a long random text that protects the sign-ins:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(64))"
```

Copy the line it prints and open the first file:

```bash
nano docker-compose.env
```

Find this line, and paste your key over the words `change-me`:

```
PAPERLESS_SECRET_KEY=change-me
```

Without your own key, Paperless keeps restarting.

### The date order

If your papers print the month first, press Alt+/ to go to the end of the same file, and add this as a new line. If the day comes first, leave it out.

```
PAPERLESS_DATE_ORDER=MDY
```

With this, `03/04/2026` on a receipt is March 4. Without it, Paperless makes it April 3.

Ctrl+O and Enter saves the file, Ctrl+X closes it. In most Linux terminals you paste with Ctrl+Shift+V.

### The database password

```bash
openssl rand -hex 24
```

Copy what it prints, and open `.env`:

```bash
nano .env
```

There's one line in it already. Add the second one with your own password in place of `CHANGE_ME`:

```
COMPOSE_PROJECT_NAME=paperless
DB_PASSWORD=CHANGE_ME
```

### The compose file

```bash
nano compose.yaml
```

These are all the changes I made in the official file:

| Line | It says | Change it to |
|---|---|---|
| 32 | `- redisdata:/data` | `- ./redis:/data` |
| 37 | `- pgdata:/var/lib/postgresql` | `- ./pgdata:/var/lib/postgresql` |
| 41 | `POSTGRES_PASSWORD: paperless` | `POSTGRES_PASSWORD: ${DB_PASSWORD}` |
| 43 | `paperless-ngx:latest` | `paperless-ngx:3.6.3` |
| 51 | `- data:/usr/src/paperless/data` | `- ./data:/usr/src/paperless/data` |
| 52 | `- media:/usr/src/paperless/media` | `- ./media:/usr/src/paperless/media` |
| new, under 59 | | `PAPERLESS_DBPASS: ${DB_PASSWORD}` |
| the last five | `volumes:` and the four names under it | delete them, Ctrl+K once for each line |

The new line needs six spaces in front, so it lines up with `PAPERLESS_DBENGINE` above it. Type `${DB_PASSWORD}` exactly like that in both places. Docker fills in the real password from `.env`.

This is the finished file, without the comments at the top. It's also in [compose.yaml](compose.yaml).

```yaml
services:
  broker:
    image: docker.io/valkey/valkey:9-alpine
    restart: unless-stopped
    volumes:
      - ./redis:/data
  db:
    image: docker.io/library/postgres:18
    restart: unless-stopped
    volumes:
      - ./pgdata:/var/lib/postgresql
    environment:
      POSTGRES_DB: paperless
      POSTGRES_USER: paperless
      POSTGRES_PASSWORD: ${DB_PASSWORD}
  webserver:
    image: ghcr.io/paperless-ngx/paperless-ngx:3.6.3
    restart: unless-stopped
    depends_on:
      - db
      - broker
    ports:
      - "8000:8000"
    volumes:
      - ./data:/usr/src/paperless/data
      - ./media:/usr/src/paperless/media
      - ./export:/usr/src/paperless/export
      - ./consume:/usr/src/paperless/consume
    env_file: docker-compose.env
    environment:
      PAPERLESS_REDIS: redis://broker:6379
      PAPERLESS_DBHOST: db
      PAPERLESS_DBENGINE: postgresql
      PAPERLESS_DBPASS: ${DB_PASSWORD}
```

If you'd rather paste the whole file, delete the downloaded one with `rm compose.yaml`, open it again with `nano compose.yaml`, and paste this in.

Set the database password in both places before the first start. I changed mine later, and got `password authentication failed`.

### Check it

```bash
chmod 600 .env docker-compose.env
docker compose config -q
```

The first line keeps other users on the server away from your passwords. The second one checks `compose.yaml` and prints nothing when the file is fine.

## Step 3: Start it

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Paperless alone is about 4 GB. `docker compose ps` says `health: starting` at first, and after about half a minute it should say `healthy`. If the table is too wide for your window, this one is easier to read:

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

Open this in your browser, with your own server's IP address:

```
http://your-server-ip:8000
```

The first user you create becomes the admin, so create yours right away. The password needs at least 8 characters. My user is called `alex`.

## Step 4: Add HTTPS

Right now the page is plain HTTP, so somebody on your network could read your password and your papers. A proxy sits in front of Paperless and encrypts the connection to your browser.

[My Nginx Proxy Manager video](https://youtu.be/U9tIwCmWctc) sets one up with a free DuckDNS name, so do that first if you don't have a proxy yet. This is the file I used on this server. It's also in [npm.compose.yaml](npm.compose.yaml).

```bash
sudo mkdir -p /opt/stacks/npm
```

```bash
sudo chown $USER:$USER /opt/stacks/npm
cd /opt/stacks/npm
nano compose.yaml
```

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

```bash
docker compose up -d
```

The admin page is on port 81 of that server. Use a real email address for the admin account, because the proxy also gives it to Let's Encrypt when it asks for a certificate. `alex@example.com` was refused.

### The name

The name has to point at the proxy's local IP address. My proxy is on the same server as Paperless, so for me both have the same one.

- On [DuckDNS](https://www.duckdns.org), type that IP address in and click update ip. A name like `paperless.yourname.duckdns.org` works then.
- If you own a domain, add an A record at your DNS provider, with `paperless` as the name and that IP address. At Cloudflare, set it to DNS only.

Check it on the server. It should answer with the IP address of the proxy:

```bash
getent hosts paperless.yourname.duckdns.org
```

If the name doesn't open at home, your router may block names that lead to a local IP address. Many routers call this DNS rebind protection. Add your name as an exception there.

### The proxy host

In Nginx Proxy Manager, go to Hosts, Proxy Hosts, and click Add Proxy Host.

| Field | What goes in |
|---|---|
| Domain Names | `paperless.yourname.duckdns.org`, then press Enter so it turns into a small box |
| Scheme | `http` |
| Forward Hostname / IP | `your-server-ip`, the IP address of your Paperless server |
| Forward Port | `8000` |
| Block Common Exploits | on |
| Websockets Support | on |

The scheme stays on `http`, because the proxy talks plain HTTP to Paperless on port 8000. HTTPS is between your browser and the proxy. With both on the same server, as here, that plain part doesn't go over your network.

### The certificate

On the SSL tab, pick the certificate from my proxy video if you made one. If you didn't:

| Field | What goes in |
|---|---|
| SSL Certificate | Request a new Certificate |
| Use DNS Challenge | on |
| DNS Provider | yours, Cloudflare for me |
| Credentials File Content | replace only the part after the equals sign with your own token |
| Propagation Seconds | empty for Cloudflare, `120` for DuckDNS |
| Force SSL | on |
| HTTP/2 Support | on |

With the DNS challenge, your server doesn't have to be open to the internet. The line in the credentials box looks like this for Cloudflare:

```
dns_cloudflare_api_token=YOUR-TOKEN
```

And like this for DuckDNS, where the token is at the top of their page:

```
dns_duckdns_token=YOUR-TOKEN
```

With your own domain, make a token at your DNS provider that can only edit the DNS of that one domain. At Cloudflare that's the template Edit zone DNS, with your domain selected. The token is saved as plain text, so never open the proxy's admin page on port 81 to the internet.

Click Save and wait. With Cloudflare it took about 26 seconds. The DuckDNS lines are from my Nginx Proxy Manager video, where it took about two minutes.

### Tell Paperless its new address

```bash
cd /opt/stacks/paperless
nano docker-compose.env
```

Find this line. Ctrl+W searches for `PAPERLESS_URL`:

```
#PAPERLESS_URL=https://paperless.example.com
```

The `#` in front switches the line off. Delete the `#`, and put in your own name with `https://` in front and no slash at the end:

```
PAPERLESS_URL=https://paperless.yourname.duckdns.org
```

```bash
docker compose up -d
```

Give it half a minute, open the new address and sign in. Click the icon next to the address, and you should see Connection is secure.

Port 8000 is still open without encryption, but under the IP address it only says `Bad Request (400)` now. Use the new name from here on.

## Step 5: Put your papers in

Click Upload at the top and pick a file. When the small box at the bottom right says Added, your paper is in. A bill that already had text in the file took about a second. One scanned page took about 5 seconds on my two fast desktop cores.

Click Open document in the green box, or click the paper in the list, and then click Content. This is the text Paperless read, and it's what the search looks through. Check the date too, which is Date created under Details, and fix a wrong one.

### A shared folder for Windows

Samba shares a folder with Windows. Install it and set a password for the share. It has to be the user who owns the Paperless folder:

```bash
sudo apt install -y samba
```

```bash
sudo smbpasswd -a your-user
```

```bash
sudo nano /etc/samba/smb.conf
```

Press Alt+/ to go to the end, press Enter for a new line, and add these four. They're also in [smb-scans.conf](smb-scans.conf). Your username goes into the third line.

```
[scans]
   path = /opt/stacks/paperless/consume
   valid users = your-user
   read only = no
```

`scans` is the name you'll see in Windows, `path` is the consume folder, `valid users` is you, and the last line lets you add files.

```bash
testparm -s
sudo systemctl restart smbd
```

`testparm -s` shows the `[scans]` part again when the file is fine.

On your PC, open File Explorer and type this in the address bar:

```
\\your-server-ip\scans
```

Windows asks for your username on the server and the Samba password.

Copy a PDF into the folder. Copy it and don't cut it, so your own file stays on your PC. After a few seconds the PDF is gone, because Paperless took it, and you see it in the Paperless list.

### If your file stays in the folder

- Look at the file type. Word files are refused in this setup, so save them as PDF first.
- Look where the file is. Paperless ignores files in a folder inside the scans folder.
- If the consume folder itself is on another machine, such as a NAS, Paperless doesn't notice new files there. Add this line at the end of `docker-compose.env`, and Paperless looks into the folder every ten seconds:

```
PAPERLESS_CONSUMER_POLLING_INTERVAL=10
```

```bash
docker compose up -d
```

You don't need that line when the folder is on the Paperless server and you open it from Windows as above.

## Step 6: Let it sort them

Paperless calls the company on a paper the correspondent. Each of these has its own page in the menu on the left. Open the page, click Create, fill it in and click Save:

| Page | Name | Matching algorithm | Matching pattern |
|---|---|---|---|
| Tags | `Inbox`, and tick Inbox tag | None | |
| Correspondents | `Brightmoor Electric` | Exact | `Brightmoor Electric` |
| Document types | `Bill` | Any | `bill` |

Brightmoor Electric is a made-up company from my example bills. Type your own company the way it's printed on the bill. The Inbox tag goes on every new paper, so you can see what you haven't checked yet.

Matching looks at new papers, so the ones you already have stay as they are.

## Step 7: Collect bills from email

I used Gmail with a spare account. Your normal Google password won't work here. You need an app password, which is a separate password for one program. Google doesn't recommend them, so I wouldn't use your main account.

1. In the spare account, open Security & sign-in and turn on 2-Step Verification.
2. Go to `https://myaccount.google.com/apppasswords`, type a name, click Create and copy the password. You need it again in step 8.

### The account

In Paperless, click Mail in the menu on the left, then Add Account:

| Field | What goes in |
|---|---|
| Name | `Gmail` |
| IMAP Server | `imap.gmail.com` |
| IMAP Port | `993` |
| IMAP Security | SSL |
| Username | your full email address |
| Password | the app password |

Click Test. When it says `Successfully connected to the mail server`, save the account.

### The rule

Click Add Rule:

| Field | What goes in |
|---|---|
| Name | `Electricity bills` |
| Account | Gmail |
| Order | `1` |
| Maximum age (days) | `30`, so it looks at the last 30 days |
| Filter subject | words from the subject of your bills, for me `Your electricity bill` |
| Assign correspondent from | leave it on Do not assign a correspondent |

Order and Maximum age can't be empty. The rule takes every unread email with those words in the subject. If you fill in more than one filter, an email has to match all of them, so make a second rule for a company that writes something else.

Leave Assign correspondent from alone, because the matching from step 6 already finds the company if its name is printed on the bill. When I set it to use the sender's name, I got a second company called Brightmoor Billing. For other companies, make the correspondent first, with its own matching.

Save the rule and click Process Mail next to the account. Click it once and wait, because one paper came in twice when I clicked it right before the automatic check.

- The emails stay in Gmail, marked as read.
- Paperless looks every ten minutes, and skips emails you've already opened.

I'd also fill in Filter from, with the address your bills come from. Paperless then only takes emails from that address, and not every email that happens to have the same subject. A sender can be forged, so this doesn't make the mailbox safe, and you should still check what comes in.

### Papers from your phone

You can send papers from your phone the same way. Go back to Mail, click Add Rule again, and make a second one:

| Field | What goes in |
|---|---|
| Name | `Phone scans` |
| Account | Gmail |
| Order | `2` |
| Maximum age (days) | `30` |
| Filter from | your own email address, the one you send from on your phone |
| Filter subject | `scan` |

The rest stays the same as in the bills rule. With your address in Filter from, Paperless only takes mails from your address. Save the rule.

Then scan the paper with the Google Drive app. I did this on an Android phone:

1. Open Google Drive, tap the plus, and tap Scan.
2. Point the camera at the paper and tap Next.
3. Save the scan to Drive. In the app that button is called Upload.
4. On the new file, tap the three dots, then Send a copy, and pick Gmail.
5. Send it to the mailbox Paperless checks, and start the subject with the word `scan`. Mine was `Scan plumber invoice`.

At the next mail check, the paper is in Paperless, and the subject of the email is its title. Open Content to see what Paperless read. On my invoice it had the company, Pipwarren Plumbing, and the total of $184.50.

## Step 8: Get a reminder

My example is a letter from the home insurance. The policy renews by itself on January 20, 2027, and I want an email 30 days before. Upload your own letter first.

### The date

In the menu on the left, click Custom fields, then Add Field:

| Field | What goes in |
|---|---|
| Name | `Renewal date` |
| Data type | Date |

Click Save.

Open the letter, click Custom Fields and pick Renewal date. Type the date in numbers, `01/20/2027` for me, and save. If the small menu stays open over the new field, Esc closes it.

### The tag

In the menu on the left, click Tags, then Create. The name is `Renewal coming up`, with the matching on None. Click Save. The tag has to exist before you make the workflow.

### The email account Paperless sends from

I'm using Gmail here too. At home I use my own mail server, and [my home mail server video](https://youtu.be/AH_m8QoVKyI) shows how I set it up.

```bash
cd /opt/stacks/paperless
nano docker-compose.env
```

Press Alt+/ to go to the end, press Enter for a new line, and add these five lines:

```
PAPERLESS_EMAIL_HOST=smtp.gmail.com
PAPERLESS_EMAIL_PORT=587
PAPERLESS_EMAIL_USE_TLS=true
PAPERLESS_EMAIL_HOST_USER=your-full-email-address
PAPERLESS_EMAIL_HOST_PASSWORD=your-app-password
```

The last two are the full address of your spare account and the app password from step 7, without the spaces Google shows in it. If you use my [docker-compose.env](docker-compose.env), the five lines are at the bottom already, and you delete the `#` in front of each one.

```bash
docker compose up -d
```

Wait until `docker compose ps` says `healthy` before you go on.

### The workflow

In the menu on the left, click Workflows, then Add Workflow:

| Field | What goes in |
|---|---|
| Name | `Renewal reminder` |
| Sort order | `1`, or it won't save |

Open Triggers, click Add Trigger, and click the new row:

| Field | What goes in |
|---|---|
| Trigger type | Scheduled |
| Offset days | `-30`, which means 30 days before |
| Relative to | Custom Field |
| Custom field | Renewal date |

Open Actions, click Add Action, and click that row:

| Field | What goes in |
|---|---|
| Action type | Assignment, which it already is |
| Assign tags | Renewal coming up |

Click Add Action again, and open the second row:

| Field | What goes in |
|---|---|
| Action type | Email |
| Email subject | `Renewal coming up: {{ doc_title }}` |
| Email body | `Renews in 30 days or less: {{ doc_url }}` |
| Email recipients | your own email address |

`{{ doc_title }}` puts the name of the paper in the email, and `{{ doc_url }}` adds a link to the paper. To paste them:

```
Renewal coming up: {{ doc_title }}
```

```
Renews in 30 days or less: {{ doc_url }}
```

Save the workflow. Paperless checks once an hour, at five minutes past. When the date is 30 days away or less, the letter gets its tag and the email arrives at the next check. Paperless sends that email only once for each paper.

If the tag is there but no email came, check the five lines. In the source code of 3.6.3, a failed email is only written to the log, and Paperless doesn't try again for that paper. I read that in the code and didn't run it.

## Step 9: Add a second person

In the menu on the left, click Users & Groups, then Add User, and type a username and a password. I called this one `sam`. The Admin switch is already on, so turn it off. Leave Superuser off.

Next to the switches is a table of permissions, and every box is empty. Tick these:

| Row | Add | Change | View | What it's for |
|---|---|---|---|---|
| Document | yes | yes | yes | upload papers, correct them and see them |
| UISettings | | | yes | without it, Sam only gets `Error loading settings` |
| Tag | yes | | yes | the box for tags |
| Correspondent | yes | | yes | the box for the company |
| DocumentType | yes | | yes | the box for the type |

Then click Save.

Sam doesn't see the papers from alex. To share one, alex opens it, goes to Permissions, picks sam under View in the Users box, and saves. Sam can read it then, but can't change it.

Alex is the admin and sees everything, so Sam's papers are only private from other normal users. The Paperless docs suggest a normal account for everyday use.

Papers from the shared folder have no owner, so every user who can view papers can open them.

## Optional: local AI

This part is for people with a high-end PC and a graphics card, because AI is heavy on resources. If you don't have that kind of PC, go on to [step 10](#step-10-back-it-up-and-test-the-backup). Everything else works without AI.

Paperless has had AI built in since version 3, and it's off by default. It can suggest a title, a company and tags, and answer questions. A program called Ollama does the work. I put it on `newserver`, with 8 cores of the same i9-14900K, 12 GB of memory and no graphics card.

### Ollama

That machine needs Docker without `sudo` too, as in [What you need](#docker) and [step 1](#run-docker-without-sudo). On `newserver`:

```bash
sudo mkdir -p /opt/stacks/ollama
```

```bash
sudo chown $USER:$USER /opt/stacks/ollama
cd /opt/stacks/ollama
nano compose.yaml
```

Paste this in. It's also in [ollama.compose.yaml](ollama.compose.yaml). Change the IP in front of port 11434 to your machine's.

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    restart: unless-stopped
    ports:
      - "your-newserver-ip:11434:11434"
    volumes:
      - ./models:/root/.ollama
```

This file only uses the processor. If you have an NVIDIA card in a Windows PC, go to [Use a graphics card](#use-a-graphics-card) instead.

Ollama doesn't ask for a password, so keep that port inside your home network and don't open it on your router.

```bash
docker compose up -d
docker compose exec ollama ollama pull qwen2.5:3b
```

The Ollama image takes up almost 9 GB, and the model is about 2 GB more.

### Connect Paperless to it

In Paperless on the first server, click Configuration in the menu on the left, then AI Settings:

| Field | What goes in |
|---|---|
| AI Enabled | on |
| LLM Backend | `ollama` |
| LLM Model | `qwen2.5:3b` |
| LLM Endpoint | `http://your-newserver-ip:11434` |
| LLM Embedding Backend | `huggingface` |

Leave the rest as it is and click Save.

The last one is for the chat, which needs an index to find the right papers. It runs inside Paperless, and downloads a small model the first time, 88 MB for me. Then make the index, on the first server:

```bash
cd /opt/stacks/paperless
docker compose exec webserver document_llmindex rebuild
```

### The suggestions

Open a bill and click Suggest. The first time took about 22 seconds. Don't click on a suggestion before you check it.

I tried ten papers with `qwen2.5:3b`, without and with a graphics card:

| | 8 cores, no graphics card | RTX 4070 Ti, 12 GB |
|---|---|---|
| Each new paper | 11 to 19 seconds | about 1 second |
| First company suggested was right | 7 of 10 | 7 of 10 |

In this test, the card only saved time. I didn't test the suggestions with a bigger model on the card.

### The chat

The chat is at the top right. I asked when the washing machine warranty ends, and it said January 18, 2027, which is right. Below the answer are the papers it was given to read, so open the right one and check. It missed one of my eight questions.

Don't ask it to add things up. My 11 demo electricity bills from 2026 come to $1,131.97, and this is what I got:

| How I asked | Answer |
|---|---|
| Paperless chat, `qwen2.5:3b` | $658.11 in the video |
| Paperless chat, `qwen2.5:14b` on the graphics card | $554.58, three times |
| All 11 amounts given to `qwen2.5:14b` directly, without Paperless | right once in three tries |

One reason is how the chat is built. One of the Paperless developers [wrote](https://github.com/paperless-ngx/paperless-ngx/pull/14851) that it gets 5 pieces of text for each question, so it never saw all 11 bills. The bigger model added its 5 bills correctly, but the other six were missing. The other reason is the model. The small one counted two amounts twice, and then added them up wrong.

### What leaves your network

I recorded the network traffic of both machines while `qwen2.5:3b` made suggestions for ten papers and answered eight questions. Paperless and Ollama sent nothing outside my network in that time. Ubuntu itself still set its clock and looked for updates.

The first setup does need the internet, for the Ollama image and the model files. Ollama also contacts its own website when it starts.

### Use a graphics card

Here Ollama runs on a Windows PC with an NVIDIA card, and Paperless stays on the server and uses it over your home network. My card is an RTX 4070 Ti with 12 GB. You don't need the Ollama container from above.

I didn't test a card with Docker on Linux. Ollama has [its own page for that](https://docs.ollama.com/docker).

In the examples, `192.168.1.50` is the PC and `192.168.1.10` is the Paperless server. Use your own addresses. `ipconfig` shows the PC's address, and `hostname -I` shows the server's. Reserve the PC's address in your router, so it stays the same.

1. On the PC, install Ollama from [ollama.com](https://ollama.com/download/windows), or in PowerShell:

   ```powershell
   winget install Ollama.Ollama
   ```

2. Open a new PowerShell window and download the model:

   ```powershell
   ollama pull qwen2.5:3b
   ```

3. Ollama only listens on the PC itself at first. This makes it listen on the PC's home network address:

   ```powershell
   setx OLLAMA_HOST "192.168.1.50:11434"
   ```

   Right-click the Ollama icon next to the clock, quit it, and start Ollama again from the Start menu. If Windows Firewall asks about Ollama, click Cancel. The next step sets the rule.

4. Open PowerShell as administrator. The window from Windows Firewall leaves its own rules for `ollama.exe`. If you clicked Allow, they let in every device on your network, and if you clicked Cancel, they block the server too. The first line deletes them, and a red message there only means that there were none. The second line lets in only the Paperless server:

   ```powershell
   Remove-NetFirewallRule -DisplayName "ollama.exe"
   New-NetFirewallRule -DisplayName "Ollama for Paperless" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 11434 -RemoteAddress 192.168.1.10
   ```

   If Windows asks about Ollama again later, run the first line again. I haven't run these two firewall commands on my PC. They follow the Microsoft documentation for [firewall rules](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules) and [New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule).

5. On the Paperless server, check that it can reach the PC:

   ```bash
   curl http://192.168.1.50:11434
   ```

   You should see `Ollama is running`. Right after a start, Ollama can need half a minute before it answers.

6. In Paperless, fill in the AI Settings [as above](#connect-paperless-to-it), but set LLM Endpoint to `http://192.168.1.50:11434`, and click Save.

7. Open a bill and click Suggest. The first one can take longer, because the model has to load first. That took between 3 and 36 seconds here, and the next one took less than a second on the same bill. Then, on the PC, open a new PowerShell window:

   ```powershell
   ollama ps
   ```

   Under PROCESSOR you should see `100% GPU`. The model leaves the card again after about 5 minutes, so check right after a suggestion.

Ollama has no password. Never open port 11434 on your router, and keep the firewall rule to that one server.

The PC has to be on for the AI to work. Everything else in Paperless works without it.

To undo it, turn off AI Enabled in Paperless, or put the old LLM Endpoint back. Then run these on the PC, the first one as administrator, and quit Ollama and start it again:

```powershell
Remove-NetFirewallRule -DisplayName "Ollama for Paperless"
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", $null, "User")
```

The second one took about two minutes here, so let it finish.

If you don't want Ollama anymore, uninstall it in the Windows settings under Installed apps.

## Step 10: Back it up, and test the backup

### Export

There's no backup button, but there's a command. On the first server:

```bash
cd /opt/stacks/paperless
docker compose exec webserver document_exporter ../export
```

Your papers, tags and users go into the `export` folder. You should see all of them counted. Mine says `58/58`.

### Prepare the second machine

On `newserver`, do [Docker](#docker) and [step 1](#step-1-get-the-files) to [step 3](#step-3-start-it) again, with these differences:

- Use the same Paperless version as on the first server.
- Make a new secret key and a new database password.
- Leave out `PAPERLESS_URL` and the proxy.
- Don't create the first user.

This shows that the address is still switched off. The line should start with a `#`:

```bash
grep PAPERLESS_URL docker-compose.env
```

That Paperless has to be empty. If there's already a paper inside, the import breaks that installation.

### Copy and import

On the first server:

```bash
scp -r /opt/stacks/paperless/export your-user@your-newserver-ip:/opt/stacks/paperless/
```

Type `yes`, then the password of your user on `newserver`.

On `newserver`:

```bash
cd /opt/stacks/paperless
docker compose exec webserver document_importer ../export
```

It should count the same number of papers as the export. Open `http://your-newserver-ip:8000`, and sign in with your old user and your old password. Search for one of your papers and open it.

### If newserver was only a test

Your mail account and its rule come along in the export. If both servers run, they split your new bills between them. So stop Paperless on `newserver`:

```bash
cd /opt/stacks/paperless
docker compose down
```

### If you're keeping newserver

- Add HTTPS there too, as in [step 4](#step-4-add-https), because its page is plain HTTP.
- Switch the mail rule off on one of the two servers. The switch is under Mail, next to the rule.
- Add the five `PAPERLESS_EMAIL_` lines from [step 8](#the-email-account-paperless-sends-from) to `docker-compose.env` on `newserver`, and run `docker compose up -d`. The export doesn't contain that file, so without the lines the reminder email can't be sent from there.
- Add the nightly line from step 11 there, because crontab isn't in the export either.

## Step 11: Run the backup every night

On the first server:

```bash
crontab -e
```

If it asks for an editor, type `1` for nano. Go to the end with Alt+/ and paste this line, all in one line. It's also in [crontab.txt](crontab.txt).

```
0 2 * * * (cd /opt/stacks/paperless && docker compose exec -T webserver document_exporter ../export) >> /opt/stacks/paperless/export.log 2>&1
```

The 2 means two at night, on the server's clock. That clock is often set to UTC, and `date` shows it.

The next morning, look at the end of the log, and at the time of the last export:

```bash
cd /opt/stacks/paperless
tail -n 3 export.log
ls -l export.log export/manifest.json
```

You should see all of your papers counted. The log has no date in it, so only `ls -l` tells you when the export ran. Nobody gets a message when it fails, so look at it now and then.

### Be careful with the export folder

Anyone who gets it can open every paper, and the password of your mail account is in there as plain text.

Papers you delete in Paperless stay in the export too. This removes them, but it also deletes every other file you put in that folder yourself:

```bash
docker compose exec webserver document_exporter ../export --delete
```

You also want a copy on another machine. [My Backrest video](https://youtu.be/Ds762IF4Zh0) sets up an encrypted one every night, for all of `/opt/stacks`, with the export and the three files you edited. In that video the Paperless folder is called `paperless-ngx`, and here it's `paperless`, so change the name where you type it in. I haven't run the two together with this folder name.

## Update Paperless

Read the [release notes](https://github.com/paperless-ngx/paperless-ngx/releases), and run the export first:

```bash
cd /opt/stacks/paperless
docker compose exec webserver document_exporter ../export
```

```bash
nano compose.yaml
```

Change the number behind `paperless-ngx:` to the new version, save the file, and then:

```bash
docker compose pull
docker compose up -d
```

I ran this from 3.6.2 to 3.6.3, and my papers were still there. The version is at the bottom left of the page. I haven't tested a bigger jump.

## If something goes wrong

| What you see | What to do |
|---|---|
| `Restarting` in `docker compose ps` | Run `docker compose logs webserver`. If it says `PAPERLESS_SECRET_KEY is not set or is the default`, put your own key in `docker-compose.env` and run `docker compose up -d` |
| `password authentication failed for user "paperless"` in `docker compose logs db` | The password has to be in `.env`, and `${DB_PASSWORD}` in both places in `compose.yaml`. If you changed it after the first start, put the first one back |
| `additional properties 'PAPERLESS_DBPASS' not allowed` | Put six spaces in front of `PAPERLESS_DBPASS` in `compose.yaml` |
| `permission denied` from Docker, or in `export.log` | Your user isn't in the `docker` group, or you haven't logged out and in again since the `usermod` line |
| `Forbidden (403)`, `CSRF verification failed` | Set `PAPERLESS_URL` without the `#` and with the name from your browser, then run `docker compose up -d` |
| `Bad Request (400)` on port 8000 | That's normal after step 4. Open the name from `PAPERLESS_URL` and not the IP address |
| Your file stays in the scans folder | See [If your file stays in the folder](#if-your-file-stays-in-the-folder) |
| `Unable to connect to the mail server` | Check the server, the port and the address. For Gmail it has to be the app password and not your normal one |
| `Error saving rule.` | Type a number for Order and for Maximum age (days) |
| Email isn't in the list of action types | Paperless has no email account to send from. Check the five lines from step 8, and run `docker compose up -d` |
| The workflow doesn't save | Type a number for Sort order |
| `Error loading settings` | Tick View in the UISettings row for that user |
| `Error retrieving suggestions.` | Check that Ollama is running, and the IP address under LLM Endpoint. If it says `504 Gateway Time-out`, the answer took longer than the 90 seconds the proxy waits |
| `FileExistsError` during the import | The new Paperless wasn't empty. Import into a fresh one |
| `service "webserver" is not running` in `export.log` | Paperless was stopped at that time. Start it with `docker compose up -d` |

## What this doesn't cover

- Paperless doesn't encrypt the papers on the server's disk.
- I haven't tested handwriting, a scanner that writes into the folder by itself, or a server with a firewall turned on.
- I haven't seen the certificate renew in this setup yet. Nginx Proxy Manager does that by itself.
