# Ubuntu 22.04 — ROS 2 Humble

Ejecuta los siguientes comandos desde la carpeta `dhot-rpm-control-humble-docker`.
El proyecto Compose conserva el nombre `ubuntu22` aunque renombres la carpeta.

**Criterio de diseño: se mantienen los tres comandos habituales de los apartados
1, 2 y 3, sin preparativos adicionales en la terminal.** El primero construye y
arranca el contenedor; el segundo lo arranca cuando esté parado; el tercero abre
una terminal. La detección gráfica y los permisos se configuran automáticamente
dentro del contenedor. No se requieren export de GPU o GID, archivos auxiliares
ni instalar dependencias manualmente.

En otro equipo necesitas Linux con Docker y Compose disponibles, acceso a Docker
sin `sudo`, conexión a Internet para construir y esta carpeta con el repositorio
`carpeta_compartida/PX4-Autopilot` completo. Las ventanas gráficas necesitan además
una sesión X11 o XWayland con acceso autorizado desde el contenedor.

## 1. Construir y crear el contenedor por primera vez

```bash
HOST_UID=$(id -u) HOST_GID=$(id -g) docker compose up -d --build
```

## 2. Arrancar el contenedor

```bash
docker start ubuntu22_humble
```

## 3. Abrir una terminal

```bash
docker exec -it ubuntu22_humble bash
```

## 4. Parar el contenedor

```bash
docker stop ubuntu22_humble
```

## Permisos para abrir ventanas gráficas

Si no tienes permisos para abrir ventanas gráficas desde el contenedor, ejecuta
este comando en una terminal del **host**, fuera del contenedor, y vuelve a abrir
la aplicación gráfica:

```bash
xhost +SI:localuser:$(id -un)
```

## Dependencias de PX4 y Python incluidas en la imagen

El Dockerfile copia solamente `Tools/setup/ubuntu.sh` y
`Tools/setup/requirements.txt` desde el repositorio local
`carpeta_compartida/PX4-Autopilot` y ejecuta el instalador con `--no-nuttx`.
El volumen no necesita estar montado durante la construcción. No se clona otro
repositorio ni se cambia la rama o el código fuente de PX4.

El `requirements.txt` actual ya incluye `kconfiglib`, `jinja2`, `pyros-genmsg`
y `jsonschema`: las cuatro se instalan juntas con las demás dependencias de PX4,
sin repetir comandos de instalación. `PIP_NO_CACHE_DIR=1` equivale a pasar
`--no-cache-dir` al pip que ejecuta el script original.

El instalador se ejecuta como `user` y usa `sudo` para los paquetes del sistema.
En Ubuntu 22.04 instala los paquetes Python con `--user` en `/home/user/.local`, que forma
parte de la imagen y queda fuera del volumen compartido. Se incluye
`/home/user/.local/bin` en el `PATH` para sus ejecutables. Se mantienen los
argumentos existentes de UID/GID y la configuración de ROS 2 y Compose.

La capa de dependencias de PX4 copia solo esos dos archivos; los cambios en
el resto del código de PX4 no invalidan su caché.
Los archivos proceden de la revisión local; las versiones de paquetes siguen
las restricciones de `requirements.txt` y los repositorios APT, sin un bloqueo
adicional de versiones.

## Reconstruir y recrear tras revisar los cambios

El mismo comando del apartado 1 reconstruye la imagen y recrea el contenedor
cuando cambia la imagen o la configuración. No necesitas comandos separados
para construir y recrear.

La recreación sustituye el contenedor `ubuntu22_humble` y conserva los datos
persistentes de `./carpeta_compartida`, incluido PX4, mediante el mismo montaje
del host. Los archivos guardados fuera de los montajes pertenecen al contenedor
anterior y no se trasladan automáticamente. Estos comandos no eliminan
volúmenes ni imágenes.

## Comprobaciones opcionales de la instalación

Estos comandos son de diagnóstico; no son pasos necesarios para construir o
usar el contenedor. Se ejecutan como el usuario habitual del servicio:

```bash
docker compose exec ubuntu22 id
docker compose exec ubuntu22 python3 -c 'import kconfiglib, jinja2, genmsg, jsonschema; from importlib.metadata import version; print({p: version(p) for p in ("kconfiglib", "jinja2", "pyros-genmsg", "jsonschema")})'
docker compose exec ubuntu22 python3 -m pip check
docker compose exec ubuntu22 dpkg-query -W gz-harmonic build-essential ninja-build ccache
docker compose exec ubuntu22 gz sim --versions
```

Para verificar también todas las versiones requeridas por el instalador de PX4:

```bash
docker compose exec -T ubuntu22 python3 - <<'PY'
from importlib.metadata import version
from pathlib import Path
from packaging.requirements import Requirement

requirements = Path("PX4-Autopilot/Tools/setup/requirements.txt")
for line in requirements.read_text().splitlines():
    line = line.strip()
    if not line or line.startswith("#"):
        continue
    requirement = Requirement(line)
    if requirement.marker and not requirement.marker.evaluate():
        continue
    installed = version(requirement.name)
    if not requirement.specifier.contains(installed, prereleases=True):
        raise SystemExit(f"Versión incompatible: {requirement}, instalada: {installed}")
    print(f"OK: {requirement.name} {installed}")
PY
```

## Recursos y fluidez de Gazebo

El contenedor puede usar todos los núcleos y la RAM que tenga disponible el
host: no se fijan cuotas de CPU, afinidad a núcleos ni un límite de memoria.
`SIM_CPU_SHARES` vale 4096 por defecto (frente a 1024 de Docker), aumentando el
peso relativo del contenedor cuando compite por CPU. No reserva núcleos ni
acelera por sí solo un proceso que ya dispone de CPU libre.

La memoria compartida `/dev/shm` pasa del límite habitual de 64 MiB a un máximo
configurable con `SIM_SHM_SIZE` (2 GiB por defecto). Ese máximo no se reserva ni
se consume al arrancar: se utiliza bajo demanda.

Se elimina el renderizado por CPU forzado: `LIBGL_ALWAYS_SOFTWARE` pasa a `0`.
La imagen ya incluye los controladores Mesa instalados por las dependencias de
ROS/Gazebo. El contenedor comparte la interfaz estándar `/dev/dri` de Linux y
el controlador gráfico elige los dispositivos disponibles. No se fija una
GPU, fabricante, identificador PCI, número de núcleos ni cantidad de RAM.
Al arrancar, el entrypoint de Compose inspecciona los dispositivos DRM, crea
dentro del contenedor los grupos que falten y añade el usuario a esos grupos.
Después carga el entrypoint de ROS con ese usuario. Las terminales abiertas
mediante `docker exec` reciben los grupos detectados; no hay que exportar GID
en el host. El permiso de dispositivos se limita a la clase DRM de Linux.

Si el host no tiene `/dev/dri`, Docker crea el directorio de montaje vacío y el
contenedor arranca sin GPU; Mesa puede usar renderizado por CPU. Los controladores
propietarios pueden necesitar además su integración con Docker en el host para
ofrecer aceleración gráfica.

Los cambios se aplican repitiendo el primer comando habitual del apartado 1.
`docker start` reutiliza la configuración del contenedor creado anteriormente.
Conserva las instalaciones manuales que aún no estén incorporadas a la imagen,
porque al recrear se sustituye el sistema de archivos del contenedor.

Para comprobar el renderizador tras iniciar Gazebo, dentro del contenedor:

```bash
grep -E 'GL_VENDOR|GL_RENDERER|Device Name' ~/.gz/rendering/ogre2.log
df -h /dev/shm
```

`llvmpipe` o `softpipe` indican renderizado por CPU. El nombre de una GPU
identifica el dispositivo que está usando el motor gráfico. La prioridad de
CPU y la memoria compartida ayudan bajo carga; la mejora principal respecto
a la configuración anterior es permitir el renderizado acelerado.

Referencias: [recursos de Docker](https://docs.docker.com/engine/containers/resource_constraints)
y [selección de renderizado de Mesa](https://docs.mesa3d.org/envvars.html).
