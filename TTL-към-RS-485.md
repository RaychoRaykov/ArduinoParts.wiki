Имаме следният модул за връзка към RS-485

![](https://github.com/RaychoRaykov/ArduinoParts/blob/main/TTL%20to%20RS-485/TTL%20to%20RS485%20Module.png)

Описание на изводите:
```
GND - маса за захранването на модула
VCC - +5V захранване на модула
A, B - сигналните линии на RS485

DI - към TX UART извода
DE - към цифров извод на ардуино
RE - към цифров същия извод на ардуино
RO - към RX UART извода

```

Свързването трябва да става по следния начин:

![](https://github.com/RaychoRaykov/ArduinoParts/blob/main/TTL%20to%20RS-485/Connect%20to%20TTL%20to%20RS485%20Module.jpg)

Цифровият извод служи за избор дали модула ще изпраща или ще получава данни. Когато е в 1 - изпращане, когато е в 0 - приемане.

```C
const int EnTxPin =  2;  // HIGH:TX y LOW:RX
void setup() 
{ 
  Serial.begin ( 9600 );
  Serial.setTimeout ( 100 );
  pinMode ( EnTxPin, OUTPUT );
} 
 
void loop() 
{ 
  digitalWrite ( EnTxPin, HIGH ); // Преминаване в лежим изпращане
  Serial.print ( "152" ); // Изпращане на данни
  delay(50); // Забавяне
  digitalWrite ( EnTxPin, LOW ); // Преминаване в лежим получаване
  int value = Serial.parseInt(); // Прочитане на цяло число изпратено като текст
} 
```

Допълнително описание:
1. [Първо описание](https://naylampmechatronics.com/blog/37_comunicacion-rs485-con-arduino.html)