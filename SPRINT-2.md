BUILDING PHASE
A)SUBSYSTEM NAME:Dispensing of Spices and snacks.

B)FABRICATION PLAN:
1]snacks and masala box:snacks and masala boxs are made hole so that both are passed through container easily.these holes are covered by  2mm foam sheet which are controlled by servomotors for diffrent box at 90*.

2]pipe stand:The pipe stand of 20cmof 4 and 14cm  both are connected to connnected which is of radius 2.5cm. these are fixed to plywood by making hole through it at 2.5 cm radius .

C)INTERACTION ASPECT DETAILS:
 |     |Input unit|Mixing unit|Notification|
 |Energy|NO|No|No|
 |Material|No|Yes|No|
 |Data|Yes|No|NO|
 |Spatial|No|Yes|No|
MATERIAL INTERACTION: There is a interaction of materials with mixing unit as spices and snacks are transferred by dispensing unit to mixing unit.

DATA INTERACTION: There is a data interaction between dispensing and input unit because until and unless user gives commands through potentio meter servos attached to pipes wont move and dispensing dose not occurs.

SPATIAL INTERACTION: WE can see spatial interaction between dispensing unit and mixing unit, as they are connected to each other by the means of pipe.

D)CODE:
#include <Servo.h>

Servo cornservo ;

Servo saltservo ;

Servo chilliservo ;

Servo chatservo ;

int pos = 0;

char c;

int flag1 = 0;

int flag2 = 0;

int flag3 = 0;

int flag4 = 0;

void setup()

{

cornservo.attach(6);

saltservo.attach(7);

chilliservo.attach(8);

chatservo.attach(9);

Serial.begin(9600);

}

void loop()

{

if (Serial.available())

{

c = Serial.read();

Serial.println(c);

if (c == '1')

{

  if (flag1 == 0)

  {

    cornservo.write(180);

    delay(5000);

    cornservo.write(0);

    flag1 = 1;
} }

else if (c == '2')

{

  if (flag2 == 0)

  {

    saltservo.write(180);

    flag2 = 1;

    delay(2000);

    saltservo.write(0);

  }
}

else if (c == '3')

{

  if (flag3 == 0)

  {

    chilliservo.write(180);

    flag3 = 1;

    delay(2000);

    chilliservo.write(0);

  }

}

else if (c == '4')

{

  if (flag4 == 0)

  {

    chatservo.write(180);

    flag4 = 1;

    delay(2000);

    chatservo.write(0);

  }

}

    flag1 = 0;

    flag2 = 0;

    flag3 = 0;

    flag4 = 0;
}
} }

Built SUBSYSTEM PICTURES: