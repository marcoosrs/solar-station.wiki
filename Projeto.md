# Projeto
* [Modelo Conceitual](Conceitual)
* [Modelo Instrucional](Instrucional)
* [Outros Modelos](OutrosModelos)

##Dispositivos
Para a realização deste projeto, diversos componentes são necessários. A seguir os recursos tanto de hardware, bem como de software são listados, suas funções específicas e justificações dentro deste trabalho são descritas. Por fim, a organização e combinação realizada com esses recursos a fim de obter componentes mais completos pode ser aplicado análogamente à diversos casos.

### Hardware
* [Arduino Uno R3](Arduino)
* [DHT11](Sensor de Temperatura e Umidade (DHT11))
* [HC-SR501](Sensor de resença (HC-SR501))
* [nRF24L01](Sensor de Luminosidade (nRF24L01))
* [LDR](Sensor de Luminosidade (LDR))
* [Raspberry Pi](RaspberryPi B)

### Software
* [MySensors](MySensors)
* [Pimatic](Pimatic)

###Organização
A Figura seguinte apresenta a organização dos componentes utilizados neste trabalho.

![organizacao](https://cloud.githubusercontent.com/assets/7485187/8312628/2a41611a-19b4-11e5-804f-e2dc70e4b5ed.png)

Como mostra a figura anterior, três nós sensores que coletam dados e os enviam ao repetidor via transmissão sem fio, o qual por sua vez somente repassa a mensagem ao gateway através também de uma comunicação sem fio. Enquanto que o gateway envia os dados recebidos do repetidor ao computador central via comunicação serial. Por fim, os dados são salvos em uma nuvem. Caso os sensores estejam suficientemente próximos ao gateway, o uso do repetidor é dispensável.
