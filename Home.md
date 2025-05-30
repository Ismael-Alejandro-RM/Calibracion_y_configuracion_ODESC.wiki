
REFERENCE	
https://docs.odriverobotics.com/v/latest/guides/odrivetool-setup.html

ODESC V4.2 Versión del firmware 3.6 [ODRIVE S1]


------------------------------------------
Configuración de la fuente de alimentación
------------------------------------------

________
Batería
¯¯¯¯¯¯¯¯
# Voltage Limits
bat_n_cells = ??? # number of cells in series
odrv0.config.dc_bus_undervoltage_trip_level = 3.3 * 4 bat_n_cells
odrv0.config.dc_bus_overvoltage_trip_level = 4.25 * 4 bat_n_cells

# Current Limits
odrv0.config.dc_max_positive_current = 125 ??? # max battery discharge current
odrv0.config.dc_max_negative_current = -5 ??? # max battery charging current


--------------------
Motor Configuration
--------------------

odrv0.axis0.motor.config.motor_type = 0 equivale a MotorType.HIGH_CURRENT [MOTOR_TYPE_HIGH_CURRENT]
odrv0.axis0.motor.config.pole_pairs = 15

#alimentar el motor con 1 volts 

odrv0.axis0.motor.config.torque_constant = 8.27/39 
odrv0.axis0.motor.config.calibration_current = 0.5

# odrv0.axis0.motor.config.resistance_calib_max_voltage = 4 # por default
#odrv0.axis0.motor.config.resistance_calib_max_voltage no se modifico

odrv0.axis0.config.calibration_lockin.current = 0.12
odrv0.axis0.requested_state = 4 porque equivale a AxisState.MOTOR_CALIBRATION

El motor debe emitir un silbido

odrv0.save_configuration()

odrv0.brake_resistor_armed debe cambiar a True

odrv0.vbus_voltage medir voltaje

dump_errors(odrv0)odrv0.config.brake_resistance me da 0.46999

odrv0.axis0.motor.config.phase_resistance me da 0.7146 con 4

odrv0.axis0.motor.config.phase_inductance me da 0.00068

#Setting the Limits

odrv0.axis0.motor.config.current_lim = 5


odrv0.axis0.controller.config.vel_limit = 7 valor por default 2

-------------------------
#Encoder Configuration
------------------------

odrv0.axis0.encoder.config.mode = ENCODER_MODE_HALL
odrv0.axis0.encoder.config.cpr = 90
odrv0.axis0.encoder.config.bandwidth = 100
odrv0.axis0.encoder.config.calib_scan_distance = 150

odrv0.axis0.encoder.count_in_cpr debe estar en 1

odrv0.axis0.requested_state = AXIS_STATE_FULL_CALIBRATION_SEQUENCE



odrv0.axis0.config.startup_closed_loop_control = True


odrv0.axis0.requested_state = AXIS_STATE_MOTOR_CALIBRATION
odrv0.axis0.motor
odrv0.axis0.motor.config.pre_calibrated = True

odrv0.axis0.requested_state = AXIS_STATE_ENCODER_OFFSET_CALIBRATION

#el motor girara en dos direcciones

odrv0.axis0.encoder

odrv0.axis0.encoder.config.pre_calibrated = True

odrv0.axis0.requested_state = AXIS_STATE_CLOSED_LOOP_CONTROL

odrv0.save_configuration()

odrv0.reboot()

HASTA AQUÍ TERMINA LA CALIBRACIÓN
%--------------------------------------------------------------------------------

odrv0.axis0.motor.config.calibration_current = 5


%Para un control de velocidad
--------------------------------------------------------------------------
odrv0.axis0.controller.config.control_mode = CONTROL_MODE_VELOCITY_CONTROL

odrv0.axis0.controller.config.vel_gain = 0.02 * odrv0.axis0.motor.config.torque_constant * odrv0.axis0.encoder.config.cpr

odrv0.axis0.controller.config.vel_integrator_gain = 0.1 * odrv0.axis0.motor.config.torque_constant * odrv0.axis0.encoder.config.cpr

2 vueltas por segundo
odrv0.axis0.controller.input_vel = 2

odrv0.axis0.requested_state = AXIS_STATE_IDLE




odrv0.config.gpio1_pwm_mapping.min = -2
odrv0.config.gpio1_pwm_mapping.max = 2


odrv0.axis0.controller.config.control_mode = CONTROL_MODE_POSITION_CONTROL
odrv0.config.gpio1_pwm_mapping.endpoint = odrv0.axis0.controller._input_pos_property



odrv0.axis0.controller.config.control_mode = CONTROL_MODE_VELOCITY_CONTROL
odrv0.config.gpio1_pwm_mapping.endpoint = odrv0.axis0.controller._input_vel_property


odrv0.axis0.controller.config.control_mode = CONTROL_MODE_TORQUE_CONTROL
odrv0.config.gpio1_pwm_mapping.endpoint = odrv0.axis0.controller._input_torque_property


N es el numero de GPIO
odrv0.config.gpioN_pwm_mapping.endpoint = None



odrv0.axis0.clear_errors()

odrv0.erase_configuration()


Entiendo que da el estado de los sensores de efecto Hall, recordando que viene de las combinaciones posibles entre los 3 canales 
odrv0.axis0.encoder.hall_state

odrv0.axis0.encoder.vel_estimate



In [70]: odrv0.axis0.encoder.pos_estimate
Out[70]: 1.1998131275177002


rueda izquierda 0x208033995031 su direccion esta invertida
rueda   derecha 0x354C376F3033 su posicion estimada mostrada en el topico esta en la direccion correcta

rosrun ros_odrive ros_odrive _od_sn:="0x208033995031"
rosrun ros_odrive ros_odrive _od_sn:="0x208033995031" _od_cfg:="~/catkin_ws/src/ros_odrive/cfg/odrive_wheel.json

rosrun ros_odrive ros_odrive _od_sn:="0x354C376F3033"
rosrun ros_odrive ros_odrive _od_sn:="0x354C376F3033" _od_cfg:="~/catkin_ws/src/ros_odrive/cfg/odrive_wheel.json


ros2 run ros_odrive odrive _od_sn:="0x354C376F3033" _od_cfg:="~/ros2_ws/src/ros_odrive/cfg/odrive_wheel.json



rostopic pub /ros_odrive/odrive_ctrl_0x354C376F3033 ros_odrive/odrive_ctrl "{target: 0, command: 6, axis: 0, fval: 1.0, fval2: 0.0}" 
publishing and latching message. Press ctrl-C to terminate
^Cmk3-pc@mk3:~rostopic echo /ros_odrive/odrive_msg_0x354C376F3033
target: 0
vbus: 11.1221923828125
error0: 0
state0: 8
vel0: 0.0
pos0: 78.54981994628906
curr0B: -0.4659632444381714
curr0C: 0.1599963903427124
temp0: 28.55264663696289
error1: 0
state1: 1
vel1: 0.0
pos1: 0.0
curr1B: 1.4751005172729492
curr1C: 0.5885524749755859
temp1: 26.386423110961914
---

dump_errors(odrv0)

