#Sensor de Temperatura e Umidade (DHT11)

##Recursos
Os recursos físicos necessários para a criação de um sensor de umidade e temperatura neste projeto são descritos abaixo:
+ 01 Arduino
+ 01 Sensor DHT11
+ 01 Módulo NRF24L01
+ 10 Conectores

##Esquemático
O esquemático a seguir ilustra a configuração física necessária. 
(ADD IMAGEM DHT11 SCHEMA)

Podemos resumir as configurações físicas da seguinte maneira:
+ Para o Módulo HC-SR501:
    + VCC (Vermelho): Arduino 5V
    + DATA (Verde): Arduino 3
    + GND (Preto): Arduino GND

+ Para o Módulo NRF24L01:
    + VCC (Vermelho): Arduino 3.3V
    + GND (Preto): Arduino GND
    + SCK (Verde): Arduino 13
    + MISO (Rosa): Arduino 12
    + MOSI (Azul): Arduino 11
    + CSN (Amarelo): Arduino 6
    + CE (Laranja): Arduino 5

##Código