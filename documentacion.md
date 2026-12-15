# Documentación técnica del proyecto

Este documento recoge la información técnica general del proyecto de **péndulo invertido autoequilibrado** (*self-balancing robot*), incluyendo la arquitectura del sistema, el diseño mecánico, la electrónica y el software implementado para el control del robot.

El objetivo principal del sistema es mantener el equilibrio de forma autónoma mediante un controlador **PD** (los programas se llaman PID, pero la acción integral está desactivada, con `Ki = 0`), capaz de corregir la inclinación del robot actuando sobre los motores en tiempo real.

---

## Arquitectura general del sistema

El robot implementa un sistema de control en lazo cerrado compuesto por las siguientes etapas:

1. **Captura de inclinación** mediante una unidad IMU (**MPU6050**).
2. **Estimación del ángulo** mediante un **filtro complementario**, que combina el acelerómetro y el giroscopio.
3. **Cálculo de la acción de control PD**.
4. **Actuación sobre los motores** para recuperar la posición vertical.

El flujo simplificado del sistema es el siguiente:

```txt
MPU6050
    ↓
Estimación del ángulo (filtro complementario)
    ↓
Control PD
    ↓
Driver TB6612FNG
    ↓
Motores
    ↓
Corrección de la inclinación
```

El sistema realiza un procesamiento continuo de los datos de inclinación y ajusta dinámicamente la velocidad de los motores para compensar perturbaciones y mantener la estabilidad.

---

## Diseño mecánico

La parte mecánica del robot se diseñó con el objetivo de obtener una estructura **compacta, ligera y estable**, favoreciendo un **centro de gravedad bajo** para mejorar el comportamiento dinámico del sistema.

El chasis fue modelado en **Fusion 360** y fabricado mediante **impresión 3D**, permitiendo adaptar la geometría a las necesidades específicas del proyecto y facilitar la integración de los componentes electrónicos.

Durante el desarrollo se realizaron distintas iteraciones del diseño para optimizar:

- Distribución del peso.
- Posicionamiento de la electrónica.
- Integración de motores y ruedas.
- Robustez estructural.
- Facilidad de ensamblaje.

El diseño final permite alojar de forma compacta todos los elementos del sistema, manteniendo un acceso sencillo a la electrónica y facilitando futuras modificaciones.

---

## Diseño electrónico

La electrónica del robot fue diseñada sobre una **PCB personalizada desarrollada en KiCad**, permitiendo integrar los distintos módulos del sistema en una única placa.

Los componentes principales utilizados son:

- **ESP32 DevKitC** → Unidad principal de control.
- **MPU6050** → Sensor IMU para estimación de inclinación.
- **TB6612FNG** → Driver de control de motores.
- **LM7805** → Regulación de tensión.
- Conectores de alimentación y motores.

El diseño electrónico se planteó con varios objetivos:

- Reducir el cableado del sistema.
- Mejorar la integración entre componentes.
- Facilitar el ensamblaje del robot.
- Incrementar la robustez del conjunto.

La PCB integra alimentación, control y conexiones de potencia necesarias para el funcionamiento autónomo del sistema.

---

## Diseño del software

El software del robot se ejecuta sobre una **ESP32**, encargándose de procesar la información procedente del sensor y aplicar la lógica de control necesaria para mantener el equilibrio.

Las funcionalidades principales implementadas son:

- Lectura del sensor **MPU6050**.
- Estimación del ángulo de inclinación mediante un **filtro complementario**.
- Implementación del **control PD discreto**.
- Generación de señales de control para los motores.
- Ajuste y depuración mediante monitor serie.

Durante el desarrollo se escribieron tres versiones del controlador:

- **Controlador original (PD con derivada filtrada):** la acción derivativa se obtiene directamente de la velocidad angular del giroscopio, suavizada con un filtro pasa-bajos. Es el que se usó en el robot, con `Kp = 10` y `Kd = 2`, ajustados de forma experimental.
- **PID directo:** calcula por separado las acciones proporcional, integral y derivativa, y las suma. La derivativa también sale de la velocidad angular filtrada del giroscopio (`-Kd·ω`), como en el original.
- **PID IIR:** el mismo PID escrito en forma incremental: cada salida es la anterior más los incrementos `Kp·(e[k] − e[k−1]) + Ki·T·e[k] − Kd·(ω[k] − ω[k−1])`, también con la velocidad angular del giroscopio.

En los dos últimos, `Ki` vale 0. Con `Ki = 0`, las tres versiones calculan la misma ley de control, `u = Kp·e − Kd·ω` (`e`: error del ángulo; `ω`: velocidad angular filtrada). En la forma incremental los valores anteriores se cancelan al ir sumando los incrementos, así que el resultado es el mismo, salvo diferencias mínimas por el redondeo de la coma flotante. Es decir, son tres implementaciones del mismo controlador: lo que cambia entre archivos es cómo está escrito el cálculo, no la ley que se aplica.

El bucle de control se ejecuta cada **5 ms** (200 Hz). Hay vídeos del robot con cada versión en la [página de fotos y vídeos](fotos.md), y el detalle de cada código en [`software/`](software/README.md).

La lógica simplificada del software es:

```txt
Lectura IMU
    ↓
Estimación de inclinación (filtro complementario)
    ↓
Cálculo PD
    ↓
Control de motores
    ↓
Corrección del equilibrio
```

---

## Problemas encontrados y soluciones

Como en cualquier prototipo, no todo salió bien a la primera. Estos son los dos problemas principales y cómo los resolvimos.

### Pines del ESP32 mal asignados en la PCB

Al montar la placa descubrimos, **comparando el diseño con el pinout del ESP32**, que habíamos asignado mal algunas salidas del ESP32 en la PCB.

![Pinout del ESP32 DevKitC](assets/pinout_esp32.jpeg)

Al contrastar la PCB (`Pendulo_Inverso.kicad_pcb`) con el pinout, vemos que **el fallo está en las dos líneas I2C del sensor**:

| Señal del MPU6050 | En la PCB va a | Pin I2C según el pinout (y el código final) |
|---|---|---|
| SCL | IO0 (pin 25 de la placa) | **GPIO22** (pin 36) |
| SDA | IO2 (pin 24 de la placa) | **GPIO21** (pin 33) |

El resto de conexiones van a pines válidos: las siete señales del driver de motores (PWMA, AIN1, AIN2, STBY, BIN1, BIN2 y PWMB, en IO32, IO33, IO25, IO26, IO27, IO14 e IO12), la alimentación de 3,3 V y 5 V y las masas. La huella del ESP32 también sigue el mismo orden de pines que la placa real.

> **Nota sobre AIN1 y AIN2:** en la PCB, AIN1 va a IO33 y AIN2 a IO25, pero el código declara `AIN1 = 25` y `AIN2 = 33`, es decir, al revés. AIN1 y AIN2 solo eligen el sentido de giro del motor A (el código pone uno en alto y el otro en bajo según el signo de la velocidad), así que este cruce solo invierte el sentido de giro de ese canal respecto a lo que indica el código. La velocidad (PWMA, IO32) no se ve afectada.

Además de no ser los pines I2C del pinout, **IO0 e IO2 son pines de arranque** (*strapping pins*) del ESP32: su nivel al encenderse decide cómo arranca la placa. En IO0, un *pull-up* corresponde al arranque normal, así que no es lo que da problemas. El problema es **IO2**, que tiene que estar en bajo (o sin conectar) para poder entrar en modo de programación: si la resistencia *pull-up* del módulo del MPU6050 lo mantiene en alto, puede impedir programar el ESP32.

Además, **PWMB va a IO12 (MTDI), que también es un pin de arranque**: si está en alto al encenderse, el ESP32 configura la memoria flash a 1,8 V y, en placas con flash de 3,3 V como la DevKitC, puede no arrancar. Hay que evitar que nada lo ponga en alto durante el arranque; en una siguiente versión de la PCB es más seguro usar otro pin para PWMB.

Como IO0/IO2 y GPIO21/GPIO22 están en la misma fila de pines del ESP32, lo arreglamos a mano sin fabricar otra placa:

1. **Cortamos las pistas** que iban a IO0 e IO2.
2. **Hicimos puentes con hilo de cobre** por la cara de abajo de la placa, a lo largo de esa fila, hasta GPIO22 y GPIO21.
3. **Cubrimos los hilos y las soldaduras con celo** para aislarlos y que no se movieran.

Con los puentes la placa funcionó correctamente. En el [vídeo del puente](assets/videos/puente_pcb.mp4) se ven los hilos bajo el celo. En una siguiente versión de la PCB habría que conectar SDA a GPIO21 y SCL a GPIO22 directamente en el diseño de KiCad.

### Pin del driver quemado

El robot funcionaba perfectamente, hasta que dejó de hacerlo: **un cortocircuito quemó una de las salidas del driver TB6612FNG**, la que movía una de las ruedas.

Lo pudimos arreglar gracias a cómo funciona un péndulo invertido. Las dos ruedas están en el mismo eje y, para corregir la inclinación, **siempre tienen que hacer lo mismo**: avanzar o retroceder a la vez y a la misma velocidad. El código ya lo hacía así, porque los dos motores reciben siempre la misma orden (`moverMotores(velocidad)`).

Así que **conectamos los dos motores a la salida del TB6612FNG que seguía funcionando** y el robot volvió a equilibrarse con normalidad. Así quedó el robot final: los dos motores en la misma salida del driver.

> **Lección aprendida:** como las dos ruedas siempre se mueven igual, para mantener el equilibrio basta con un solo canal del driver para los dos motores. Tener dos canales independientes sirve para que el robot pueda girar o para compensar diferencias entre los motores.

---

## Limitaciones

- **Alimentación del LM7805:** en la PCB, la pila de 4,5 V va a la entrada (VI) del LM7805, y su salida (VO) al pin de 5 V del ESP32. Un 7805 necesita unos 7 V a la entrada para dar 5 V estables, así que con 4,5 V no puede entregar 5 V: su salida queda por debajo de la tensión de la pila. Este documento no recoge qué tensión llegaba realmente al ESP32. Para corregirlo, se puede alimentar el regulador con una batería de más tensión (por ejemplo, una 2S de litio, de unos 7,4 V, teniendo en cuenta que esa misma tensión llega a los motores a través del driver) o usar un regulador de baja caída (LDO) de 3,3 V conectado al pin de 3,3 V del ESP32.
- **Sin encoders en las ruedas:** el robot solo mide la inclinación, no cuánto giran las ruedas. Por eso no controla su posición ni su velocidad, y se desplaza (deriva) mientras se equilibra.
- **Dos motores en un solo canal del driver:** después de la avería, los dos motores TT comparten un canal del TB6612FNG, que admite unos 1,2 A continuos por canal. Ese canal tiene que dar la corriente de los dos motores a la vez, y el robot ya no puede girar ni compensar diferencias entre las ruedas.

---

## Organización del repositorio

El proyecto se organiza en distintas carpetas para separar la documentación y facilitar el desarrollo:

```txt
Pendulo_Invertido/
│
├── README.md
├── LICENSE
├── costes.md
├── documentacion.md
├── fotos.md
│
├── assets/
├── electronica/
├── mecanica/
└── software/
```

Cada carpeta contiene información específica del proyecto:

- `electronica/` → Diseño PCB, esquemáticos y archivos de KiCad.
- `mecanica/` → Modelado 3D y archivos de fabricación.
- `software/` → Código fuente y pruebas del controlador.
- `assets/` → Recursos visuales del proyecto.
