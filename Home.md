# Extensiones BASIC

## WiFi
### CALL WLIST / WCLIST
Este comando permite listar las redes WiFi disponibles. La segunda opción lista en formato _WNET(“red”) para facilitar la selección solo moviendo el cursor a la línea correspondiente y dando enter.
### CALL WNET(“net”)
Permite indicar la red WiFi para conectarse.
### CALL WPASS(“pass”)
Permite indicar la contraseña de la red WiFi.
### CALL WCONNECT
Conecta con la red WiFi.
### CALL WDISCONNECT
Desconecta de la red WiFi.
### CALL WSTATUS
Muestra la información de la red conectada.
### CALL WLOAD(“”)
Carga un programa BASIC
### CALL WBLOAD(“”)
Carga un programa binario

## Bluetooth
### CALL BTLIST
Lista los dispositivos BT disponibles
### CALL BTNAME(“nombre”)
Permite indicar el nombre BT con el que se muestra la MSX
### CALL BTPAIR(“dispositivo”)
### CALL BTLOAD
### CALL BTBLOAD
### etc.
## MQTT
### CALL MQTTSVR(“ip”)
### CALL MQTTUSR(“user”)
### CALL MQTTPASS(“pass”)
### CALL MQTTSUB(“topic”, GOSUB)
### CALL MQTTPUB(“topic”, “valor”)
## TCP/UDP
### CALL TCPSEND(“IP:PORT”, “data”)
### CALL TCPLISTEN(port, GOSUB)
### CALL UDPSEND(“IP:PORT”, “data”)
### CALL UDPLISTEN(port, GOSUB)
