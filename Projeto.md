#Projeto

* [Modelo Conceitual](Conceitual)
* [Modelo Instrucional](Instrucional)
* [Metadados](MetaDados)

#Dispositivos
Para a realização deste projeto, diversos componentes são necessários. A seguir, os recursos de hardware, quanto de software são listados e suas funções específicas e justificações dentro deste trabalho são descritas. Por fim, a organização e combinação realizada com esses recursos a fim de obter componentes mais completos podem ser aplicados análogamente à diversos casos.

##Hardware
Os componentes de hardware utilizados neste projeto são:
* [Arduino Uno R3](Arduino)
* [Sensor de Temperatura e Umidade (DHT11)](DHT11)
* [Sensor de Presença (HC-SR501)](HC-SR501)
* [Sensor de Luminosidade (LDR)](LDR)
* [Tranceptor Wireless (nRF24L01)](nRF24L01)
* [Raspberry Pi (Modelo B)](RaspberryPi)

##Software
* [MySensors](MySensors)
* [Pimatic](Pimatic)

##Organização
A Figura seguinte apresenta a organização dos componentes utilizados neste trabalho.

![organizacao](https://cloud.githubusercontent.com/assets/7485187/8683789/1984e390-2a4b-11e5-93ec-a6c77310ce11.png)

Como mostrado, três nós sensores coletam dados e os enviam ao repetidor via transmissão sem fio, e este por sua vez somente repassa a mensagem ao gateway através também de uma comunicação sem fio. Enquanto isso, o gateway envia os dados recebidos do repetidor ao computador central via comunicação serial. Por fim, os dados são salvos em uma nuvem. 

Caso os sensores estejam suficientemente próximos ao gateway, o uso do repetidor é dispensável.

#Estrutura dos produtos
Segue a tabela com o custo médio dos produtos utilizados neste projeto.

| Produto | Quantidade | Preço Médio Unitario | Preço Médio Total |
| :-: | :-: | :-: | :-: |
| Arduino Uno | 5 |  R$ 38,00 | R$ 190,00 | 
| Cabo HDMI | 1 | R$ 11,00 | R$ 11,00 |
| Cartão SD (4GB) | 1 | R$ 14,00 | R$ 14,00 |
| Jumpers (Pacote com 40) | 1 | R$ 13,50 | R$ 13,50 |
| Raspberry Pi Modelo B | 1 | R$ 94,00 | R$ 94,00 |
| Sensor de Luminosidade (LDR) | 1 | R$ 0,80 | R$ 0,80 |
| Sensor de Presença (HC-SR501) | 1 | R$ 5,50 | R$ 5,50 |
| Sensor de Temperatura e Umidade (DHT11) | 1 | R$ 4,00 | R$ 4,00 |
| Teclado USB | 1 | R$ 16,00 | R$ 16,00 |
| Tranceptor wireless nRF24L01+ | 5 | R$ 12,00 | R$ 60,00 |

O custo médio total dos produtos resulta em torno de R$ 408,00, viabilizando a realização do projeto. Os produtos podem ser encontrados em sites brasileiros e estrangeiros. Alguns destes são mostrados abaixo:

* [AliExpress](www.aliexpress.com)
* [Balão da Informatica](https://www.balaodainformatica.com.br/)
* [eBay](http://www.ebay.com/)
* [HU Infinito](http://www.huinfinito.com.br)
* [Rlrobotics](http://www.rlrobotics.ind.br/)
* [WebTronico](http://www.webtronico.com/)

Para compras estrangeiras, o custo pode ser mais baixo, contudo o tempo de entrega pode ser mais alto.