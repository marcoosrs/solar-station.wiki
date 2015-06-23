#Instalação
##Node.js
Antes de instalar o Pimatic, a versão 0.10 do Node.js deve ser instalada, utilizando a distribuição padrão da Raspberry Pi, os seguintes comandos devem ser executados.

    wget http://nodejs.org/dist/v0.10.24/node-v0.10.24-linux-arm-pi.tar.gz -P /tmp
    cd /usr/local
    sudo tar xzvf /tmp/node-v0.10.24-linux-arm-pi.tar.gz --strip=1

Em seguida, o comando **/usr/bin/env node --version** pode ser utilizado a fim de verificar se a instalação foi concluida com sucesso, em caso positivo a versão do Node.js é exibida.

##Pimatic
Inicialmente, o comando **sudo apt-get install build-essential nmap** deve ser executado, a fim de instalar algumas outras dependências do pimatic. Por fim os seguintes comandos devem ser executados para de fato instalar o pimatic.

    cd /home/pi
    mkdir pimatic-app
    npm install pimatic --prefix pimatic-app --production

#Configuração

Toda a configuração necessária deve ser feita no arquivo config.json, o qual está em formato JSON e é constituído de basicamente quatro seções, a seção de configuração (settings), a seção de plugins, a seção de dispositivos (device) e a seção de regras (rules). A seguir, a configuração necessária para cada componente é apresentada.

* [Gateway](ConfigGateway)
* [Sensor de Umidade e Temperatura](ConfigUmidadeTemperatura)
* [Sensor de Luminosidade](ConfigLuminosidade)
* [Sensor de Presença](ConfigPresenca)