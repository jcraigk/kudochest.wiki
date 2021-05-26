There are many ways to host the KarmaChest web components. The following is one possible way using the [Dokku platform](https://github.com/dokku/dokku) on a [Digital Ocean](https://www.digitalocean.com/) server. This is a low cost way of getting a single-team server up and running quickly.
&nbsp;  
&nbsp;  

## Setup

1. Create an account at [Digital Ocean](https://www.digitalocean.com/)
&nbsp;  
&nbsp;  

2. Create a new Droplet. Select the Marketplace tab and enter "dokku". Select the current Dokku build that appears (these instructions reflect Dokku 0.21.4 on Ubuntu 20.04). The smallest Droplet size should be fine for small teams. Select a datacenter and provide your SSH key so you can access the server.

<img width="580" alt="create_droplet" src="https://user-images.githubusercontent.com/104095/119204651-d2af9280-ba4a-11eb-961a-5f9390e31d00.png">
&nbsp;  


3. Enter the IP address of the Droplet in your browser. The Dokku init screen should appear. In the "Hostname" field, enter the value of `<karmachest-host>`. Leave "Use virtualhost naming for apps" **disabled**. Click "Finish Setup".

<img width="649" alt="dokku_hostname" src="https://user-images.githubusercontent.com/104095/119223286-539f7600-baad-11eb-96ba-d2792f1f3312.png">
&nbsp;  


4. You must assign a valid domain name to your server so that it can handle SSL traffic. For the best UX, setup a `karmachest` subdomain on your organization's DNS, such as `karmachest.my-company.com`, and point it at the new Droplet IP address. This full domain name (subdomain included) will be referred to as `<karmachest-host>` below.
&nbsp;  
&nbsp;  


5. Optional security step: you should disable root login via SSH. Replace `<admin-user>` with your desired username.

```
ssh root@<karmachest-host>
adduser <admin-user>
usermod -aG sudo <admin-user>
su - <admin-user>
mkdir ~/.ssh
chmod 700 ~/.ssh
vim ~/.ssh/authorized_keys
# => Paste result of local: `cat ~/.ssh/id_rsa.pub`
chmod 600 ~/.ssh/authorized_keys
exit
sudo vim /etc/ssh/sshd_config
# => Change PermitRootLogin to "no"
sudo systemctl reload sshd
exit
ssh <admin-user>@<karmachest-host>
```
&nbsp;  


6. SSH into the Droplet as `<admin-user>` (or `root` if you skipped the last step) and run the following commands.

```
# Create app
dokku apps:create karmachest

# Setup local storage
sudo mkdir -p /var/lib/dokku/data/storage/karmachest/response_images/tmp
sudo mkdir -p /var/lib/dokku/data/storage/karmachest/response_images/cache
sudo chmod -R 777 /var/lib/dokku/data/storage/karmachest
dokku storage:mount karmachest /var/lib/dokku/data/storage/karmachest:/storage

# Domain
dokku domains:set karmachest <karmachest-host>

# Port forwarding
dokku proxy:ports-set karmachest http:80:3000 https:443:3000
```
&nbsp;  


7. Setup the necessary [Environment Variables](https://github.com/jcraigk/karmachest/wiki/Installation#environment-variables). The following represents a bare minimum. You can generate a new secret key base by running `rails secret`.

```
dokku config:set karmachest \
  RAILS_ENV=production \
  RAILS_SECRET_KEY_BASE=<secret-key-base> \
  ASSET_HOST=https://<karmachest-host> \
  WEB_DOMAIN=<karmachest-host>
```

Make sure the following variables are set if integrating with Discord.

```
DISCORD_LISTENER_STARTUP_DELAY=15
DOKKU_WAIT_TO_RETIRE=10
```
&nbsp;  


8. Use the [Dokku Postgres Plugin](https://github.com/dokku/dokku-postgres) to create and link the database. You should schedule a daily S3 backup so your users never lose karma even in case of failures. When the database gets linked to the app, the `DATABASE_URL` environment variable gets set automatically.

```
sudo dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
dokku postgres:create karmachest
dokku postgres:link karmachest karmachest

# Optional S3 backups
postgres:backup-auth karmachest <aws-access-key-id> <aws-secret-access-key> <aws-default-region>
postgres:backup-schedule karmachest <schedule> <bucket-name>
postgres:backup karmachest <bucket-name>
```
&nbsp;  


9. Use the [Dokku Redis Plugin](https://github.com/dokku/dokku-redis) for Redis. It's not necessary to backup Redis as it is used only for caching.  When Redis gets linked to the app, the `REDIS_URL` environment variable gets set automatically.

```
sudo dokku plugin:install https://github.com/dokku/dokku-redis.git redis
dokku redis:create karmachest
dokku redis:link karmachest karmachest
```
&nbsp;  


10. Use [LetsEncrypt](https://github.com/dokku/dokku-letsencrypt) if you need SSL encryption (required for Slack integration).

```
sudo dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git
dokku config:set --no-restart karmachest DOKKU_LETSENCRYPT_EMAIL=<admin-email-address>
dokku letsencrypt:enable karmachest
dokku letsencrypt:auto-renew
```
&nbsp;  


11. Clone the repo (https://github.com/jcraigk/karmachest) to your local machine. You'll need to compile assets and commit them before pushing to Dokku. See the [README](https://github.com/jcraigk/karmachest) for details on development dependencies.

```
bundle exec rails assets:precompile 
git add ./public/packs --force
git commit -m 'Add assets'
```
&nbsp;  


12. The `Procfile` in the root of the repo controls what processes get run by Dokku. If you do not need Discord integration, remove `listener: bin/discord_listener` and git add / git commit. You may also want to tweak details of the `CHECKS` and `DOKKU_SCALE` files. By default, one web process and one worker process will be run. See [Dokku Process Management](https://dokku.com/docs/processes/process-management/) for help.
&nbsp;  
&nbsp;  


13. Push the build to the `master` git branch on your new Dokku server.

```
git remote add dokku dokku@<karmachest-host>:karmachest
git push dokku master
```

After the deploy completes, you should see the KarmaChest login page when you visit `<karmachest-host>` in your browser.