Welcome to the ur3_ros wiki!

# install

* [Paquete descripción del robot y simulación en gazebo](https://github.com/ros-industrial/universal_robot):

* [Paquete driver de robot en ROS1](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver)

* [Instrucciones de uso del robot en ROS](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/usage_example.md)


## Usage

Please see this [link](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/usage_example.md) for an example to use ur3 with ROS. 

1. Configuring the robot and PC ip address

```
        Mascara subred: 255.255.255.0

        Puerta de enlace predeterminada: 192.168.56.1

        Robot UR3: 192.168.56.2

        PC       : 192.168.56.200:50002
```

2. Revisar si el puerto está habilitado,

```

$sudo ufw status verbose
# para habilitar el firewall
$sudo ufw enable 
# habilitar puerto 50002
$sudo ufw allow 50002 
# habilitar puerto 50001
$sudo ufw allow 50001 
$sudo ufw status verbose 
    Estado: activo
    Acceso: on (low)
    Predeterminado: deny (entrantes), allow (salientes), disabled (enrutados)
    Perfiles nuevos: skip

    Hasta                      Acción      Desde
    -----                      ------      -----
    50002                      ALLOW IN    Anywhere                  
    50002 (v6)                 ALLOW IN    Anywhere (v6)
```


2. Calibration file

```
  roslaunch ur_calibration calibration_correction.launch robot_ip:=192.168.56.2 target_filename:="${HOME}/my_robot_calibration.yaml"
```

  see the file in config/my_robot_calibration.yaml

3. Launch the  driver and visualize in Rviz

```
$ roslaunch ur_robot_driver ur3_bringup.launch robot_ip:=192.168.56.2 kinematics_config:="${HOME}/my_robot_calibration.yaml"
$ roslaunch ur_robot_driver example_rviz.launch
```



4. Configurar ur3 para usar con Moveit! 

4.1. ver documentación oficial

 [Instrucciones de uso del robot en ROS](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/usage_example.md)

 

https://jaspereb.github.io/UR5_With_ROS_Moveit_Tutorial/

4.2. Ver [this](https://github.com/jcorredorc/ur_haptics_teleop_ros) use moveit con simulador

4.3. ver [this](https://jaspereb.github.io/UR5_With_ROS_Moveit_Tutorial/) configurar controladores del robot real con moveit (antiguo drive de ros)


### Gazebo

```
roslaunch ur_gazebo ur3_bringup.launch
roslaunch ur3_moveit_config moveit_planning_execution.launch sim:=true
roslaunch ur3_moveit_config moveit_rviz.launch
```

### URSIM

```
sudo  ./start-ursim UR3
```

```
roslaunch ur_robot_driver ur3_bringup.launch robot_ip:=127.0.0.1
roslaunch ur_robot_driver example_rviz.launch
```

URCap start in teach pendal (URSim)

#### Python example
```
rosrun ur_robot_driver test_move
```


#### Movit example

```
roslaunch ur3_moveit_config moveit_planning_execution.launch
roslaunch ur3_moveit_config moveit_rviz.launch
```

### Robot real

Configurar Urcap y bajar la velocidad del robot en el teach-pendal


```
roslaunch ur_robot_driver ur3_bringup.launch robot_ip:=192.168.56.2 kinematics_config:="${HOME}/my_robot_calibration.yaml"
[ERROR] [1709916366.652921731]: A controller named 'scaled_pos_joint_traj_controller' was already loaded inside the controller manager
[ERROR] [1709916366.659479775]: Robot control is currently inactive. Starting controllers that claim resources is currently not possible. Not starting controller 'scaled_pos_joint_traj_controller'
[ERROR] [1709916366.659596103]: Could not switch controllers. The hardware interface combination for the requested controllers is unfeasible.
[ERROR] [1709916390.959748865]: Can't accept new action goals. Controller is not running.
```


```
[ INFO] [1710518293.679905407]: Robot requested program
[ INFO] [1710518293.680069397]: Sent program to robot
[ERROR] [1710518310.090223703]: A controller named 'scaled_pos_joint_traj_controller' was already loaded inside the controller manager
[ERROR] [1710518310.095368351]: Robot control is currently inactive. Starting controllers that claim resources is currently not possible. Not starting controller 'scaled_pos_joint_traj_controller'
[ERROR] [1710518310.095443917]: Could not switch controllers. The hardware interface combination for the requested controllers is unfeasible.
[ERROR] [1710518314.379595791]: Can't accept new action goals. Controller is not running.
```

see https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/issues

segun  [https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/issues/326](aquí) se debe revisar el puert0 5001



```
roslaunch ur_robot_driver example_rviz.launch
```
