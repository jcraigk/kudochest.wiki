There are many ways to host the KarmaChest web components. The following is one possible way using the [Dokku platform](https://github.com/dokku/dokku) on a [Digital Ocean](https://www.digitalocean.com/) server. This is a low cost way of getting a single-team server up and running quickly.

1. Create an account at [Digital Ocean](https://www.digitalocean.com/)
2. Create a new Droplet. Select the Marketplace tab and enter "dokku". Select the current Dokku build that appears. The $5/mo option should be fine for small teams. Select a datacenter and provide your SSH key so you can access the server.

<img width="580" alt="create_droplet" src="https://user-images.githubusercontent.com/104095/119204651-d2af9280-ba4a-11eb-961a-5f9390e31d00.png">

3. Enter the IP address of the droplet in your browser. The Dokku init screen should appear. See the [Marketplace Docs](https://marketplace.digitalocean.com/apps/dokku?ipAddress=198.199.74.180#getting-started) for more info. Set the hostname according to how you have DNS setup. It's recommended to use `karmachest` subdomain on your organization domain such as `karmachest.my-company.com`. Click "Finish Setup".

4. You may want to disable root login via SSH and instead create a user for yourself (admin). This is optional.

```
ssh root@<ip-address>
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
ssh <admin-user>@<ip-address>
```

5. Run Dokku setup commands. See the [Environment Variables](https://github.com/jcraigk/karmachest/wiki/Installation#environment-variables) section for configuration details. You can set them all in one `dokku config:set` call or one at a time. Refer to the [Dokku docs](https://dokku.com/docs~v0.21.4/deployment/application-deployment/) for assistance.

```
# Create app
dokku apps:create karmachest

# Setup local storage
sudo mkdir -p /var/lib/dokku/data/storage/karmachest/response_images/tmp
sudo mkdir -p /var/lib/dokku/data/storage/karmachest/response_images/cache
sudo chmod -R 777 /var/lib/dokku/data/storage/karmachest
dokku storage:mount karmachest /var/lib/dokku/data/storage/karmachest:/storage

# Set ENV
dokku config:set karmachest <environment-var-string>

# Port forwarding
dokku proxy:ports-add karmachest http:80:3000
dokku proxy:ports-add karmachest https:443:3000
dokku proxy:ports-remove karmachest http:3000:3000
```

6. Use [LetsEncrypt](https://github.com/dokku/dokku-letsencrypt) if you need SSL encryption (required for Slack integration).

```
sudo dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git
letsencrypt:enable karmachest
letsencrypt:auto-renew
```

7. Use the [Dokku Postgres Plugin](https://github.com/dokku/dokku-postgres) to create and connect the database. It's probably a good idea to schedule a daily S3 backup so your users never lose karma even in case of failures. When the database gets linked to the app, the `DATABASE_URL` environment variable gets set automatically.

```
sudo dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
dokku postgres:create karmachest
dokku postgres:link karmachest karmachest
```

8. Use the [Dokku Redis Plugin](https://github.com/dokku/dokku-redis) for Redis. It's not necessary to backup Redis as it is used only for caching and performance.  When Redis gets linked to the app, the `REDIS_URL` environment variable gets set automatically.

```
sudo dokku plugin:install https://github.com/dokku/dokku-redis.git redis
dokku redis:create karmachest
dokku redis:link karmachest karmachest
```

9. Clone the repo (https://github.com/jcraigk/karmachest) and push it to the `master` git branch on your new Dokku server. If you configured everything correctly, you should see the KarmaChest login page when you load up the host in your browser.