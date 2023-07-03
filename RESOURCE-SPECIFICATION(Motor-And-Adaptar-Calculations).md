# Autometic Dispensing Machine
## Material Used : Steel Rod
## Chocalate used : Dairy milk
* legth  : 15 cm
* width  : 0.3 cm
* radius : 0.16 cm

## Density of steel rod : 7850 kg/m^3
   Density: 7.85g/cm^3

## Volume of rod : pi * r^2*h
 Volume=3.142*(0.16)*15 
 *  =1.20cm^3

## Mass of steel rod=Volume of rod*Density of rod
 * mass=1.20*7.85
 *    =9.47g

## Mass of one chocolate
### weight of one chocolate=13.25g
 mass=weight/9.8
 *    =13.25/9.8
 *    =1.345g

## Mass of 12 chocolate
 * mass=mass of one chocolate*12
 * =1.345*12
 * =16.14g

## Total mass=mass of steel rod + mass of chocolate
 * =9.47+16.14
 * =25.611g
 * =0.025kg

## Force=Coefficient of friction *(mass of rod+mass of chocolate)
 * =0.4*(0.025)*9.8
 * =0.098
 * =09.8 N

## Torque=Force * radius * factor of safety
 * =09.8*(0.016)*1.5
 * =0.2352N/m
 * =2.35kg/cm

## Motor Sizing
### Servo motor TowerPRO SG90
## Power Calculation
 * Arduino=1
 * Servo motor=4
 * IR sensor=1
 * Power=1 * 400mA + 240mA * 4 + 20 mA * 1
 * =1389
 *  =1380*factor of safety
 * =2070mA

* Same amount of power is required for all 4 motors 
Motor 1 = Motor 2 = Motor 3 = Motor 4





