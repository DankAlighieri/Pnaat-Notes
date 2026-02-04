
## Uart

Envio de dados em uma fila serializada de bits através de um fio.  A MCU que está recebendo as informações via UART precisa estar com o mesmo ciclo de clock que o outro dispositivo que está recebendo as informações. A sequência e sincronia entre os dispositivos é de suma importância


![[Pasted image 20260128082913.png || center]]

### Pinos de transmissão
- TX:
	- Transmitter
	- Pino do MCU que irá enviar as informações
- RX:
	- Receiver
	- Pino do MCU que irá receber as informações

### Envio  e recebimento de informações

Para enviar as informações se utiliza o código padrão da linguagem de programação que você está utilizando, após realizar a configuração necessária para o seu dispositivo aceitar enviar e receber informações via UART. A diferença crucial entre o envio e recebimento é que o recebimento é bloqueante, ou seja, o funcionamento do sistema só irá continuar após o MCU receber alguma informação via UART (a menos que exista algum tipo de WDT). Como estamos utilizando micropython, então o código para enviar e receber informações será:

```python
#Enviando para o terminal serial
print("Isto será enviado via UART")
print("Hello World!")

#Lendo do terminal serial
info_recebida = input()
```

Um ponto crucial que precisa ser levado em conta é que todas as informações lidas utilizando a função  `input()` será automaticamente convertida para uma string. Assim, a depender da intenção do programador, será necessário realizar o type casting

```python
info = input()

# É preciso sempre fazer a conversão segura, tratando erros, para evitar bugs e quebra do sistema
try:
	val_int = int(info)
	
	# Resto do codigo

except ValueError:
	# Tratamento do erro
```

### Exemplo

```python
from machine import Pin
import time

led = Pin(22, Pin.OUT)

print("Iniciando sistema")

while True:
    print("Digite seu comando (ligar/desligar): ")
    comando = input()
    
    comando_tratado = comando.lower().strip()

    if comando_tratado == "ligar":
        led.value(1)
    elif comando_tratado == "desligar":
        led.value(0)
    else:
        print("Comando n reconhecido, tente novamente")
    time.sleep(0.5)
```

## SPI

Protocolo utilizado para controlador múltiplos periféricos utilizando apenas um MCU, esse controle é possibilitado pela utilização do Chip Select (CS) que estabelece comunicação direta com apenas um periférico por vez, enviado e recebendo iformações. A comunicação é feita utilizando um Serial Clock (SCLK) para manter a uma sincronia robusta entre todos os periféricos e o controller resposável. 


OBS.: Quando o Controller quer comunicar com um periférico, ele seta o CS respectivo para o nível baixo, mantendo todos os outros em nível alto. 

### Pinos de comunicação

- COPI:
	- Controller Out, Peripheral In
- CIPO:
	- Controller In, Peripheral Out

É uma comunicação extremamente rápida, porém com uma baixa distância de funcionamento eficiente.

# I2C

O Protocolo I2C utiliza uma abordagem mista entre hardware e software para remover o bloat de fios do SPI (cada periferico precisa de um fio CS próprio), atribuindo endereços para cada periférico. 

### Pinos de comunicação

- SCL
	- Serial Clock
- SDA
	- Serial Data
	- Como não há perigo de colisão de dados, devido ao sistema de endereçamento
	- Half-duplex

### Fluxo de comunicação

1. O *Controller* inicia a comunicação enviando o endereço do periférico que deseja se comunicar via SDA, junto com o um bit que diz qual a operação (read/send)
2. O periférico reconhece o seu endereço e assume o fio SDA e envia em sinal de Acknowledgement (ACK), que confirma ao controller que ele está pronto
3. O envio de informações ocorre de acordo com o clock estabelecido pelo controller e enviado pelo SCL
4. Ao receber todos os dados, o controller envia um sinal de STOP, liberando o barramento para a próxima comunicação

# Tabela de comparação entre os protocolos
![[Pasted image 20260128093333.png || center]]