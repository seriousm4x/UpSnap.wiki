1. Stop the container
2. Add `user: 1000:1000` to your `docker-compose.yml`. Replace 1000 with your uid:gid.
3. Change folder permissions (create `data` folder if it doesn't exist)
```bash
chown -R 1000:1000 ./data
```
4. Start the container