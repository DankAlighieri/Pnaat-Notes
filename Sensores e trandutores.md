
## Transdutores

Transdutores são comumente conhecidos como sensores. Capazes de captar informações do mundo físico e convertê-las para informações digitais, através de sinais elétricos, frequentemente sendo níveis de tensão.  O ESP32 acaba não sendo um bom MCU para projetos que necessitam de muitos sensores onde é preciso utilizar canais ADC, pois, apesar de ter uma quantidade boa de *bits* de resolução (12 bits -> 4096 steps), ao habilitar o seu módulo de WiFi, apenas o canal ADC1 é utilizável. Além disso, a sua curva de tensão não é completamente linear, como pode ser visto no gráfico abaixo, causando imprecisão nos extremos da tensão. Além, disso ele possui um noise elétrico razoável, acarretando em ainda mais imprecisão.

![[Pasted image 20260205100552.png | center]]

![[Pasted image 20260205100859.png]]

### NTC (Termistor)
Negative temperature coefficient é um tipo especial de resistor que possui uma resistência variável com depedência exclusiva da temperatura(Quanto mais quente, menor a resistência), servindo como um ótimo termômetro.

```python
from machine import Pin, ADC
from math import log
import time

adc_pin = ADC(Pin(34))
adc_pin.atten(ADC.ATTN_11DB)

R_Divisor = 10000
R_Nominal = 10000
fatorB = 3950
tempNominal = 298.15

while True:
    valor = adc_pin.read()
    tensao = (valor/4095)*3.3
    # divisor de tensao p encontrar resistencia ntc  
    if tensao == 3.3:
        resNtc = 0.00001
    else:
        resNtc = (R_Divisor * tensao) / (3.3 - tensao)
    # Aplica a Equação do Fator Beta para calcular a temperatura em Kelvin
    # Fórmula: 1/T = 1/T₀ + (1/β) * ln(R/R₀)
    # Reorganizando: T = 1 / ( (1/T₀) + (1/β) * ln(R/R₀) )
    temp_kelvin = 1 / ( (1 / tempNominal) + (1 / fatorB) * log(resNtc / R_Nominal) )
    temp_celsius = temp_kelvin - 273.15

    print(f"Valor ADC: {valor} | Tensao: {tensao} | Res NTC: {resNtc} | Temp : {temp_celsius}")

    time.sleep(0.5)
```

### LDR

```python
from machine import ADC, Pin
import time

ldrPin = ADC(Pin(34))
ldrPin.atten(ADC.ATTN_11DB)

# Para a maioria das aplicações reais, não é necessário calcular o valor lux real,
# apenas detectar variações na iluminação do ambiente.
while True:
    # Ler valores
    valorBruto = ldrPin.read()
    percentualLuz = (valorBruto / 4095) * 100
    
    # Verificar variação de iluminação
    print(f"Valor: {percentualLuz}")
    
    if percentualLuz > 60:
        print("escuro")
    else:
        print("claro")
        
    time.sleep(1)
```
![[Pasted image 20260130111312.png | center]]

### Sensor ultrassônico

Envia um pulso ultrassônico e aguarda o retorno. A distância entre o sensor e o objeto é medida utilizando o tempo de deslocamento. É possível utilizar a função nativa do arduino pulseIn() para calcular a duração do pulso, ou construir sua própria rotina para calcular esse tempo.

![[Pasted image 20260204140517.png | center]]
```cpp
const int triggerPin = 12;
const int echoPin = 14;

void setup() {
  Serial.begin(115200);
  pinMode(triggerPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.println("Sensor ultrassonico inicializado!");
}

void loop() {
  /*
    1. Enviar um pulso de 10us pelo trigger
    2. Aguardar o echo começar a receber o retorno e marcar o tempo de inicio
    3. Aguardar finalizar o retorno e marcar o tempo de termino
    4. Efetuar o calculo
  */

  digitalWrite(triggerPin, LOW);
  delayMicroseconds(2);
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);

  /*
  unsigned long timeout_start = micros();
  // Aguardando inicio da leitura
  while (!digitalRead(echoPin)) {
    // se nao iniciar em ate 10ms, o programa eh reinicializado
    if ((micros() - timeout_start) > 10000) break;
  }

  // Leitura iniciou
  if (digitalRead(echoPin)) {
    //  Marca inicio da leitura
    timeout_start = micros();

    // Aguarda leitura finalizar
    while(digitalRead(echoPin)) {
      // Objeto muito distante
      if ((micros() - timeout_start) > 23200) break;
    }

    unsigned long timeout_finish = micros() - timeout_start;
  */
	
  // Retorna 0 se o pulso extrapolar o tempo maximo
  unsigned long timeout_finish = pulseIn(echoPin, HIGH);

  if (!timeout_finish) return;

  float distance = (timeout_finish * 0.0343) / 2;
  Serial.print("Distancia: ");
  Serial.print(distance);
  Serial.print("cm\n");

  delay(10); // this speeds up the simulation
}
```

### Sensor DHT22 (Umidade e temperatura)

O sensor DHT22 não é um sensor puro, ele é formado por dois sensores, um de umidade e temperatura e um chip que realiza os cálculos de connversão Analógico-Digital. O sensor de temperatura é um sensor um NTC e o de umidade é um sensor capacitivo, onde seu material semicondutor é capaz de absorver a umidade do ar. Como o próprio sensor realiza os cálculos internamente, nós precisamos lidar apenas com os dados digitais que ele nos entrega, já processados.

Possui apenas um fio de comunicação:
1. MCU puxa o sinal para LOW para inciar a conversa;
2. Sensor recebe o sinal e puxa para LOW e depois para HIGH para indicar que irá enviar os dados;
3. Envia um pacote de 40 bits, onde um pulso curto é LOW e um longo é HIGH.
4. O pacote é formado por:
	1. 16 bits para a umidade relativa;
	2. 16 bits para a temperatura;
	3. 8 bits de cecksum.
![[Pasted image 20260204144730.png | center]]

O código arduino é relativamente fácil de ser implementado, porém utiliza uma biblioteca externa para abstrair a comunicação *single-wire* entre o DHT e MCU. 

```cpp
#include <DHT.h>
#include <DHT_U.h>

const int dhtPin = 15;
const int dhtType = 22;
DHT dht(dhtPin, dhtType);

void setup() {
  Serial.begin(115200);
}

void loop() {
  Serial.print("Temperatura: ");
  Serial.println(dht.readTemperature());
  Serial.print("Umidade: ");
  Serial.println(dht.readHumidity());
  
  delay(3);
}
```


### MPU6050

Esse sensor possui 3 sensores embutidos: Temperatura, aceleração e giroscópio, assim como um chip interno que realiza todos os cálculos dos dados análogicos brutos fornecidos pelos sensores individuais. Ele se comunica via I2C com o MCU, enviando os dados digitais processados. A biblioteca disponibilizada pela AdaFruit abstrai toda a configuração low level da comunicação serial e inicialização das funções dos sensores, ela pode ser encontrada [aqui](https://github.com/adafruit/Adafruit_MPU6050).

```cpp
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>

const int SClock = 22;
const int SData = 21;

Adafruit_MPU6050 mpu;

void setup() {
  Serial.begin(115200);
  Serial.print("Inicializando teste com MPU");

  if(!mpu.begin()) {
    Serial.println("Erro de inicializacao");
    return;
  }
}

void loop() {
  sensors_event_t accel, gyro, temp;
  bool reading = mpu.getEvent(&accel, &gyro, &temp);
  if (!reading) {
    Serial.println("Problema na leitura!");
    return;
  }

  // Aceleração em m/s^2
  // Para converter para g : accel.acceleration.x / 9.81
  Serial.print("Accel x: ");
  Serial.print(accel.acceleration.x);
  Serial.print(" | Accel y: ");
  Serial.print(accel.acceleration.y);
  Serial.print(" | Accel z: ");
  Serial.print(accel.acceleration.z);
  Serial.print(" g.");

  // Ângulo de rotação em radianos
  // Para converter em graus: gyro.gyro.x * 180 / 3.1415
  Serial.print("Gyro x: ");
  Serial.print(gyro.gyro.x);
  Serial.print(" | Gyro y: ");
  Serial.print(gyro.gyro.y);
  Serial.print(" | Gyro z: ");
  Serial.print(gyro.gyro.z);
  Serial.println(" degrees.");

  Serial.print("Temperature: ");
  Serial.print(temp.temperature);
  Serial.println(" deg. C.");

  delay(10);
}
```

O objeto *sensors_event_t* é um TAD fornecido pela biblioteca Adafruit_Sensor.