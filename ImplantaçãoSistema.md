#Node.js
Antes de instalar o Nimbits, a versão 0.10 do Node.js deve ser instalada, utilizando a distribuição padrão da Raspberry Pi, os seguintes comandos devem ser executados.

    wget http://nodejs.org/dist/v0.10.24/node-v0.10.24-linux-arm-pi.tar.gz -P /tmp
    cd /usr/local
    sudo tar xzvf /tmp/node-v0.10.24-linux-arm-pi.tar.gz --strip=1

Em seguida, o comando /usr/bin/env node --version pode ser utilizado a fim de verificar se a instalação foi concluida com sucesso, em caso positivo a versão do Node.js é exibida.