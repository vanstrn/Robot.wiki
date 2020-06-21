See:
https://community.arm.com/developer/tools-software/tools/b/tools-software-ides-blog/posts/getting-started-with-docker-for-arm-on-linux

Steps:
1. Add `export DOCKER_CLI_EXPERIMENTAL=enabled` to `~/.bashrc`

2. Run `docker run --rm --privileged docker/binfmt:820fdd95a9972a5308930a2bdfb8573dd4447ad3` This allows Buildx to use ARM formats to build images. Run `cat /proc/sys/fs/binfmt_misc/qemu-aarch64` to verify this was done properly.

3. Start a Cross-compiler instance. 
```
docker buildx create --name mybuilder
docker buildx use mybuilder
docker buildx inspect --bootstrap
```

4. You're now able to run Docker buildx...
