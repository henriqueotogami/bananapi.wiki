### Descrição

> Este desafio irá demonstrar como fazer um LED piscar, utilizando o microcomputador BananaPi e um script em Python, via SSH.

#### [Artigo no Medium: Como piscar um LED utilizando BananaPi e Python via SSH](https://medium.com/@henriqueotogami/como-piscar-um-led-utilizando-bananapi-e-python-via-ssh-5519aed8567f)

<hr>

Arquivos utilizados nesse repositório:

- fritzing/Blink.fzz
- python/blink.py
- shell/Blink.sh
- shell/SendBlink.sh

<hr>

#### Sumário

01. Etapas do Desenvolvimento
02. Requisitos
03. Sobre a BananaPi — BPI-M2 Zero
04. Identificação de Pinos Disponíveis — GPIO
05. Ligação de Circuito Elétrico
06. Código em Python — Blink.py
07. Conexão via SSH
08. Vídeo Demonstrativo
09. Referências

<hr>

#### Etapas do Desenvolvimento

01. Identificar o pino de GPIO disponível para uso na BananaPi
02. Realizar a ligação do circuito elétrico
03. Desenvolver o código
04. Enviar o arquivo de código para a BananaPi
05. Executar o arquivo de código

<hr>

#### Requisitos

- Configuração de conexão via SSH realizada na BananaPi
- Versão do Python 3.10 instalado na BananaPi

<hr>

#### Sobre a BananaPi — BPI-M2 Zero

A BananaPi M2 Zero é um computador de placa única ultracompacto que mede apenas 60 mm x 30 mm. Ela usa um processador quad-core Cortex A7 allwinner H2+, com 512 MB de memória RAM. É ideal para sistemas leves com alguns aplicativos com espaço limitado. Como outros dispositivos da BananaPi, ele suporta os sistemas operacionais Linux e Android. [1]

Principais características:

- CPU Quad Core ARM Cortex A7 H2+
- 512 MB de SDRAM.
- WiFi (AP6212) e Bluetooth integrados.
- Mini-HDMI.

<hr>

> A BananaPi que estou utilizando possui a distribuição Debian GNU/Linux.

<hr>

#### Identificação de Pinos Disponíveis — GPIO

Os pinos disponíveis para entrada ou saída são identificados como “IO-xx”.

Conforme recorte da documentação técnica mostrada acima, serão utilizados o pino físico 29 (GPIO 7) e o pino físico 6 (GND 3).

Utilizei o GPIO 7 porque os pinos GPIO 0 a GPIO 6 estão reservados para a UART.

> GPIO = General Purpose Input/Output

<hr>

#### Ligação de Circuito Elétrico

##### [Fritzing - Circuito Elétrico - Blink.fzz](https://github.com/henriqueotogami/bananapi/blob/main/fritzing/Blink.fzz)

O circuito elétrico mostrado acima, é composto dos seguintes itens:

- Fio Jumper Vermelho Macho-Fêmea
- Fio Jumper Marrom Macho-Fêmea
- Resistor 330 Ohms
- LED difuso 5mm Verde

> Observação: A BananaPi foi inspirada no RaspberryPi Zero, por isso ambos tem formatos semelhantes. No software Fritzing, só existia o modelo do Raspberry.

<hr>

#### Código em Python — Blink.py

````python

import os
import time

os.system('echo "bananapi - start blink"')
os.system('sudo echo 7 > /sys/class/gpio/export')
os.system('sudo echo out > /sys/class/gpio/gpio7/direction')
os.system('sudo cat /sys/class/gpio/gpio7/value')
os.system('sudo cat /sys/class/gpio/gpio7/direction')

for index in range(10):
    os.system('sudo echo "bananapi - pisca 1"')
    os.system('sudo echo 1 > /sys/class/gpio/gpio7/value')
    time.sleep(3)
    os.system('sudo echo "bananapi - pisca 2"')
    os.system('sudo echo 0 > /sys/class/gpio/gpio7/value')
    time.sleep(3)

````
O código mostrado acima foi desenvolvido em Python para executar os comandos de Shell Script na BananaPi. Esses comandos vão gerenciar o pino de GPIO que alimenta o LED, conforme essas etapas:

##### Comandos Shell utilizados no código em python mostrado acima

###### sudo echo

- Exportação do pino físico: 29 (GPIO 7)

```shell
$ sudo echo 7 > /sys/class/gpio/export
```

- Definição de direção do pino: saída (out)

```shell
$ sudo echo out > /sys/class/gpio/gpio7/direction
```

- Definição do valor de nível lógico: alto (1)

```shell
$ sudo echo 1 > /sys/class/gpio/gpio7/value
```

- Definição do valor de nível lógico: baixo (0)

```shell
$ sudo echo 0 > /sys/class/gpio/gpio7/value
```

###### sudo cat

- Consultar a direção do pino:

```shell
$ sudo cat /sys/class/gpio/gpio7/direction
```

- Consultar o valor do pino:

$ sudo cat /sys/class/gpio/gpio7/value
