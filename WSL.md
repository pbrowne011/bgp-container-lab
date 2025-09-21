# WSL Guide

FIXME(pat) Some brief notes that I need to summarize before committing

- Had to read the Containerlab guide for how to use with Windows, see the link
  here: https://containerlab.dev/windows/
- One tricky part: I had Docker Desktop already installed and hooked up to my
  WSL. `clab` doesn't like this. (see the [manual
  setup](https://containerlab.dev/windows/#manual-wsl-setup), specifically the
  note about "WSL2 and Docker Desktop"). Needed to remove the Docker setting
  from WSL ([this
  link](https://docs.docker.com/desktop/features/wsl/#turn-on-docker-desktop-wsl-2),
  opposite steps as you need to disable).
- Once this was done, had to reinstall Docker again, this time for WSL. I did it
  using their [setup script](https://containerlab.dev/setup).
- You need to run `dockerd`, the Docker daemon, in a separate shell (or in the
  background) first. I ran in a separate shell.
- As a result of this process, I couldn't use the `docker` CLI anymore, as this
  is for working with Docker Desktop. This is why I added the `clab` alternate
  commands to [README.md](README.md).
