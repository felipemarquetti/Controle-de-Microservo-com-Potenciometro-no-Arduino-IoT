# Controle de Microservo com Potenciômetro no Arduino IoT

<img width="1920" height="814" alt="Circuito_microservo_potenciometro (1)" src="https://github.com/user-attachments/assets/8c6b737b-569f-488b-aa14-e7a899f11028" />

O circuito utiliza um potenciômetro para controlar a posição de um microservo. Ao girar o potenciômetro, o Arduino lê o valor analógico e o converte em um ângulo, fazendo com que o microservo se mova de acordo com a posição do potenciômetro.

```cop
// C++ code //
#include <Servo.h>

Servo servoMotor;

int potenciometro = A0; 

int valorLido; 
int angulo; 

void setup() {

    servoMotor.attach(9); 

}

void loop() {

    valorLido = analogRead(potenciometro); 
    angulo = map(valorLido, 0, 1023, 0, 180); 
    servoMotor.write(angulo);

    delay(15); 
}
```

https://www.tinkercad.com/things/0xOkR1tLD2Q-circuitomicroservopotenciometro/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&amp;sharecode=AinQyZJNpT4hPy4OhScfLsVXRy7bddnZCv-6iBlmq4g
