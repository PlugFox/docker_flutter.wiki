Prune:
`docker image prune -af`

Remove all image:
```bash
#!/usr/bin/env bash

docker image prune -af
docker rmi $(docker images -q)
docker rm -v $(docker ps -qa)
```