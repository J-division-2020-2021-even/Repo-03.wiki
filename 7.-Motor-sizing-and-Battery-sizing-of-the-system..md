# DC MOTOR SIZING

DC motor is used to rotate the wheels

Outer radius of wheel = 3cm

Height if the wheel = 6cm

Inner radius of the wheel = 1.5cm

Height of the wheel = 3cm

Volume of wheel = 3.142 * {(3^2)*6-(1.5^2)*3}
                                = 148.36cm^3

Density of the Rubber = 1.522g/cm^3

Mass of wheel = Volume * Density
                           = 148.36*1.522
                           = 225.80g = 0.22580kg

Volume of gripper = 9 * 8 * 0.75
				=49.2 cm^3

Volume of forearm = 11 * 6 * 1.1
				=72.8 cm^3

Volume of back arm = 12 * 5* 1.91
				 = 93.5 cm^3

Volume of base = 12 * 5 * 1.91= 114.6 cm^3

Density of PLA = 1.24 g/cm^3

Mass of gripper = 49.2 * 1.24
   = 61 g=0.061 kg

Mass of forearm = 72.8 * 1.24
    = 90.27 g=0.09027 kg

Mass of back arm = 93.5 * 1.24
      = 115.94 g=0.11594 kg

Mass of base = 114.6 * 1.24
			= 142.1 g=0.1421 kg

Mass of load = 0.5 kg

Total mass of bot = 1.13511 kg

Acceleration due to gravity = 9.8 m/s^2

Force = Mass*Acceleration
           = (1.13511) *9.8
           = 11.12 N

r = 0.03 m

Torque = Force*Radius
             = 11.12*0.03
            = 0.33Nm = 3.37 kgcm

FOS = 1.5

Required torque = T*FOS
                              = 3.37*1.5
                              = 5.05 kgcm

Thus, we need a DC motor of 15 rpm

# SERVO MOTOR


The servo motor here is used in four places.

1)	It’s used at the gripper to hold the toy box

Length = 9 cm

Breadth = 8 cm

Height = 0.75 cm

Volume = 49.2 cm^3

Density of Polylactic acid material= 1.24 g/cm^3

Mass of parts = 61 g = 0.061 kg

Acceleration due to gravity = 9.8 m/s^2

Force = Mass*Acceleration 
           = 0.561 * 9.8
           = 5.4978 N

l = 0.02 cm

Torque = F*l 
              = 5.49 * 0.02
              = 0.10 Nm = 1.01 kgcm 

FOS = 1.5

Required torque = T*FOS
                              = 1.01*1.5
                              = 1.5 kgcm

Thus, we need a Tower Pro SG90 servo motor.

2)	It’s used between the arm joint (between forearm and back arm) for height adjustment.

Length = 11 cm

Breadth = 6 cm

Height = 1.1 cm

Volume = 72.8 cm^3

Density of Polylactic acid material= 1.24 g/cm^3

Mass of parts = 90.27 g = 0.09027 kg

Acceleration due to gravity = 9.8m/s^2

Force = Mass*Acceleration 
           = 0.65127 * 9.8
           = 6.38 N

l = 0.02 cm

Torque = F*l 
              = 6.38 * 0.02
              = 0.1276Nm = 1.3 kgcm 

FOS = 1.5

Required torque = T*FOS
                              = 1.3*1.5
                              = 1.95 kgcm

Thus, we need a Tower Pro MG90S servo motor.

3)   The two servo motors at the base used for directional movement and rotation operate at same power

Length = 12 cm

Breadth = 7 cm

Height = 1.1 cm

Volume = 93.5cm^3

Density of Polylactic acid material= 1.24 g/cm^3

Mass of parts = 115.95g = 0.11595 kg

Acceleration due to gravity = 9.8 m/s^2

Force = Mass*Acceleration 
           = 0.76722 * 9.8
           = 7.51 N

l = 0.02 cm

Torque = F*l 
              = 7.51 * 0.02
              = 0.1502Nm = 1.53 kgcm 

FOS = 1.5

Required torque = T*FOS
                              = 1.53*1.5
                              = 2.29 kgcm

Thus, we need a Tower Pro SG5010 servo motor.

# POWER CALCULATIONS

|Sl.no|Components|Capacity|Quantity|Total Capacity|
|-----|----------|--------|--------|--------------|
|1|Arduino Uno |5V,100mA|1|100mA|
2|Breadboard|5V,100mA|1|100mA|
3|DC motor|12V,300mA|2|600mA|
4|LED|5V,30mA|1|30mA|
5|PIR sensor|5V,5mA|1|5mA|
6|Buzzer|5V,70mA|1|70mA|
7|Servo motor|5V,650mA|1|650mA|
8|Servo motor MG90S|5V,700mA|1|700mA|
9|Servo motor SG5010|5V,1200mA|2|2400mA|

# TOTAL RATING

FOS = 1.5
|VOLTAGE RATING|CURRENT RATING|CURRENT RATING INCLUDING FOS|
|--------------|--------------|----------------------------|
|5V|3750mA|4950mA|
|12V|600mA|900mA|

Thus we need two Adapters 

1)	 Adapter : 5V,5A

2)	 Adapter : 12V,1A
