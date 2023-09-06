To add the line sensor we need to tap into power - the ground (-) and 5V (+) lines. 
The signal is connected to pin14 (4th one along from the end).

In the code:
settings.cpp file we create a variable
`//LineSensor`
`int lineSensorPin =  9;`
And lower in the void setup() area we say what pin we are connecting to for getting the signal back   
`//LineSensor`
`pinMode(lineSensorPin,INPUT);`


![image](https://github.com/Karetao/Grungebot-Karetao/assets/8771603/0eeba3bb-c3d7-48b7-a31c-10fbb9f5825b)
