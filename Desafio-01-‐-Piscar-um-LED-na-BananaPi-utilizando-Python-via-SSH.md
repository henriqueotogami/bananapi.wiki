### Descrição

> Este desafio irá demonstrar como fazer um LED piscar, utilizando o microcomputador BananaPi e um script em Python, via SSH.

#### Artigo no Medium

[Como piscar um LED utilizando BananaPi e Python via SSH](https://medium.com/@henriqueotogami/como-piscar-um-led-utilizando-bananapi-e-python-via-ssh-5519aed8567f)

<hr>

Arquivos utilizados nesse repositório:

- [fritzing/Blink.fzz](https://github.com/henriqueotogami/bananapi/blob/main/fritzing/Blink.fzz)
- [python/blink.py](https://github.com/henriqueotogami/bananapi/blob/main/python/blink.py)
- [shell/Blink.sh](https://github.com/henriqueotogami/bananapi/blob/main/shell/Blink.sh)
- [shell/SendBlink.sh](https://github.com/henriqueotogami/bananapi/blob/main/shell/SendBlink.sh)

<hr>

#### Sumário

01. Etapas do Desenvolvimento
02. Requisitos
03. Sobre a BananaPi — BPI-M2 Zero
04. Identificação de Pinos Disponíveis — GPIO
05. Ligação de Circuito Elétrico
06. Código em Python — Blink.py
07. Conexão via SSH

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

#### Algoritmo

01. Exportar o pino do GPIO 7
02. Escrever a direção do pino
03. Ler o valor do pino
04. Ler a direção do pino
05. Entra no loop de intervalo 1 a 10
06. Escreve o valor 1 (nível lógico alto) no pino
07. Aguarda 3 segundos
08. Escreve o valor 0 (nível lógico baixo) no pino
09. Aguarda 3 segundos
10. Encerra o loop quanto chegar no décimo ciclo

<br>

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

<br>

##### Comandos Shell

> Explicação dos comandos shell utilizados no código em python mostrado acima.

###### Escrita: $ sudo echo

- Exportação do pino físico: **29 (GPIO 7)**

```shell
$ sudo echo 7 > /sys/class/gpio/export
```

- Definição de direção do pino: **saída (out)**

```shell
$ sudo echo out > /sys/class/gpio/gpio7/direction
```

- Definição do valor de nível lógico: **alto (1)**

```shell
$ sudo echo 1 > /sys/class/gpio/gpio7/value
```

- Definição do valor de nível lógico: **baixo (0)**

```shell
$ sudo echo 0 > /sys/class/gpio/gpio7/value
```

<br>

###### Consulta: $ sudo cat

- Consultar a direção do pino:

```shell
$ sudo cat /sys/class/gpio/gpio7/direction
```

- Consultar o valor do pino:

````shell
$ sudo cat /sys/class/gpio/gpio7/value
````

> Observação: Considerei utilizar o comando **sudo** em todas as etapas para garantir que teria permissões de nível de administrador para gerenciar o pino do GPIO.

<hr>

#### Conexão via SSH

Envio do arquivo Blink.py para a BananaPi
Para enviar o arquivo com o código em Python, basta utilizar o comando abaixo:

```powershell
$ scp /Users/henriqueotogami/bananapi/blink.py pi@bananapi-zero.local:
```

A senha será requerida e, após ser inserida, o arquivo será enviado.

> Observação: o envio do arquivo deve ser feito antes do acesso a BananaPi via SSH. 
> 
> Se o login já tiver sido feito, será necessário realizar o logout para enviar o arquivo e o login logo em seguida.

<hr>

#### Acesso a BananaPi

Para realizar o acesso remotamente da BananaPi, envie o seguinte comando:

```powershell
$ ssh pi@bananapi-zero.local
```

A senha de login da BananaPi será requerida e, após ser inserida, o login será iniciado.

<hr>

#### Execução do código via terminal

Para que o arquivo com o script em Python seja executado, utilize o seguinte comando:

```powershell
$ python3 blink.py
```

<hr>

#### Referências

— 01 - [BananaPi — Introdução](https://wiki.banana-pi.org/Getting_Started_with_M2_Zero)

— 02 - [BananaPi — Documentação](https://wiki.banana-pi.org/Banana_Pi_BPI-M2_ZERO)

— 03 - [BananaPi — Esquema Elétrico](https://drive.google.com/file/d/1eJDDFe7qNPcU8ZRM_oKSinnoIQdRpBUj/view?usp=sharing)

— 04 - [Gist — Blink.py — Script em Python](https://gist.github.com/henriqueotogami/24deff47cd073b707185ff0506eec10c)

— 05 - [Fritzing — Circuito Elétrico](https://github.com/henriqueotogami/bananapi/blob/237389b0b6fb0d649e8485e428d94319e5387cef/fritzing/Blink.fzz)
