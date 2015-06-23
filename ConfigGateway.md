Para a configuração do gateway o seguinte plugin deve ser adicionado na seção de plugins:

    {
        “plugin”: “mysensors”,
        “driver”: “serialport”,
        “protocols”: “1.4.1”,
        “driverOptions”:
        {
            “serialDevice”: “/dev/ttyACM0”,
            “baudrate”: 115200
        }
    }
