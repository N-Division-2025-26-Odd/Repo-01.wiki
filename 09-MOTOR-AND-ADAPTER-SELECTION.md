# 9.1 MOTOR SIZING CALCULATIONS
## DRIVE MOTOR CALCULATIONS (BO MOTOR):
 1. Mass of the Head = 78.8 gms
1.  Mass of the Body = 112.3 gms
1.  Mass of the Tail = 10.6 gms
1.  Mass of the Leg Linkages (4 legs) = 110.2 gms
1.  Mass of the Nuts & Bolts = 2.2 gms
1.  Total Mass (M) = 314.1 gms
1.  Total Force(F) = 14.1*10 = 31411
1.  Coefficient of friction between legs and surface (u) = 0.4
1.  The net horizontal force = 0.4 *3141 = 1256.4
1.  REQUIRED TORQUE = 0.63 kg-cm
1.  TOTAL TORQUE (INCLUDING F.O.S = 1.5) = .63 \times 1.5 = 0.945 \text{ kg-cm}$
1.  THEREFORE: The motor selected is 1 unit of 60 RPM BO Motor, which produces a torque of          1.5kg-cm to 2.5kg-cm at 12V, sufficient to drive the entire weight.
## HEAD MOVEMENT CALCULATIONS (SERVO MOTOR):
1. TOTAL MASS TO BE LIFTED (HEAD) = 78.8 gms
1.  TOTAL FORCE = 78.8*10 = 788
1. Torque = 0.04 N-m
1. THEREFORE: The motor selected is a 9g Servo Motor, which can produce a torque of 6kg-cm and has a current rating of 650mA.


# 9.2 ADAPTER CALCULATIONS
## ADAPTER SELECTION:
1. Input Voltage Requirement = 12V (Direct for BO Motor, stepped down via Buck Converter   for                Servo/Sensor)
1. Current Consumption Analysis:
* 1 x BO Motor (Stall Current): approx 0.6 A
* 1 x Servo Motor (Peak Current): approx 0.5A
* Ultrasonic Sensor & Logic:approx 0.1A
3. Total Peak Current = 0.6 + 0.5 + 0.1 = 1.2A
4. Selection: Based on the power value calculations, a 12V - 2A Adapter is suitable to run the motors and logic components with a safe current margin.













