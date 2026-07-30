

# Árbol aleatorio de exploración rápida óptimo (RRT*) para planificación de rutas en espacio 3D para cuadricópteros

El objetivo de nuestro proyecto es implementar el algoritmo de planificación de rutas presentado en el artículo “RRT-based 3D Path Planning for Formation Landing of Quadrotor UAVs” 
y actualizar el algoritmo de planificación de rutas a un algoritmo RRT* optimizado y simular el movimiento del cuadricóptero en Gazebo utilizando ROS 

## Demo de Simulación

![Visualisation](/Results/GAzebo-simulation-without-prunin.gif)


## Autores

- [Arjun Srinivasan](https://github.com/aarjunsrinivasan)
- [Pradeep](https://github.com/Pradeep-Gopal)


## Instalación

Instalación de Mavros

```
sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras
```
Descarga y ejecuta esto -> 
```
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
```
```
./install_geographiclib_datasets.sh
```

Para iniciar la conexión de mavros a px4 
```
roslaunch mavros px4.launch fcu_url:="udp://:14540@192.168.1.36:14557"
```
Para PX4

Descarga y ejecuta este script ->https://raw.githubusercontent.com/PX4/Devguide/v1.8.0/build_scripts/ubuntu_sim_ros_gazebo.sh

```
git clone https://github.com/PX4/Firmware.git
```
Para iniciar PX4->       
```                      
                               cd <Firmware_clone>
				make posix_sitl_default gazebo
				source ~/catkin_ws/devel/setup.bash    // (optional)
				source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/posix_sitl_default
				export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
				export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo
				roslaunch px4 posix_sitl.launch
```

Crea un paquete de ROS y ejecuta este archivo python 
```
python missionfly2.py

```
