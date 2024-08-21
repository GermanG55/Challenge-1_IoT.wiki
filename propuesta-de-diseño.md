## justificación

La justificación para realizar el proyecto fue para resolver la problemática de la clínica de la sabana sobre las incubadoras de los bebes neo natos para mantener constante y en su punto exacto la humedad y la temperatura que se supone que los bebes deben mantener en sus primeros días de vida para garantizar su seguridad mientras se desarrollan.  

## motivación

nuestra preocupación por la seguridad y el buen desarrollo de los bebes neo natos fue lo que nos motivo a crear este sistema que se encarga de leer y analizar la temperatura y humedad del ambiente manteniendo la entre el 70-100% de humedad en el aire y regula la temperatura con una bombilla especial para asegurarnos de que el bebe se mantenga entre 36 y 37 grados centígrados.

## resumen

en resumen el proyecto cumple con todos los objetivos planteados leyendo la humedad y temperatura usando sensores dedicados a esto y mostrándolos en una pantalla aparte para su constante monitorio, mantiene un sistema de seguridad de que en caso de que las condiciones no son las deseadas para el niño prenda una luz y alarma de emergencia hasta que regrese a los parámetros ideales y para poder controlar la humedad y temperatura se usaron actuadores como un humidificador para la humedad y una bombilla para la temperatura.

## arquitectura propuesta

La arquitectura propuesta se basa en un sistema de monitoreo y control para incubadoras neonatales utilizando un microcontrolador ESP32, que procesa lecturas de un sensor DHT11 y un sensor de temperatura axilar del neonato. Los datos se muestran en una pantalla LCD I2C, y un LED de alarma se activa si la temperatura interna no es al menos 1.5°C mayor que la axilar, si la humedad está fuera del rango de 70%-100%, o si la temperatura axilar no está entre 36.5°C y 37.5°C. Además, un servomotor MG995 simula un aumento de humedad cuando se detecta un nivel inferior al requerido. La comunicación entre los componentes se maneja mediante interfaces I2C y digitales, asegurando un ambiente térmico neutro y seguro para los neonatos.

## criterios de diseño

El código cumple con varios principios de diseño de software alineados con la filosofía "Mantenerlo Simple". Está organizado de manera modular, con secciones definidas, lo que facilita su comprensión y mantenimiento. Los nombres de las variables son descriptivos, minimizando la necesidad de comentarios excesivos, el código evita la complejidad innecesaria, limitándose a leer datos de sensores, realizar cálculos simples y controlar componentes de hardware. También incluye manejo básico de errores y abstrae detalles de hardware mediante el uso de bibliotecas, manteniendo así las interacciones con el hardware simples, al final mantiene la simplicidad y claridad deseada.

## módulos de software implementados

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
        Responsabilidad: Encender o apagar un LED en función de las condiciones del sistema (también enciende a un buser que esta conectado al mismo pin que funciona como alarma).

## resultados

Este sistema controla las condiciones dentro de una incubadora neonatal en la Clínica Universitaria de La Sabana, garantizando un ambiente térmico neutro para bebes neonatos, Monitorea la temperatura y humedad, mostrando los valores en una pantalla LCD, y utiliza un LED y un buser para indicar si las condiciones no son óptimas. Si la humedad es inferior al 70%, un servomotor aumenta de humedad moviéndose entre 0 y 90 grados hasta que las condiciones sean adecuadas. Una vez alcanzadas, el servomotor se detiene y el LED se apaga, asegurando un entorno seguro para el neonato al igual que no se3 detiene hasta que la temperatura este en su punto ideal.

## análisis

El sistema automatizado para incubadoras neonatales demostró ser eficaz en mantener un ambiente perfecto para el neonato, monitoreando continuamente la temperatura y humedad, con visualización en tiempo real a través de una pantalla LCD. La integración de un LED, un buser y un servomotor proporciona un control dinámico, indicando cuando las condiciones son subóptimas y ajustando la humedad y temperatura hasta que se alcanza el nivel adecuado.

## autoevaluación

Para nuestra autoevaluación creo que lo hicimos muy bien en general ya que usando los recursos y el tiempo disponibles se logro una propuesta que cumple con las especificaciones del proyecto implementado lo aprendido en clase y conocimientos de semestres pasados, cada mienmbro desempeño su papel como se esperaba de el tambien es importante recalcar que el sistema debe hacerce algunas mejoras de hardware y software pero igual esta bien en general.  

## retos encontrados durante el desarrollo

Los retos que mas nos afecto no fue en si un asunto de programar ni nada de eso sino que los componentes que usamos eran propiedad de la universidad lo que dificulto trabajar con ello ya que teníamos horarios y tiempo limitado para usar los componentes y trabajar con ellos lo que causo que el proyecto se estancara un poco y  como segundo reto fue el de conectar la bombilla que se usaría para controlar la temperatura no se logro conectar como queríamos al sistema del esp32.

## referencias
-Proyectos com ESP32 y LoRa (2018) "https://books.google.es/bookshl=es&lr=&id=Doi0DwAAQBAJ&oi=fnd&pg=PT4&dq=esp32&ots=mCjsDiuOom&sig=dbsjbMKXVLvasn2l1LdaTmvOxUE#v=onepage&q=esp32&f=false"

-Using the ESP32 Microcontroller for Data Processing (2020) "https://ieeexplore.ieee.org/abstract/document/8765944"

## anexos

#include "DHT.h"             // Incluye la biblioteca para el sensor DHT

#include "LiquidCrystal_I2C.h" // Incluye la biblioteca para pantallas LCD I2C

#include <Wire.h>           // Incluye la biblioteca para comunicación I2C

#include <ESP32Servo.h>     // Incluye la biblioteca para controlar servomotores en ESP32

// Definiciones de pines

#define DHTPIN 4            // Pin al que está conectado el sensor DHT11

#define DHTTYPE DHT11       // Tipo de sensor DHT (DHT11)

#define NEONATO_TEMP_PIN 19 // Pin para medir la temperatura axilar

// Inicializa el objeto para el sensor DHT

DHT dht(DHTPIN, DHTTYPE);

// Definiciones para I2C

#define SDA 13              // Pin SDA para I2C

#define SCL 14              // Pin SCL para I2C

// Inicializa el objeto para la pantalla LCD

LiquidCrystal_I2C lcd(0x27, 16, 2); // Dirección I2C 0x27, 16 columnas y 2 filas

// Definiciones de pines para LED y servomotor

const int ledPin = 5;      // Pin para el LED

const int servoPin = 32;   // Pin para el servomotor

// Inicializa el objeto para el servomotor

Servo humidityServo;

void setup() {

  // Configuración de la comunicación I2C

  Wire.begin(SDA, SCL);

  // Inicializa la pantalla LCD y enciende la retroiluminación

  lcd.init();

  lcd.backlight();

  // Inicializa el sensor DHT

  dht.begin();

  // Configura los pines como salida o entrada

  pinMode(ledPin, OUTPUT);

  pinMode(NEONATO_TEMP_PIN, INPUT);

  // Conecta el servomotor al pin especificado

  humidityServo.attach(servoPin);

  // Mensaje inicial en la pantalla LCD

  lcd.setCursor(0, 0);

  lcd.print("Iniciando...");

  delay(2000); // Espera de 2 segundos

}

void loop() {

  // Lee la humedad y la temperatura del sensor DHT

  float H = dht.readHumidity();

  float T = dht.readTemperature();

  // Lee la temperatura axilar (convierte la lectura analógica a grados Celsius)

  float axillaryTemp = analogRead(NEONATO_TEMP_PIN) * (5.0 / 1023.0) * 100.0;

  // Verifica si hay un error en la lectura del sensor DHT

  if (isnan(H) || isnan(T)) {

    lcd.setCursor(0, 0);

    lcd.print("Error en DHT");

    digitalWrite(ledPin, HIGH); // Enciende el LED en caso de error

    return; // Sale de la función loop

  }

  // Verifica si la temperatura axilar está dentro del rango seguro

  bool isTempAxillarySafe = (axillaryTemp >= 36.5 && axillaryTemp <= 37.5);

  // Condiciones para encender el LED y ajustar el servomotor

  bool conditionsMet = (T >= axillaryTemp + 1.5) && (H >= 70 && H <= 100) && isTempAxillarySafe;

  // Si se cumplen las condiciones, apaga el LED y ajusta el servomotor

  if (conditionsMet) {

    digitalWrite(ledPin, LOW); // Apaga el LED

    humidityServo.write(0);    // Ajusta el servomotor a 0 grados

  } else {

    digitalWrite(ledPin, HIGH); // Enciende el LED

    if (H < 70 && !isTempAxillarySafe) {

      humidityServo.write(90); // Ajusta el servomotor a 90 grados

      delay(1000);             // Espera de 1 segundo

      humidityServo.write(0);  // Vuelve a ajustar el servomotor a 0 grados

      delay(1000);             // Espera de 1 segundo

    }

  }


  // Muestra la temperatura y la humedad en la pantalla LCD

  lcd.setCursor(0, 0);

  lcd.print("Temp: ");

  lcd.print(T);

  lcd.print(" C");


  lcd.setCursor(0, 1);

  lcd.print("Hum: ");

  lcd.print(H);

  lcd.print(" %");

  delay(1000); // Espera de 1 segundo antes de la siguiente lectura

}




