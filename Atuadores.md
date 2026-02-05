Atuadores são os componentes que se comunicam fisicamente com o mundo real. Diferente dos sensores que captam os sinais físicos, os atuadores atuam no mundo, como um LED, emitindo uma luz, um servo atuando como um braço mecânico, um motor, etc.

### LEDs
Os LEDs podem ser utilizados apenas como atuadores simplesmente digitais ( LOW - HIGH ), mas também é possível modular seu sinal para obter intensidades diferentes da luz emitida, através de PWM. O LED RGB é capaz de emitir uma infinidade de cores, modulando seus três LEDs internos com PWM para atingir intensidades específicas de vermelho, verde e azul, formando, assim a cor desejada.

![[Pasted image 20260205104331.png | center]]

```cpp
#define R_PIN 22
#define G_PIN 21
#define B_PIN 19

typedef struct {
  int red;
  int green;
  int blue;
} RGB_T;

RGB_T colourArray[] = {
  {255, 0, 0},
  {0, 255, 0},    
  {0, 0, 255},    
  {255, 255, 0},  
  {0, 255, 255},  
  {255, 0, 255},  
  {255, 255, 255},
  {255, 127, 0}
};

void sendHue(RGB_T hue) {
  analogWrite(R_PIN, hue.red);
  analogWrite(G_PIN, hue.green);
  analogWrite(B_PIN, hue.blue);
}

void setup() {
  Serial.begin(115200);
}

void loop() {
  for (int i = 0; i < 8; i++) {
    Serial.print("Enviando a cor: R = ");
    Serial.print(colourArray[i].red);
    Serial.print("; G = ");
    Serial.print(colourArray[i].green);
    Serial.print("; B = ");
    Serial.println(colourArray[i].blue);

    sendHue(colourArray[i]);
    delay(2550);
  }
}
```

O exemplo de código acima é uma simplificação de como as telas e displays modernos funcionam, cada pixel é tratado como um "LED" e tem sua intensidade RGB enviada via o protocolo de comunicação que utiliza, o mais comum é o I2C, que veremos abaixo.

## Display OLED com I2C

Como um display pode possuir milhares, até mesmo centenas de milhares de pixels, é impossível controlar cada um via GPIO. O que possibilita a interação do MCU com o display é um controlador de pixels interno, próprio, que controla todos os pixels da tela, facilitando a interação entre microcontrolador e display. 

O microcontrolador não envia imagens prontas para o controlador do display, ao invés disso, ele envia comandos (mover cursor, desenhar pixels entre x1-x2, y1-y2, etc) e dados (Strings). O resto é feito pelo controlador do display. 

Link das bibliotecas:
- [Adafruit_GFX](https://github.com/adafruit/Adafruit-GFX-Library)
- [Adafruit_SSD1306](https://github.com/adafruit/Adafruit_SSD1306)

![[Pasted image 20260205110818.png | center]]
```cpp
#include <Adafruit_SSD1306.h>
#include <Adafruit_GFX.h>
#include <Wire.h>

const int width = 128;
const int height = 64;

// Scren width, Screen height, i2c wiring, reset GPIO
Adafruit_SSD1306 display(width, height, &Wire, -1);

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial.println("Initilizing display");

  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("Failed to initialize display!");
    for(;;);
  }
  Serial.print("Display initialized sucessfully");
}

void loop() {
  // Limpa o display antes de enviar os dados para o
  display.clearDisplay();
  // Acesso low-level ao display fornecido pela biblioteca GFX
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(2,2);

  // Escrevendo dado para RAM
  display.print(F("Hello World!"));

  // Eviando os dados escritos na RAM ( buffer ) para o display
  display.display();
  delay(10); // this speeds up the simulation
}
```

## Buzzer

O buzzer é um atuador que utiliza de um cristal piezoelétrico para simular ondas sonoras, através da sua vibração - causada pela modulação da tensão fornecida - que causa variações de pressão.

Essa variação de tensão é feita utilizando o PWM, modulando o sinal em x frequência com um duty cycle médio de 50%, para conseguir uma nota estável.

![[Pasted image 20260205135343.png | center]]
```cpp
const int buzzerPin = 12;

typedef struct {
  String note;
  int freq;
} Note;

typedef struct {
  Note note;
  int duration;
} Melody;

Note notes[] = {
  {"F#4", 370},
  {"G4", 392},
  {"B4", 494},
  {"C5", 523},
  {"D5", 587},
  {"A4", 440}
};

Melody melodies[] = {
  {notes[1], 250}, {notes[5], 250}, {notes[2], 250}, {notes[3], 250},
  {notes[4], 500}, {notes[3], 250}, {notes[2], 500}, {notes[5], 250},
  {notes[1], 500}, {notes[2], 250}, {notes[5], 500},  {notes[1], 250},
  {notes[0], 500}, {notes[1], 500}
};

void playBuzzer(int freq, int duration) {
  tone(buzzerPin, freq, duration);
  noTone(buzzerPin);
  delay(50);
}

void setup() {
  Serial.begin(115200);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  for(int i = 0; i < 15; i++) {
    Serial.print("Tocando nota ");
    Serial.println(melodies[i].note.note);
    playBuzzer(melodies[i].note.freq, melodies[i].duration);
  }
  
  delay(10); // this speeds up the simulation
}
```

## Servo Motor

Um braço mecânico controlado por um motor DC, o ângulo de rotação é determinado pelo período do pulso elétrico enviado para o servo.

![[Pasted image 20260205143007.png | center]]
```cpp
#include <ESP32Servo.h>

const int servoPin = 12;

Servo servo;

void setup() {
  Serial.begin(115200);
  ESP32PWM::allocateTimer(0);

  servo.setPeriodHertz(50);
  servo.attach(servoPin, 500, 2500);
}

void loop() {
  Serial.println("Movendo para 0 graus...");
  servo.write(0);
  delay(1000);

  Serial.println("Movendo para 90 graus...");
  servo.write(90);
  delay(1000);
}
```

## Relé

É utilizado para possibilitar o controle de componentes que demanda uma alta potência elétrica sem danificar o microcontrolador. Possui uma porta comum, uma porta NO (normalmente aberta) e uma NC (normalmente fechada). Quando o microcontrolador envia um pulso fraco para o relé, a porta comum se conecta à porta NO e desconecta da NC, fechando o circuito e ligando o circuito de alta potência de forma segura.  Ele é ligado quando o MCU envia um pulso LOW. 

![[Pasted image 20260205145333.png | center]]
```cpp
const int relayPin = 15;

void setup() {
	Serial.begin(115200);
	pinMode(relayPin, OUTUPUT);
}

void loop() {
	Serial.println("Turning on LED");
	digitalWrite(relayPin, LOW);
	
	Serial.println("Turning off LED");
	digitalWrite(relayPin, HIGH);
	
	delay(500);
}
```
