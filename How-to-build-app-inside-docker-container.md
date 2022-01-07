# How to build app inside docker container

```bash
docker run --rm -it -v ${PWD}:/project --workdir /project --user=root:root --name flutter_stable_web \
  plugfox/flutter:stable-web /bin/bash -c \
  "cd /project && flutter pub get && flutter pub run build_runner build && flutter build web --release"
```