```
docker ps

# リアルタイムで追う
docker logs -f <container_name_or_id>

# 過去のログ（最後の100行）
docker logs --tail=100 <container>
```