### Computo
Para el computo usamos una ESP32-WROVER-DEV y una ESP32 GPIO Rxtension Board la cual nos facilito realizar el cableado en una protoboard, la cual se conecto por puerto USB a uno de nuestros computadores de forma que le podíamos enviar el código por arduinoIDE y también recibir información de la board para ejecutar software dentro de la aplicación.

### Sensores
Debido a que necesitábamos capturar la humedad y temperatura del ambiente y del bebe usamos 2 sensores DHT11 que nos permitieran capturar estas variables y crear la lógica para que los actuadores funcionen cuando lo necesitemos, ademas la temperatura de la incubadora seria envía por puerto serial y con codigo en python encender una toma inteligente.

### Actuadores
Una Toma inteligente en conjunto con la virtualización de una tablet para usar software de  VTA+ no disponible en computadores, sumado a código en python que nos permitiría leer el puerto conectado al ESP32 y un corto script que abre la aplicación y activa la toma inteligente y así encender el foco y generar calor, ademas al no disponer de un modulo de spray convencional se hizo uso de un motor MG995 que en conjunto a una helice alargada junto a otra helice para generar suficiente torque para tensar una cuerda y disparar el atomizador de un rociador de casa y asi subir la humedad relativa.
