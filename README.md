# ArchiSteamFarm en Docker

Configuración para farmear cromos (cartas) de Steam de forma automática con
[ArchiSteamFarm (ASF)](https://github.com/JustArchiNET/ArchiSteamFarm) usando Docker Compose.

ASF farmea automáticamente **todos** los juegos de la cuenta que aún tienen cromos
pendientes — no hay que indicarle cuáles.

## Requisitos

- Docker y Docker Compose
- Una cuenta de Steam

## Puesta en marcha

1. **Cloná el repo** y copiá las plantillas:

   ```bash
   cp config/ASF.json.example config/ASF.json
   cp config/bot.json.example  config/bot.json
   ```

2. **Generá una cryptkey fuerte** y guardala en un archivo `.env` (NO se versiona):

   ```bash
   echo "ASF_CRYPTKEY=$(openssl rand -base64 32)" > .env
   chmod 600 .env
   ```

3. **Configurá la contraseña de la interfaz web** en `config/ASF.json`
   (campo `IPCPassword`). Va en texto plano: ASF descifra la contraseña de Steam
   con la cryptkey, pero **no** la `IPCPassword`, así que dejarla cifrada rompe el
   acceso a la web. Protegela con permisos del archivo:

   ```bash
   chmod 600 config/*.json
   ```

4. **Cargá tus credenciales de Steam** en `config/bot.json`
   (`SteamLogin` y `SteamPassword`). Para cifrar la contraseña con AES:

   - Más fácil: desde la interfaz web, al crear/editar el bot elegí el método AES.
   - O por consola, con ASF ya corriendo (ver más abajo), usando el comando
     `encrypt AES <tu_contraseña>` desde la sección *Commands*.

   El resultado va en `SteamPassword` con `"PasswordFormat": 1`.

5. **Levantá ASF**:

   ```bash
   docker compose up -d
   ```

6. **Primer login / Steam Guard**: abrí `http://localhost:1242`, ingresá la
   `IPCPassword`, encendé el bot con el botón y, cuando lo pida, escribí el código
   de Steam Guard (te llega al email o lo ves en la app móvil de Steam). ASF guarda
   la sesión, así que no te lo vuelve a pedir en cada arranque.

## Arranque automático

El servicio usa `restart: unless-stopped`, así que mientras Docker esté habilitado
en el sistema (`systemctl enable docker`), el contenedor se levanta solo al
encender la PC y retoma el farmeo usando la sesión guardada.

## Agregar más cuentas

Una cuenta = un archivo en `config/`. Creá `config/<nombre>.json` (por ejemplo
`cuenta2.json`) con el mismo formato que `bot.json.example`, con sus propias
credenciales y su contraseña cifrada. ASF lo detecta automáticamente.

## Qué NO se sube al repo

`.env` (la cryptkey) y todo el contenido real de `config/` (credenciales y
`*.db` con los tokens de sesión de Steam) están en `.gitignore`. Solo se versionan
las plantillas `.example` y el `IPC.config`.

## Acceso a la web

`config/IPC.config` hace que la interfaz escuche en todas las interfaces del
contenedor para poder entrar desde `http://localhost:1242`.
