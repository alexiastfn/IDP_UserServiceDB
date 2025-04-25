# UserService Database

## Tables

| user_id | username | password |
| ------- | -------- | -------- |


## Cmds

```bash
docker build -t userservice-db .
docker run -d -p 5432:5432 --name userservice-db userservice-db
```