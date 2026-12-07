# Portafolio Mecatrónica

Hola, soy Eduardo Gutierrez. Me metí a mecatrónica porque se me hace una carrera muy entretenida debido a todo el trabajo manual que conlleva y la mezcla que tiene entre programación, electrónica, trabajos en madera, corte láser e impresión 3D.

![Diagrama del sistema](../recursos/imgs/Image.jpg)

Esta página web la creé desde Visual Studio con una conexión directa de GitHub. Al crear un nuevo repositorio, usar ese enlace y pegarlo aquí, usé este grupo de comandos:

```bash
git clone <URL_DEL_REPOSITORIO>
git add .
git commit -m "adicion"
git push
```

## Programa 1
En este programa logramos hacer que un LED parpadee a cierta velocidad aumentando el delay entre acción y acción.

¿Qué elementos utilicé en esta práctica?

- Temporizador 555
- Capacitor electrolítico de 33 μF
- Capacitor electrolítico de 10 μF
- Capacitor cerámico de 10 nF
- Resistencia 1 KΩ
- Resistencia 15 KΩ
- Resistencia 220 Ω
- LED azul
- Cables de puente
- Protoboard

---

En esta práctica logré aprender lo básico de la electrónica, el funcionamiento de microchips principalmente y cómo usar sus entradas y salidas y cómo varían según cada uno. Aquí se puede ver la protoboard armada y el funcionamiento de la misma:

<iframe width="560" height="315" src="https://www.youtube.com/embed/hHBStf6Kops?si=Bls5IaymzCASYvMG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Aquí se puede observar cómo se ve el LED parpadeante en un osciloscopio:

![Osciloscopio](../recursos/imgs/Osiloscopio.png)

## Programa 2
En esta práctica empezamos el uso de los Arduinos con un código básico que marca el encendido o apagado mediante el uso de un push button junto con la conexión de Bluetooth mediante el celular.

¿Qué elementos utilicé?

- ESP32
- Protoboard
- 2 LEDs azules
- 2 resistencias de 220 Ω
- Botón pulsador
- Cables de puente
- Cable USB

En la primera parte de esta práctica usamos el Arduino para programar un botón simple de encendido y apagado. En el siguiente video podemos ver su funcionamiento:

<iframe width="560" height="315" src="https://www.youtube.com/embed/0KOjz-05ZhY?si=6q-aqK4tgEJDStXn" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Durante esta misma práctica, con el uso del Arduino y una aplicación de celular, logramos enlazar los aparatos para permitir que una acción pudiera ser transferida del celular al Arduino:

<iframe width="560" height="315" src="https://www.youtube.com/embed/7Wo4b67l00A?si=cOA1RjMG9BPsNcPy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Aquí se puede observar el código que fue usado:

```cpp
#include <BTAddress.h>
#include <BTAdvertisedDevice.h>
#include <BTScan.h>
#include <BluetoothSerial.h>

BluetoothSerial Mi_tel;

void setup() {
  Mi_tel.begin("Edu");
  Mi_tel.setTimeout(20);
  Serial.begin(9600);
  pinMode(32, OUTPUT);
}

void loop() {
  if (Mi_tel.available()) {
    String mensaje = Mi_tel.readStringUntil('\n');
    mensaje.trim();
    if (mensaje == "OFF") {
      digitalWrite(32, 1);
    }
    if (mensaje == "ON") {
      digitalWrite(32, 0);
    }
  }
}
```

## Programa 3
En esta práctica aprendimos a usar Tinkercad y vimos las bases del control de motores básicos y servomotores. Hicimos dos prácticas: la primera, la más básica, fue hacer que un motor cambiara la dirección de su rotación; también aprendimos un nuevo tipo de microcontrolador/circuito: el puente H, el cual es el responsable de poder invertir las direcciones de los motores.

![Diagrama del sistema](../recursos/imgs/Imagels.png)

En el segundo sistema hicimos que el Arduino lograra cambiar la dirección de 3 motores: dos normales y un servomotor. La diferencia entre el servomotor y el motor normal es que tiene una mayor exactitud y precisión a la hora de marcarle posiciones/pautas.

![Captura de pantalla del circuito](../recursos/imgs/Captura%20de%20pantalla%202026-09-18%20122539.png)

Este fue el código que utilizamos:

```cpp
#include <Servo.h>

Servo motor;

void adelante() {
  digitalWrite(6, HIGH);
  digitalWrite(7, LOW);
  digitalWrite(2, HIGH);
  digitalWrite(3, LOW);
}

void atras() {
  digitalWrite(7, HIGH);
  digitalWrite(6, LOW);
  digitalWrite(3, HIGH);
  digitalWrite(2, LOW);
}

void der() {
  digitalWrite(6, HIGH);
  digitalWrite(7, LOW);
  digitalWrite(3, HIGH);
  digitalWrite(2, LOW);
}

void izq() {
  digitalWrite(7, HIGH);
  digitalWrite(6, LOW);
  digitalWrite(2, HIGH);
  digitalWrite(3, LOW);
}

void setup() {
  // SERVO
  motor.attach(9);

  // MOTOR
  pinMode(6, OUTPUT); // OUT1
  pinMode(7, OUTPUT); // OUT2
  pinMode(3, OUTPUT); // OUT1
  pinMode(2, OUTPUT); // OUT2

  digitalWrite(5, HIGH);
  digitalWrite(1, HIGH);
}

void loop() {
  motor.write(0);
  delay(1000);
  motor.write(90);
  delay(1000);
  motor.write(180);
  delay(1000);
  adelante();
  delay(1000);
  atras();
  delay(1000);
  der();
  delay(1000);
  izq();
  delay(1000);
}
```

## Mecanismos

### Engranaje Bevel
**Qué es y cómo funciona:** Está formado por dos ruedas dentadas con forma de cono cuyos ejes se cruzan (normalmente a $90^\circ$). Al girar un cono, sus dientes empujan a los del otro, cambiando la dirección del movimiento de rotación hacia un plano perpendicular.

**Aplicación principal:** Redirigir la fuerza del motor hacia las ruedas en el diferencial de un carro.

![Engranaje Bevel](../recursos/imgs/bevel.jpeg)

### Engranaje cicloidal
**Qué es y cómo funciona:** Utiliza un disco con un perfil ondulado (cicloide) que se mueve de forma excéntrica (bamboleándose) dentro de una corona de pines fijos. Mientras el eje central da muchas vueltas, el disco apenas avanza un poco, logrando una reducción de velocidad descomunal y una multiplicación enorme de la fuerza (par).

**Aplicación principal:** Articulaciones de brazos robóticos industriales y mecanismos que exigen máxima precisión sin holgura.

![Engranaje cicloidal](../recursos/imgs/cicloidal.jpeg)

### Engranaje espiral
**Qué es y cómo funciona:** Cuenta con una pista o ranura tallada en forma de caracol (espiral) sobre un disco plano. Cuando un piñón o perno se desliza por esta pista, el movimiento circular se transforma en un desplazamiento radial (alejándose o acercándose del centro de forma guiada).

**Aplicación principal:** Mecanismos de posicionamiento, levas y cerraduras mecánicas.

![Engranaje espiral](../recursos/imgs/espiral.jpeg)

### Engranaje venus
**Qué es y cómo funciona:** Consiste en varias aletas o cuchillas dispuestas en círculo conectadas a un anillo de control giratorio. Al mover el anillo, todas las aletas pivotan simultáneamente y de forma simétrica, abriendo o cerrando el espacio central como un diafragma.

**Aplicación principal:** Se usa en el diafragma de cámaras fotográficas para regular el paso de luz, así como en persianas aerodinámicas activas de la parrilla de un carro o compuertas de regulación de fluidos.

![Engranaje venus](../recursos/imgs/venus.jpeg)

### Engranaje intermitente
**Qué es y cómo funciona:** Convierte un movimiento de rotación continuo en un movimiento por pasos (con pausas). Un disco de entrada con un pasador hace avanzar una ranura de la rueda de salida una fracción de vuelta, mientras un borde curvo bloquea rígidamente la rueda durante la pausa.

**Aplicación principal:** Utilizado en antiguos proyectores de cine para avanzar la película fotograma a fotograma con precisión, y en líneas de embotellado o mesas giratorias indexadas por pasos.

![Engranaje intermitente](../recursos/imgs/intermitente.jpeg)

### Engranaje interno
**Qué es y cómo funciona:** A diferencia de los engranajes comunes, tiene los dientes tallados en la parte interior de un anillo hueco, permitiendo que un piñón más pequeño gire dentro de él. Esto hace que ambos giren en la misma dirección y compartan espacio de forma muy compacta.

**Aplicación principal:** Se emplea en cajas de cambios automáticas (trenes epicicloidales) y reductores compactos para distribuir la fuerza del motor de manera eficiente.

![Engranaje interno](../recursos/imgs/internal.jpeg)

### Engranaje de articulación universal
**Qué es y cómo funciona:** Es una junta articulada compuesta por dos horquillas conectadas por una cruz central en forma de aspa. Su diseño permite transmitir la rotación entre dos ejes que no están alineados o que forman un ángulo entre sí, incluso si ese ángulo cambia en movimiento.

**Aplicación principal:** Se utiliza en la barra de transmisión longitudinal de vehículos 4x4 o de tracción trasera para llevar la fuerza de la caja de cambios hasta el eje trasero a pesar de los movimientos de la suspensión.

![Engranaje de articulación universal](../recursos/imgs/universal%20joint.jpeg)

### Engranaje gusano
**Qué es y cómo funciona:** Combina un tornillo helicoidal con una rueda dentada perpendicular. Cada vuelta completa del tornillo hace avanzar un solo diente, logrando una alta reducción de velocidad, un cambio de eje a $90^\circ$ y un comportamiento autobloqueante (el tornillo mueve a la rueda, pero la rueda jamás puede mover al tornillo).

**Aplicación principal:** Se aplica en los sistemas de elevación de lunas/ventanillas de los carros, limpiaparabrisas, afinadores de guitarra y mecanismos donde la carga no debe retroceder sola.

![Engranaje gusano](../recursos/imgs/gusano.jpeg)

| Estación | ¿Qué transforma? (vel↔par, rot↔trasl, continuo↔intermitente, cambio de eje) | Relación $i$ estimada (cuenta dientes o vueltas) | ¿Reversible o autobloqueante? | ¿Dónde lo has visto en la vida real? | ¿Dónde serviría en el carro o en un proyecto tuyo? |
| --- | --- | --- | --- | --- | --- |
| A · Diferencial | Distribuye rotación y ajusta velocidad / par | $i = 3:1$ a $5:1$ | Reversible | Caja de cambios / diferencial | Girar ruedas a distintas velocidades en curvas |
| B · Cicloidal | Baja velocidad y aumenta mucho el par | $i = 10:1$ a $50:1$ | Reversible | Brazos robóticos | Robot para levantar peso |
| C · Cardán | Cambia el ángulo / eje de rotación | $i = 1:1$ | Reversible | Transmisión de camionetas 4x4 | Transmitir fuerza al eje trasero |
| D · Obturador | Movimiento continuo $\leftrightarrow$ intermitente | $i = 1:1$ | Reversible | Cámara de fotos | Compuerta o corte de paso |
| E1 · Espiral | Rotación a desplazamiento radial | $i = 1:1$ a $3:1$ | Reversible | Cerraduras y mecanismos de guía | Palanca o ajuste mecánico |
| E2 · Intermitente | Giro continuo $\leftrightarrow$ avance por pasos (pausado) | $i = 6:1$ | Autobloqueante (en la pausa) | Proyectores de cine y embotelladoras | Mesa giratoria por pasos |

## Práctica imagen

### 01 - Abrir cámara

```python
import cv2

cap = cv2.VideoCapture(0)  # prueba 0/1/2 si tienes varias cámaras
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

# Opcional: fija resolución (si la cámara lo permite)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    cv2.imshow("Frame", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```

### 02 - Recolor: cambiar el espacio de color del video (BGR -> GRAY / RGB / HSV)

```python
import cv2

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    # Cambia la constante para probar otros espacios de color:
    #   cv2.COLOR_BGR2GRAY  -> escala de grises (1 canal)
    #   cv2.COLOR_BGR2RGB   -> invierte el orden de los canales
    #   cv2.COLOR_BGR2HSV   -> Matiz, Saturación, Valor
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    cv2.imshow("Ventana", frame)  # Muestra la foto original
    cv2.imshow("Gris", gray)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        # Imprime un pedacito de la imagen para ver cómo se guardan los números
        print(frame[0:3, 0:3])
        break

cap.release()
cv2.destroyAllWindows()
```

### 03 - Quitar un canal de color (poner una capa en 0)

```python
import cv2

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    no_color = frame.copy()
    no_color[:, :, 2] = 0  # quita el rojo (prueba con 0 o 1)

    # También se puede hacer solo en una zona (filas 0-360, toda la anchura):
    # no_color[0:360, :, 2] = 0

    cv2.imshow("Ventana", frame)  # Muestra la foto
    cv2.imshow("Sin rojo", no_color)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```

### 04 - Dividir la imagen (1280x720) en 4 cuadrantes

```python
import cv2

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    no_color = frame.copy()
    # Arriba-izquierda: solo AZUL (quita rojo y verde)
    no_color[0:360, 0:640, 2] = 0
    no_color[0:360, 0:640, 1] = 0

    # Abajo-izquierda: solo ROJO (quita azul y verde)
    no_color[360:720, 0:640, 0] = 0
    no_color[360:720, 0:640, 1] = 0

    # Arriba-derecha: solo VERDE (quita rojo y azul)
    no_color[0:360, 640:1280, 2] = 0
    no_color[0:360, 640:1280, 0] = 0

    # Abajo-derecha: NEGRO (quita los tres canales)
    no_color[360:720, 640:1280, 2] = 0
    no_color[360:720, 640:1280, 0] = 0
    no_color[360:720, 640:1280, 1] = 0

    # Variante vista en clase (cian / magenta / amarillo):
    # quitar SOLO un canal por cuadrante, p. ej.:
    # no_color[0:360, 0:640, 2] = 0       -> cian
    # no_color[360:720, 0:640, 1] = 0     -> magenta
    # no_color[0:360, 640:1280, 0] = 0    -> amarillo

    cv2.imshow("Cuadrantes", no_color)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```

### 05 - Segmentación por color en HSV (máscara)

```python
import cv2
import numpy as np

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

    # Rango de VERDE (ajusta según tu iluminación)
    low = np.array([35, 60, 60], dtype=np.uint8)
    high = np.array([85, 255, 255], dtype=np.uint8)
    # Para AZUL se probó: low=[100, 60, 60], high=[130, 255, 255]

    filtro = cv2.inRange(hsv, low, high)                  # máscara blanco/negro
    filtrada = cv2.bitwise_and(frame, frame, mask=filtro)  # solo el color elegido

    cv2.imshow("mask", filtro)
    cv2.imshow("Original", frame)
    cv2.imshow("HSV", filtrada)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```

### 06 - Limpieza morfológica de la máscara (erosión y dilatación)

```python
import cv2
import numpy as np

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))  # "pincel" de 5x5

while True:
    ok, frame = cap.read()
    if not ok:
        break

    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    low = np.array([35, 60, 60], dtype=np.uint8)
    high = np.array([85, 255, 255], dtype=np.uint8)
    filtro = cv2.inRange(hsv, low, high)

    # En clase se probó primero erode(iterations=10) y dilate(iterations=100)
    # para ver el efecto exagerado. Versión final (dilatar y luego erosionar = cierre):
    erosion = cv2.dilate(filtro, kernel, iterations=2)
    erosion = cv2.erode(erosion, kernel, iterations=2)

    filtrada = cv2.bitwise_and(frame, frame, mask=erosion)
    cv2.imshow("mask", filtro)
    cv2.imshow("Erosion", erosion)
    cv2.imshow("HSV", filtrada)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```

### 07 - Dibujar figuras y texto sobre el video

```python
import cv2

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

while True:
    ok, frame = cap.read()
    if not ok:
        break

    # cv2.line(imagen, punto1, punto2, color, grosor, tipo de linea)
    cv2.line(frame, (0, 0), (280, 80), (0, 255, 0), thickness=3, lineType=cv2.LINE_AA)
    # cv2.circle(imagen, centro, radio, color, grosor (-1 es lleno), tipo de linea)
    cv2.circle(frame, (230, 180), 40, (0, 0, 255), thickness=-1, lineType=cv2.LINE_AA)
    # cv2.putText(imagen, texto, origen, fuente, escala, color, grosor, tipo de linea)
    cv2.putText(
        frame,
        "OpenCV",
        (50, 140),
        cv2.FONT_HERSHEY_SIMPLEX,
        1.2,
        (255, 255, 255),
        2,
        cv2.LINE_AA,
    )

    cv2.imshow("Dibujos", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):  # presiona 'q' para salir
        break

cap.release()
cv2.destroyAllWindows()
```
### Proyecto final
Estas ultimas practicas se trataron de poder hacer que nuestro primer proyecto el carro se moviera autonomamente, cada uno de los codigos mostrados anteriormente fueron usados de alguna manera para que nustro carro funcionara sin fallos,para evitar la corrupcion de codigo o imagenes fallidas preferimos que nuestra compañera se encargara de documentar el ultimo proyecto.
## De que trato 
1.- Modificación del auto: Agarramos el auto del último proyecto y modificamos su código para que pudiera detectar un código puesto sobre él, sirviendo como el arranque de lo que tenía que hacer.

2.- Seguimiento de la pelota verde: Después de eso, se le dio la indicación de seguir una pelota verde, usando el código que permite con la cámara aislar todos los demás colores para enfocarse solo en ella.

3.- Cambio de objetivo a la portería: Una vez lograba llegar a su objetivo principal la pelota y su error fuera cero,aqui tuvimos varios problemas porque nunca llegaba 0 el error y se seguia intentando acomodar, aumentamos el limite de error y se soluciono, despues de eso cambiaba de objetivo hacia una portería.

4.- Delimitación de la portería: En este caso usamos el poder dibujar objetos en la cámara para delimitar el rectángulo de la portería y tener marcada la zona.

5.- Resultado: Al final, nuestro equipo logró ganar por una serie de sucesos de muchísima suerte que se fueron dando.