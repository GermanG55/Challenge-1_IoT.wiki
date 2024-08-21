##justificación
La justificación para realizar el proyecto fue para resolver la problemática de la clínica de la sabana sobre las incubadoras de los bebes neo natos para mantener constante y en su punto exacto la humedad y la temperatura que se supone que los bebes deben mantener en sus primeros días de vida para garantizar su seguridad mientras se desarrollan.  

##motivación
nuestra preocupación por la seguridad y el buen desarrollo de los bebes neo natos fue lo que nos motivo a crear este sistema que se encarga de leer y analizar la temperatura y humedad del ambiente manteniendo la entre el 70-100% de humedad en el aire y regula la temperatura con una bombilla especial para asegurarnos de que el bebe se mantenga entre 36 y 37 grados centígrados.

##resumen
en resumen el proyecto cumple con todos los objetivos planteados leyendo la humedad y temperatura usando sensores dedicados a esto y mostrándolos en una pantalla aparte para su constante monitorio, mantiene un sistema de seguridad de que en caso de que las condiciones no son las deseadas para el niño prenda una luz y alarma de emergencia hasta que regrese a los parámetros ideales y para poder controlar la humedad y temperatura se usaron actuadores como un humidificador para la humedad y una bombilla para la temperatura.

##estructura de la documentación

##criterios de diseño
El código cumple con varios principios de diseño de software alineados con la filosofía "Mantenerlo Simple". Está organizado de manera modular, con secciones definidas, lo que facilita su comprensión y mantenimiento. Los nombres de las variables son descriptivos, minimizando la necesidad de comentarios excesivos, el código evita la complejidad innecesaria, limitándose a leer datos de sensores, realizar cálculos simples y controlar componentes de hardware. También incluye manejo básico de errores y abstrae detalles de hardware mediante el uso de bibliotecas, manteniendo así las interacciones con el hardware simples, al final mantiene la simplicidad y claridad deseada.
##módulos de software implementados
    Módulo de Sensor de Temperatura y Humedad (DHT11):
        Biblioteca: DHT
        Responsabilidad: Lectura de la temperatura y humedad del entorno utilizando el sensor DHT11.

    Módulo de Pantalla LCD:
        Biblioteca: LiquidCrystal_I2C
        Responsabilidad: Mostrar mensajes en una pantalla LCD utilizando la comunicación I2C para interactuar con el usuario.

    Módulo de Control de Servo:
        Biblioteca: ESP32Servo
        Responsabilidad: Controlar la posición de un servomotor, en este caso, para humedecer el espacio asignado.

    Módulo de Indicador LED:
        Funcionalidad: Controlar un LED para indicar errores o estados específicos en el sistema.
        Responsabilidad: Encender o apagar un LED en función de las condiciones del sistema (tambien enciende a un buser que esta conectado al mismo .       pin que funciona como alarma).
##resultados
los resultados obtenidos fueron que los sensores de humedad y temperatura funcionaron a la perfección 
##análisis

##autoevaluación

##retos encontrados durante el desarrollo

##referencias

##anexos

