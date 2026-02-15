The aim of this repo is to get to grips with kubernetes + helm, probably via k3s.
A win would be
1. Cloud Native PG + OpenEBS PV ZFS doing backups
2. GlitchTip running
3. OpenObserve running in DaemonSet collecting logs
4. Secrets managed properly somewhere
5. Tailscale operating on some nodes
6. Pulling from GHCR or similar and auto restarts

But everything has to start somewhere!


# Setup
get [k3s](https://docs.k3s.io/) and [helm](https://helm.sh/docs/intro/install/)
