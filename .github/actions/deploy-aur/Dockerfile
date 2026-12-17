# Vendored from KSXGitHub/github-actions-deploy-aur@v4.1.3 (MIT, see LICENSE.md).
# Only change: pull the official Arch Linux base image from GHCR instead of
# Docker Hub. Anonymous Docker Hub pulls from shared GitHub runner IPs can fail
# with HTTP 429 "too many failed login attempts", which broke a deploy.
# Arch Linux publishes this image daily at ghcr.io/archlinux/archlinux.
FROM ghcr.io/archlinux/archlinux:base

RUN pacman -Syu --noconfirm
RUN pacman -S --noconfirm --needed --overwrite '*' \
      openssh sudo base-devel \
      git fakeroot binutils gcc awk binutils xz \
      libarchive bzip2 coreutils file findutils \
      gettext grep gzip sed ncurses util-linux \
      pacman-contrib debugedit

COPY entrypoint.sh /entrypoint.sh
COPY build.sh /build.sh
COPY ssh_config /ssh_config

ENTRYPOINT ["/entrypoint.sh"]
