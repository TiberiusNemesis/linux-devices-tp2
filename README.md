# Linux Devices TP2

This project provides an Ubuntu environment for the Linux devices exercises.

## Requirements

Install and start Docker Desktop before running the commands below.

## Start the environment

From the project root, build the image:

```bash
docker build -t linux-devices-tp2:local .
```

Start an interactive shell:

```bash
docker run --rm -it \
  --mount "type=bind,source=$PWD,target=/work" \
  --workdir /work \
  linux-devices-tp2:local
```

The project root is available at `/work` in the container. Changes to files in
that directory remain on the host after the container exits.

## Prepare a session

Inside the container, prepare a temporary working directory for the session:

```bash
mkdir -p tp2-work
work=$(mktemp -d tp2-work/session.XXXXXX)
out=.
```

Run these commands when starting a new container session. The variables `out`
and `work` are available only in the current shell. Evidence text files are in
the project root; `tp2-work/` contains temporary files and is ignored. Run
`exit` to leave the environment.
