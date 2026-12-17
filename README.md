# JOD-FLOW 2.2 signed update feed

This repository contains public update files for **JOD-FLOW 2.2 only**, not the full app. Do not use this feed with JOD-FLOW 1.

## Setup once on each 2.2 computer

1. Close JOD-FLOW 2.2. Back up the existing `app/config.json` and `app/update-public.pem`.
2. Download [update-public.pem](update-public.pem) and place it at `app/update-public.pem` for the JOD-FLOW **2.2** installation. Verify its SHA-256 below with the maintainer.
3. Edit only `updateUrl` in `app/config.json` to the URL below. Keep the other settings and licence unchanged.
4. Open that installation and choose **Check Update**.

Feed URL: `https://raw.githubusercontent.com/jodj8121-max/jod-flow-2-2-updates/main/`

Public key SHA-256: `077466ae1b302510da37829d6d46c38424c305dd7a22008e9be64db2f123b28d`

The update client checks the manifest signature and the payload hash before applying.
