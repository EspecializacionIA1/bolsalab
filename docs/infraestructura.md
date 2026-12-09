# Infraestructura en AWS

> **Dada de baja el 9 de diciembre de 2026.** Al terminar el proyecto borramos todo lo de AWS: el servidor, la red, los buckets, la zona de Route 53, los roles y el parámetro de la contraseña de MLflow. bolsa-lab.site ya no responde y el workflow de CD está desactivado en GitHub. El resto del documento describe cómo estaba armada y sirve para volver a crearla; el detalle del cierre está en la sección "Costo y cierre".

BolsaLAB corría en un solo servidor de AWS (`us-east-1`), con el dominio `bolsa-lab.site`. Toda la infraestructura está escrita en Terraform (`infra/`) y lo que corría en el servidor, en `deploy/`.

| Dirección | Qué es | Acceso |
|---|---|---|
| https://bolsa-lab.site | La app en Next.js, en construcción | Pública |
| https://bolsa-lab.site/api/docs | La API en FastAPI y su documentación | Pública, con límite de 30 predicciones por minuto por IP |
| https://mlflow.bolsa-lab.site | Experimentos y modelo registrado | Usuario y contraseña del equipo |

## Cómo está armado

```
Navegador ──443──▶ EC2 t3.small ──▶ Caddy ──┬─▶ /api/* ──▶ API (FastAPI + modelo crash_reaction_v1)
                                             ├─▶ frontend (sitio estático de Next.js)
                                             └─▶ MLflow ──┬─ corridas: SQLite en el disco
                                                          └─ modelos: S3
```

- **Caddy** recibe todo el tráfico, saca y renueva solo los certificados HTTPS (Let's Encrypt) y pide la contraseña antes de dejar pasar a MLflow.
- **La API y MLflow** no tienen puertos abiertos: solo se llega a ellos a través de Caddy. Caddy le pasa a la API la IP real de cada usuario, para el límite por IP, y corta cualquier petición de más de 10 KB.
- **Sin SSH:** el servidor solo abre 80 y 443. Se entra con SSM Session Manager.
- **Sin claves guardadas:** el servidor usa un rol de IAM y nosotros entramos a AWS con IAM Identity Center (SSO).

## Terraform (`infra/`)

| Carpeta | Qué crea | Dónde guarda su estado |
|---|---|---|
| `infra/bootstrap/` | El bucket S3 donde Terraform guarda su estado (con versiones, cifrado y sin acceso público). Se aplica una sola vez | Local, no va a git |
| `infra/main/` | Red, servidor, IP fija, permisos, bucket de artefactos de MLflow, presupuesto de USD 25 y DNS en Route 53 | En el bucket de `bootstrap`, con bloqueo |

| Archivo de `infra/main/` | Qué tiene |
|---|---|
| `network.tf` | VPC propia con una subred pública. La cuenta no tenía VPC por defecto |
| `server.tf` | EC2 `t3.small` con Amazon Linux 2023, disco cifrado de 20 GB, CPU en modo `standard` (si se pasa, se vuelve lento pero no cobra más), solo IMDSv2 y una IP fija |
| `user_data.sh` | Al primer arranque instala Docker y docker compose, y crea 2 GB de swap |
| `iam.tf` | Rol del servidor: SSM, el bucket de artefactos y solo los parámetros `/bolsalab/*` |
| `storage.tf` | Bucket privado y cifrado para los artefactos de MLflow y el frontend compilado (carpeta `frontend/`) |
| `budget.tf` | Aviso por correo al 80 % del gasto real y si el pronóstico pasa los USD 25 |
| `dns.tf` | Zona de `bolsa-lab.site`: `A` para la raíz y para `mlflow`, `CNAME` de `www`, `CAA` (solo Let's Encrypt) y SPF y DMARC, que rechazan correos falsos con nuestro dominio |

El dominio está comprado en GoDaddy; allá solo cambiamos los servidores DNS por los de Route 53 (`terraform output name_servers`).

## Lo que corre en el servidor (`deploy/`)

| Archivo | Para qué |
|---|---|
| `docker-compose.yml` | Los servicios `caddy`, `api` y `mlflow`. La imagen de la API se construye con `backend/Dockerfile` |
| `Caddyfile` | Qué dominio va a dónde, dónde se pide la contraseña y qué página se muestra en un 404 |
| `mlflow/Dockerfile` | MLflow 3.18 con boto3, instalado con uv |
| `mlflow/requirements.txt` | Versiones exactas, generadas con `uv pip compile requirements.in` |
| `start.sh` | Lee el hash de la contraseña de Parameter Store, crea el `.env` del servidor, descarga el frontend desde S3 y levanta todo |

En el servidor, el repo vive en `/opt/bolsalab/repo` y los datos en `/opt/bolsalab/data` (certificados, base de MLflow y frontend compilado), fuera de los contenedores.

## Usuario y contraseña de MLflow

- Usuario: `bolsalab`. La contraseña se comparte por un canal privado, nunca por git.
- En AWS solo guardamos su **hash** (bcrypt), cifrado en Parameter Store: `/bolsalab/mlflow_password_hash`.
- En el navegador aparece la ventana de inicio de sesión del propio navegador.
- Para usarlo desde código, en el `.env` local:
  ```
  MLFLOW_TRACKING_URI=https://mlflow.bolsa-lab.site
  MLFLOW_TRACKING_USERNAME=bolsalab
  MLFLOW_TRACKING_PASSWORD=...
  ```
  Sin esas líneas, el código vuelve a usar el `mlflow.db` local.

**Cambiar la contraseña:**
```powershell
docker run --rm -it caddy:2.10-alpine caddy hash-password
aws ssm put-parameter --name /bolsalab/mlflow_password_hash --type SecureString --overwrite --value '<hash>'
```
Y luego, en el servidor: `sudo bash /opt/bolsalab/repo/deploy/start.sh`.

## Tareas comunes

**Entrar a AWS desde la terminal:**
```powershell
$env:AWS_PROFILE = "bolsalab"
aws sso login
```

**Cambiar la infraestructura:**
```powershell
cd infra/main
terraform plan     # revisar que no diga "destroy" sin querer
terraform apply
```
Los cambios se hacen en el código, no con clics en la consola. Si se cambia algo a mano, Terraform lo revierte en el siguiente `apply`.

**Entrar al servidor** (necesita el *Session Manager plugin* de la CLI):
```powershell
cd infra/main
terraform output -raw connect_command
```

**Actualizar lo que corre en el servidor:** lo hace solo el CD (`.github/workflows/cd.yml`). Después de cada merge a `main`, si la CI pasó, GitHub Actions compila el frontend, pide credenciales temporales a AWS con OIDC (rol `bolsalab-github-deploy`, definido en `infra/main/github.tf`), sube el sitio a la carpeta `frontend/` del bucket, le manda al servidor por SSM `git pull` y `deploy/start.sh`, y comprueba `/api/health`. El rol solo lo puede usar este repo desde `main`, y solo puede mandar comandos a este servidor y escribir en esa carpeta. El pipeline lee dos variables del repo en GitHub: `AWS_DEPLOY_ROLE_ARN` y `SERVER_ID` (`terraform output deploy_role_arn` y `terraform output server_id`).

A mano, si hace falta revisar algo en el servidor:
```bash
cd /opt/bolsalab/repo/deploy
sudo git pull && sudo bash start.sh
sudo docker compose ps
sudo docker compose logs mlflow --tail 30
```

**Probar en local como en producción** (el frontend compilado, Caddy y la API en Docker). Necesita un `deploy/.env` con valores de prueba y `DOMAIN=localhost`:
```powershell
cd frontend
npm run build
cd ..\deploy
$env:SITE_DIR = "../frontend/out"
docker compose up --build --no-deps api caddy
```
Queda en `https://localhost`; el navegador advierte del certificado porque es local.

**Publicar las corridas y el modelo en MLflow** (no reentrena ni toca el 20 % de prueba), con el `.env` apuntando al servidor:
```bash
uv run python -m bolsalab.modeling.mlflow_backfill
uv run python -m bolsalab.modeling.mlflow_tracking
```

## Costo y cierre

El costo venía del servidor, la IP fija, el disco y Route 53. El 9 de diciembre de 2026 cerramos todo así:

1. Descargamos el bucket de artefactos de MLflow (91 archivos, 4 MB) a una carpeta local, fuera del repo. El historial de corridas también está en `mlflow.db`.
2. `terraform destroy` en `infra/main`: borró los 26 recursos.
3. Borramos a mano lo que no estaba en `infra/main`: el parámetro `/bolsalab/mlflow_password_hash` y el bucket del estado `bolsa-lab-site-tfstate`, con todas sus versiones.
4. Desactivamos el workflow de CD en GitHub, porque el rol con el que desplegaba ya no existe.

**Para volver a montarla:** aplicar primero `infra/bootstrap` (crea de nuevo el bucket del estado), después `infra/main`, crear otra vez el parámetro de la contraseña (sección "Usuario y contraseña de MLflow"), cambiar en GoDaddy los servidores DNS por los nuevos de Route 53, actualizar las variables `AWS_DEPLOY_ROLE_ARN` y `SERVER_ID` del repo y reactivar el workflow de CD.

## Problemas que encontramos

| Síntoma | Causa | Arreglo |
|---|---|---|
| `terraform plan`: *no matching EC2 VPC found* | La cuenta no tenía VPC por defecto en `us-east-1` | Creamos una VPC propia (`network.tf`) |
| `aws configure sso`: *invalid_scope* | Valor equivocado en *SSO registration scopes* | Usar `sso:account:access` |
| MLflow abre, pero las corridas dan *Request error INTERNAL_ERROR* | MLflow 3 bloquea (403) los `POST` del navegador si su origen no está permitido | `--cors-allowed-origins=https://mlflow.bolsa-lab.site` |
| MLflow abre en una vista vacía | MLflow 3 arranca en la vista **GenAI** | Cambiar a **Model training**, arriba a la izquierda |
