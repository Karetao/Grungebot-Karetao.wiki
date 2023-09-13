To add the line sensor we need to tap into power - the ground (-) and 5V (+) lines. 
The signal is connected to pin14 (4th one along from the end).

Code:
<br>In the *settings.cpp* file we create a variable<br>
`//LineSensor`
`int lineSensorPin =  9;`
<br>And lower in the void setup() area we say what pin we are connecting to for getting the signal back<br> 
`//LineSensor`
`pinMode(lineSensorPin,INPUT);`


![GrungeBot-BasicLayout-1 1 (2)](https://github.com/Karetao/Grungebot-Karetao/assets/8771603/395ba478-c55d-441d-b9dd-405ed690340d)
