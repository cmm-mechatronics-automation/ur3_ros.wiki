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


Gazebo

```
roslaunch ur_gazebo ur3_bringup.launch
roslaunch ur3_moveit_config moveit_planning_execution.launch sim:=true
roslaunch ur3_moveit_config moveit_rviz.launch
```

URSIM

sudo  ./start-ursim UR3



roslaunch ur_robot_driver ur3_bringup.launch robot_ip:=127.0.0.1
roslaunch ur_robot_driver example_rviz.launch

URCap start in teach pendal

rosrun ur_robot_driver test_move





roslaunch ur3_moveit_config moveit_planning_execution.launch 