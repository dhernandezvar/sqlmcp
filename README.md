# sqlmcp
# Guía de Configuración — Oracle MCP AI Client

Cliente de consultas en lenguaje natural para Oracle Database, usando SQLcl MCP + OCI GenAI.

---

## Configuración de variables de entorno

Antes de ejecutar cualquier componente, define las variables de entorno en tu sesión. La forma recomendada es agregarlas a `~/.bashrc` para que persistan entre sesiones:

```bash
# ── OCI ──────────────────────────────────────────────────────────
export OCI_COMPARTMENT_OCID="ocid1.compartment.oc1..aaaaaaaXXXXXXXXXXXXX"
export OCI_REGION="us-chicago-1"
export OCI_MODEL_ID="openai.gpt-oss-120b"
export OCI_CONFIG_FILE="$HOME/.oci/config"
export OCI_CONFIG_PROFILE="DEFAULT"
export OCI_API_KEY="$HOME/.oci/apikeyprivado.pem"

# ── Base de datos ─────────────────────────────────────────────────
export DB_PASSWORD="TuContraseña"
export DB_TNS_ALIAS="demos_high"
export TNS_ADMIN="/home/opc/wallet"
```

Para aplicar los cambios en la sesión actual sin reiniciar:

```bash
source ~/.bashrc
```

Para verificar que quedaron definidas:

```bash
echo "Compartimento : $OCI_COMPARTMENT_OCID"
echo "Región        : $OCI_REGION"
echo "TNS Alias     : $DB_TNS_ALIAS"
echo "Wallet dir    : $TNS_ADMIN"
```

> Con estas variables definidas, **no es necesario pasar credenciales ni rutas por línea de comandos**. Los clientes las leen automáticamente al iniciar.

---

## Tabla de contenidos

1. [Prerrequisitos](#1-prerrequisitos)
2. [Instalación de SQLcl y habilitación de MCP](#2-instalación-de-sqlcl-y-habilitación-de-mcp)
3. [Configuración de conexiones en SQLcl](#3-configuración-de-conexiones-en-sqlcl)
4. [Configuración de OCI](#4-configuración-de-oci)
5. [Instalación del entorno Python](#5-instalación-del-entorno-python)
6. [Ejecución del cliente](#6-ejecución-del-cliente)
7. [Referencia de variables de entorno](#7-referencia-de-variables-de-entorno)

---

## 1. Prerrequisitos

Antes de comenzar, asegúrate de contar con lo siguiente:

| Componente | Versión mínima | Notas |
|---|---|---|
| Java (JDK/JRE) | 26.0.1 | Requerido por SQLcl |
| SQLcl (Oracle) | 24.x | Debe incluir soporte MCP |
| Python | 3.9+ | Compatibilidad garantizada con el cliente |
| Cuenta OCI | — | Con acceso al servicio Generative AI |
| Oracle Database | 12c+ | Acceso con usuario y contraseña |

### Instalar Java 26 en Oracle Linux 9

En instancias de Oracle Cloud Infrastructure (OCI) con Oracle Linux 9, el repositorio `ol9_oci_included` viene habilitado por defecto y contiene los paquetes oficiales de Oracle JDK.

Oracle divide la instalación en dos paquetes:
- `jdk-26-headless` — JRE sin componentes gráficos, suficiente para SQLcl y el cliente Python.
- `jdk-26-headful` — JDK completo con herramientas de desarrollo (depende de `headless` e lo instala automáticamente).

```bash
# Opción A: solo runtime headless (recomendado para servidores)
sudo dnf install jdk-26-headless -y

# Opción B: JDK completo
sudo dnf install jdk-26-headful -y
```

Si el repositorio de Oracle JDK no está habilitado (instancias fuera de OCI), agrégalo primero:

```bash
sudo dnf install oracle-java-jdk-release-el9 -y
sudo dnf install jdk-26-headless -y
```

### Verificar la instalación

```bash
java -version
```

La salida esperada es:

```
java version "26.0.1" 2026-04-21
Java(TM) SE Runtime Environment (build 26.0.1+8-34)
Java HotSpot(TM) 64-Bit Server VM (build 26.0.1+8-34, mixed mode, sharing)
```

El JDK queda instalado en `/usr/lib/jvm/jdk-26-oracle-x64` y el framework `alternatives` registra automáticamente el comando `java` en el PATH.

---

## 2. Instalación de SQLcl y habilitación de MCP

### 2.1 Descargar e instalar SQLcl

Descarga SQLcl desde el sitio oficial de Oracle:  
[https://www.oracle.com/database/sqldeveloper/technologies/sqlcl/](https://www.oracle.com/database/sqldeveloper/technologies/sqlcl/)

```bash
# Descomprimir el archivo descargado
unzip sqlcl-<version>.zip -d /opt/sqlcl

# Agregar al PATH
echo 'export PATH="/opt/sqlcl/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 2.2 Verificar la instalación

```bash
sql -V
```

Debe mostrar la versión de SQLcl, por ejemplo: `SQLcl: Release 24.x.x`.

### 2.3 Habilitar el modo MCP en SQLcl

El modo MCP se activa pasando el flag `-mcp` al iniciar SQLcl. Este flag instruye a SQLcl para que exponga sus herramientas a través del protocolo JSON-RPC 2.0 sobre `stdio`.

```bash
# Sintaxis básica para verificar que MCP inicia correctamente
sql usuario/contraseña@host:puerto/servicio -mcp
```

> **Nota:** SQLcl en modo MCP no abre un prompt interactivo; en su lugar espera mensajes JSON por `stdin`. El cliente Python se encarga de este protocolo automáticamente.

---

## 3. Configuración de conexiones en SQLcl

El cliente usa el comando `list-connections` de MCP para descubrir las conexiones guardadas y luego se conecta por nombre. Por eso es importante registrar las conexiones en SQLcl antes de usar el cliente.

### 3.1 Conexión directa (host/puerto/servicio)

Inicia SQLcl de forma interactiva y guarda la conexión:

```bash
sql /nolog
```

Dentro del prompt de SQLcl:

```sql
-- Guardar una conexión con nombre
connmgr save -name mi_conexion -url jdbc:oracle:thin:@host:1521/servicio -user usuario -password contraseña

-- Verificar que quedó guardada
connmgr list
```

### 3.2 Conexión con Wallet / TNS (Oracle Autonomous Database)

```bash
# Definir la variable de entorno que apunta al directorio del wallet
export TNS_ADMIN=/home/opc/wallet

sql /nolog
```

Dentro del prompt de SQLcl:

```sql
-- Guardar conexión usando alias TNS (ej: demos_high definido en tnsnames.ora)
connmgr save -name demos_high -url jdbc:oracle:thin:@demos_high -user usuario -password contraseña

-- Listar conexiones guardadas
connmgr list
```

El alias `demos_high` debe existir en el archivo `$TNS_ADMIN/tnsnames.ora`.

### 3.3 Verificar que MCP expone las conexiones

```bash
# Prueba rápida: iniciar MCP y enviar list-connections
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"clientInfo":{"name":"test","version":"1.0"}}}' \
  | sql usuario/contraseña@host:1521/servicio -mcp
```

Si la respuesta contiene `"result"` con `serverInfo`, SQLcl MCP está funcionando correctamente.

---

## 4. Configuración de OCI

El cliente utiliza OCI Generative AI Inference para procesar las preguntas en lenguaje natural.

### 4.1 Archivo de configuración OCI

Crea o edita `~/.oci/config`:

```ini
[DEFAULT]
user=ocid1.user.oc1..aaaaaaaXXXXXXXXXXXXX
fingerprint=xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx
tenancy=ocid1.tenancy.oc1..aaaaaaaXXXXXXXXXXXXX
region=us-chicago-1
key_file=~/.oci/apikeyprivado.pem
```

### 4.2 Variables de entorno requeridas

Como mínimo debes exportar el OCID del compartimento donde tienes acceso al modelo de GenAI:

```bash
export OCI_COMPARTMENT_OCID="ocid1.compartment.oc1..aaaaaaaXXXXXXXXXXXXX"
```

Opcionalmente, puedes sobreescribir los valores por defecto:

```bash
export OCI_REGION="us-chicago-1"
export OCI_MODEL_ID="openai.gpt-oss-120b"
export OCI_CONFIG_FILE="~/.oci/config"
export OCI_CONFIG_PROFILE="DEFAULT"
```

### 4.3 Permisos IAM necesarios

El usuario OCI debe tener al menos la siguiente política en el compartimento:

```
Allow group <tu-grupo> to use generative-ai-family in compartment <nombre-compartimento>
```

---

## 5. Instalación del entorno Python

### 5.1 Verificar Python

```bash
python3 --version
# Debe mostrar Python 3.9 o superior
```

Si no está instalado:

```bash
# Oracle Linux / Amazon Linux
sudo dnf install python3.11 -y

# Ubuntu / Debian
sudo apt install python3.11 python3.11-venv -y
```

### 5.2 Crear entorno virtual (recomendado)

```bash
# Crear el entorno virtual
python3 -m venv venv

# Activar el entorno virtual
source venv/bin/activate          # Linux / macOS
# venv\Scripts\activate           # Windows
```

### 5.3 Instalar dependencias

Con el entorno virtual activo, instala desde el archivo `requirements.txt`:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

El archivo `requirements.txt` contiene:

```
# OCI Python SDK (incluye generative_ai_inference, config, retry)
oci>=2.126.0

# Servidor web (solo requerido por web_client.py)
flask>=3.0.0
```

### 5.4 Verificar la instalación

```bash
python3 -c "import oci; print('OCI SDK:', oci.__version__)"
python3 -c "import flask; print('Flask:', flask.__version__)"
```

---

## 6. Ejecución del cliente

Asegúrate de tener activo el entorno virtual y las variables de entorno definidas en `~/.bashrc` antes de ejecutar.

### 6.1 Cliente de terminal (`mcp_client.py`)

**Con credenciales explícitas en la línea de comandos:**

```bash
# Conexión directa (host:puerto/servicio)
python3 mcp_client.py \
  --sqlcl sql \
  --db-user DEMOMCP \
  --db-password TuContraseña \
  --db-url localhost:1521/XEPDB1

# Conexión con Wallet / TNS
python3 mcp_client.py \
  --sqlcl sql \
  --db-user DEMOMCP \
  --db-password TuContraseña \
  --tns-alias demos_high \
  --wallet-dir /home/opc/wallet
```

**Con conexión guardada en SQLcl y variables de entorno** (recomendado):

Si la conexión ya fue guardada con `conn -save` en SQLcl y las variables `DB_PASSWORD`, `DB_TNS_ALIAS` y `TNS_ADMIN` están definidas, basta con indicar el usuario:

```bash
python3 mcp_client.py --sqlcl sql --db-user DEMOMCP
```

El cliente tomará automáticamente `DB_PASSWORD`, `DB_TNS_ALIAS` y `TNS_ADMIN` desde el entorno, y SQLcl resolverá la conexión por su nombre guardado.

### 6.2 Cliente web (`web_client.py`)

**Con credenciales explícitas:**

```bash
python3 web_client.py \
  --sqlcl sql \
  --db-user DEMOMCP \
  --db-password TuContraseña \
  --tns-alias demos_high \
  --wallet-dir /home/opc/wallet \
  --port 5000
```

**Con conexión guardada y variables de entorno** (recomendado):

```bash
python3 web_client.py --sqlcl sql --db-user DEMOMCP --port 5000
```

Luego abre el navegador en: `http://localhost:5000`

### 6.3 Ejecutar el cliente web en background

Para dejar el servidor corriendo en segundo plano y que no se detenga al cerrar la sesión SSH, usa `nohup`. Con las variables de entorno definidas, el comando es mínimo:

```bash
nohup python3 web_client.py \
  --sqlcl sql \
  --db-user DEMOMCP \
  --port 5000 \
  > /home/opc/web_client.log 2>&1 &

# Guardar el PID para poder detenerlo después
echo $! > /home/opc/web_client.pid
echo "Servidor iniciado con PID $(cat /home/opc/web_client.pid)"
```

Para revisar los logs en tiempo real:

```bash
tail -f /home/opc/web_client.log
```

Para detener el servidor:

```bash
kill $(cat /home/opc/web_client.pid)
```

Para verificar que el proceso sigue activo:

```bash
ps -p $(cat /home/opc/web_client.pid)
```

---

## 7. Referencia de variables de entorno

Todas las variables tienen valores por defecto; solo `OCI_COMPARTMENT_OCID` es obligatoria.

| Variable | Obligatoria | Valor por defecto | Descripción |
|---|---|---|---|
| `OCI_COMPARTMENT_OCID` | ✅ Sí | — | OCID del compartimento OCI |
| `OCI_REGION` | No | `us-chicago-1` | Región de OCI Generative AI |
| `OCI_MODEL_ID` | No | `openai.gpt-oss-120b` | ID del modelo de lenguaje |
| `OCI_CONFIG_FILE` | No | `~/.oci/config` | Ruta al archivo de config OCI |
| `OCI_CONFIG_PROFILE` | No | `DEFAULT` | Perfil dentro del config OCI |
| `OCI_API_KEY` | No | `~/.oci/apikeyprivado.pem` | Ruta a la llave privada OCI |
| `OCI_SERVICE_ENDPOINT` | No | Auto-generado desde región | Endpoint del servicio GenAI |
| `DB_PASSWORD` | No | — | Contraseña de BD (alternativa a `--db-password`) |
| `DB_TNS_ALIAS` | No | — | Alias TNS (alternativa a `--tns-alias`) |
| `TNS_ADMIN` | No | — | Directorio del wallet Oracle |
