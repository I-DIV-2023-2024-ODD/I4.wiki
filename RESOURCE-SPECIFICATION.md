# ACTUATOR SELECTION:

## CALCULATION OF MODEL:
Calculation of Masses :

Radius = 0.2m

Mass of Acrylic sheet (m1):
Density*Volume=0.0018*0.006016
Mass of acrylic sheet = 0.0001099 kg

Mass of Dc motor(m2):
m2=0.25*2=0.5 kg

Mass of Gear's(m3):
m3=0.05*2=0.1kg

Mass of Paper Roll(m4):
m4=0.3kg

Mass of roller(m5):
m5=Density*volume
m5=0.0015*25.13=0.37 kg


### Volume calculation:

Volume of acrylic sheet :
l*b*h=0.47*0.32*0.004
=0.006016 

Volume of roller :
V=3.142*r*r*h
V=3.142*2*2*2
V= 25.13

Total mass=m1+m2+m3+m4+m5
M=0.0001099+0.5+0.1+0.3+0.37
M=0.62 kg

Horizontal Force:
F=μ*m*g
F=μ*m   
F=0.6*0.62
F=0.372

## TORQUE CALCULATION:

Now for Torque:
T=F*r
T=0.372*23.16
T=8.6
Torque is 8.6.

Therefore the required RPM of the motor is 3.5
The motor selected is Dc  motor.
The Safety Factor = 1.5
Torque*Safety factor=8.6*1.5=12.9

## ADAPTER SELECTION :
The adapter is selected on the basis of the following factors :

The Voltage Through the Arduino is 5v.
Current through the Dc Motor motor(2) =240mA * 2 = 480 mA

Power = Current * Voltage
Power = 480*5*10^-3
Power = 2.4 Watt

Therefore the adapter selected is 12 Volts.







