# Ubuntu 22.04 — ROS 2 Humble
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

## CONTENEDOR: simulación.
```bash
cd /home/user/carpeta_compartida/PX4-Autopilot
make px4_sitl gz_x500
gz service -s /world/default/entity/system/add   --reqtype gz.msgs.EntityPlugin_V   --reptype gz.msgs.Boolean   --timeout 5000   --req 'entity { id: 10 } plugins { filename: "gz-sim-joint-state-publisher-system" name: "gz::sim::systems::JointStatePublisher" }'
```

## Permisos para abrir ventanas gráficas

```bash
xhost +SI:localuser:$(id -un)
```
