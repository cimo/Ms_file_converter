# Ms_file_converter
Microservice file converter.

Depend on "Ms_cronjob" (use "ms_cronjob-volume" to share the certificate).

It's possible to use a custom certificate instead of self‑signed.
Just add it to the "/certificate/custom/" folder and change the env variable before build the container.

## Info:
- Cross platform (Windows, Linux)
- WSLg for WSL2 (Run linux GUI app directly in windows) with full nvidia GPU host support.
- Libre office

## Trust proxy
For forward the ip of the user, when this microservice is called from a proxy or from another service, add the ip of the machine that connects directly to the microservice to "MS_FC_TRUST_PROXY" in "env/local.env":
```
MS_FC_TRUST_PROXY='loopback,x.x.x.x'
```

## Installation
1. For build and up write on host terminal:
```
bash docker/container_execute.sh "local" "build-up"
```

2. Just for up write on host terminal:
```
bash docker/container_execute.sh "local" "up"
```

## Reset
1. Delete this from the root:
    - .cache
    - .local
    - .npm
    - .pki
    - .venv
    - dist
    - node_modules
    - package-lock.json

2. Follow the "Installation" instructions.

## Api
1. Info
```
url = https://localhost:1043/info
method = GET
```

2. Login
```
url = https://localhost:1043/login
method = GET
```

3. Convert
```
url = https://localhost:1043/api/toPdf
url = https://localhost:1043/api/toJpg
method = POST

form-data

key             value
---             ---
file            "upload field"
```

4. Logout
```
url = https://localhost:1043/logout
method = GET
```

## Gui
1. For execute "Libre office" GUI write on container terminal:
```
bash script/libreoffice.sh
```
