### Computo
Para el computo usamos una ESP32-WROVER-DEV y una ESP32 GPIO Rxtension Board la cual nos facilito realizar el cableado en una protoboard, la cual se conecto por puerto USB a uno de nuestros computadores de forma que le podíamos enviar el código por arduinoIDE y también recibir información de la board para ejecutar software dentro de la aplicación.

Ademas en nuestros equipos de computo tendríamos el siguiente código que se encargaría de encender el foco por medio de LDPlayer que nos permite virtualizar una tablet y usar el software de vta+ y encender el foco con el siguiente código.
```import pyautogui
import time
import pygetwindow as gw

app_window_title = "LDPlayer"

# Buscar la ventana LDPlayer
try:
    window = gw.getWindowsWithTitle(app_window_title)[0]
    if window.isMinimized:  
        window.restore()
    window.activate()  
except IndexError:
    print(f"No se encontró ninguna ventana con el título: {app_window_title}")

#Click para encender el bombillo
pyautogui.click(x=700, y=400)
```

Y este fragmento de código se encarga de leer la información que envía el ESP32 al computador.

```
import serial

# Configura el puerto serie 
ser = serial.Serial('COM4', 9600)  # Para Windows

print("here")
try:
    while True:
        # Lee una línea de datos desde el puerto USB
        data = ser.readline().decode('utf-8').strip()
        print(f"Data received: {data}")
except KeyboardInterrupt:
    print("Stopped by user")
finally:
    ser.close()  

```

### Sensores
Debido a que necesitábamos capturar la humedad y temperatura del ambiente y del bebe usamos 2 sensores DHT11 que nos permitieran capturar estas variables y crear la lógica para que los actuadores funcionen cuando lo necesitemos, ademas la temperatura de la incubadora seria envía por puerto serial y con codigo en python encender una toma inteligente.

![imagen](https://github.com/user-attachments/assets/01503d3b-f48e-494c-96bd-724c1f7a1194)

Figura 1. Sensor DHT11

### Actuadores
Una Toma inteligente en conjunto con la virtualización de una tablet para usar software de  VTA+ no disponible en computadores, sumado a código en python que nos permitiría leer el puerto conectado al ESP32 y un corto script que abre la aplicación y activa la toma inteligente y así encender el foco y generar calor.


Figura 2. Toma inteligente en conjunto con una bombilla caliente.

![imagen](https://github.com/user-attachments/assets/e3644d9f-8285-418a-b87b-3e8d07c7648e)

ademas al no disponer de un modulo de spray convencional se hizo uso de un motor MG995 que en conjunto a una hélice alargada junto a otra hélice para generar suficiente torque para tensar una cuerda y disparar el atomizador de un rociador de casa y así subir la humedad relativa.

![imagen](https://github.com/user-attachments/assets/ef3f7293-3a98-4e71-9f73-2a69ed44ed63)

Figura 3. Spray de casa con cuerda en el gatillo.

![imagen](https://github.com/user-attachments/assets/6c9a6a6e-7d87-46f1-85d5-db485f5a9926)

Figura 4. MG995 con una helice adicional.