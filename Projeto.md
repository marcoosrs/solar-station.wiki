#Projeto

* [Modelo Conceitual](Conceitual)
* [Modelo Instrucional](Instrucional)
* [Outros Modelos](OutrosModelos)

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
* [Nimbits](Nimbits)

##Organização
A Figura seguinte apresenta a organização dos componentes utilizados neste trabalho.

![organizacao](https://cloud.githubusercontent.com/assets/7485187/8312628/2a41611a-19b4-11e5-804f-e2dc70e4b5ed.png)

Como mostrado, três nós sensores coletam dados e os enviam ao repetidor via transmissão sem fio, e este por sua vez somente repassa a mensagem ao gateway através também de uma comunicação sem fio. Enquanto isso, o gateway envia os dados recebidos do repetidor ao computador central via comunicação serial. Por fim, os dados são salvos em uma nuvem. 

Caso os sensores estejam suficientemente próximos ao gateway, o uso do repetidor é dispensável.

##Custo
Segue a tabela com o custo médio dos produtos utilizados neste projeto.

| Item | Quantidade | Preço Médio Unitario | Preço Médio Total |
| :-: | :-: | :-: | :-: |
| Arduino Uno | 1 | BR$ 35,00 | BR$ 35,00 | 

O preço médio total dos produtos resulta em torno de BR$ xx,xxx, viabilizando a realização do projeto. Os produtos podem ser encontrados em sites brasileiros e estrangeiros. Alguns destes são mostrados abaixo:

* Site 1
* Site 2

Para compras estrangeiras, como em sites chineses, o custo pode ser mais baixo, contudo o tempo de entrega pode ser alto.