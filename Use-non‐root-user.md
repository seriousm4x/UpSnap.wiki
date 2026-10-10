# Running as a Non-Root User (Linux)

UpSnap can be run as a non-root user (rootless mode) in Docker or by using the binary. `CAP_NET_RAW` capability is required for privileged ping (ICMP) and network device scanning (nmap). Admins who do not want to grant `CAP_NET_RAW` can use an unprivileged ping (UDP) instead but will not be able to use network scanning.

## Docker

**Refer to examples here: [docker-compose.yml](https://github.com/seriousm4x/UpSnap/blob/master/docker-compose.yml)**

1. Stop the container if it's running
2. Add `user: 1000:1000` to your `docker-compose.yml`. IMPORTANT note if you use ssh/sshpass in your wake/shutdown commands: this image creates an `upsnap` user and group in order for `ssh` and `sshpass` to work properly. If you want a different UID/GID and use ssh/sshpass, you must build a custom image.
3. Change folder permissions for the Docker volume (create `data` folder if it doesn't exist)

```bash
chown -R 1000:1000 ./data
```

4. For Privileged Ping and Network Device Scanning - grant the container `CAP_NET_RAW` capability in your `docker-compose.yml`. Skip to step #6. **_UpSnap defaults to privileged ping_**
5. For Un-Privileged Ping and no network device scanning - set `sudo sysctl net.ipv4.ping_group_range="0 2147483647"` on your host. Also, set environment variable `UPSNAP_PING_PRIVILEGED=FALSE` in your `docker-compose.yml`.
6. Start the container

## Binary

1. Privileged Ping and Network Device Scanning - requires the binary be granted the `CAP_NET_RAW` capability by running this command once. Skip to step #3. **_UpSnap defaults to a privileged ping_.**

```bash
sudo setcap cap_net_raw=+p ./upsnap
```

2. For Un-Privileged Ping and no network device scanning - set `sudo sysctl net.ipv4.ping_group_range="0 2147483647"` on your host. Also, set environment variable `export UPSNAP_PING_PRIVILEGED=FALSE`.
3. Run the binary
