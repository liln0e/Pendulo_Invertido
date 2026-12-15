# Software del péndulo invertido

Código del **péndulo invertido autocontrolado** para un **ESP32 DevKitC**. Cada programa está en su propia carpeta, como pide el Arduino IDE.

## Controladores

Los tres usan el mismo sensor, los mismos motores, los mismos pines y el mismo periodo de control. **Solo cambia cómo está escrito el cálculo de la señal de salida.**

| Código | Qué hace |
|---|---|
| [`03_PID_derivada_filtrada_original`](03_PID_derivada_filtrada_original/03_PID_derivada_filtrada_original.ino) | **El controlador original del robot.** En realidad es un **PD**: la parte proporcional usa el error del ángulo, y la derivativa usa directamente la velocidad angular del giroscopio, suavizada con un filtro pasa-bajos para reducir el ruido. No tiene acción integral. |
| [`01_PID_directo`](01_PID_directo/01_PID_directo.ino) | **PID discreto en forma directa.** Calcula por separado la parte proporcional (`Kp` por el error), la integral (`Ki` por la suma de errores, con un límite) y la derivativa (`-Kd` por la velocidad angular filtrada del giroscopio, igual que en el original), y luego las suma. Es la versión más fácil de entender. |
| [`02_PID_IIR`](02_PID_IIR/02_PID_IIR.ino) | **PID en forma incremental (recursiva).** Cada ciclo parte de la salida anterior y le suma los incrementos `Kp·(e[k] − e[k−1]) + Ki·T·e[k] − Kd·(ω[k] − ω[k−1])`, donde `e` es el error del ángulo, `T` el periodo de muestreo y `ω` la velocidad angular filtrada del giroscopio. En el primer ciclo, y después de cada reinicio, calcula la salida directamente como `Kp·e − Kd·ω`. |

Las ganancias se ajustaron probando: **`Kp = 10`** y **`Kd = 2`**. Los controladores 01 y 02 tienen además `Ki`, pero vale `0`. Con `Ki = 0`, **los tres programas calculan la misma ley de control**:

`u = Kp·e − Kd·ω`

donde `e` es el error del ángulo con una zona muerta de ±0,1° alrededor de la vertical (dentro de la banda vale 0; fuera, `e = e_real − 0,1°·signo(e_real)`, así que no salta de golpe al salir de ella) y `ω` la velocidad angular filtrada. En el 02 también es así: al ir sumando los incrementos ciclo a ciclo, los valores anteriores se cancelan y queda la misma expresión; solo puede haber diferencias mínimas por el redondeo acumulado de la coma flotante. Por eso son **tres implementaciones del mismo controlador**: lo que cambia entre archivos es cómo está escrito el cálculo, no la ley que se aplica. Los tres convierten luego la salida en PWM de la misma forma.

### Parámetros comunes

- Periodo de control: **5 ms** (200 Hz).
- Ángulo estimado con un **filtro complementario** (acelerómetro y giroscopio), con calibración del giroscopio al arrancar (500 lecturas).
  - Filtro complementario: `θ[k] = 0,98·(θ[k−1] + ω[k]·Δt) + 0,02·atan2(a_y, a_z)`, con una constante de tiempo de unos 0,25 s.
  - Velocidad angular para la D, con un filtro pasa-bajos de primer orden: `ω_f[k] = ω_f[k−1] + 0,25·(ω[k] − ω_f[k−1])` (corte de unos 9 Hz a 200 Hz).
- Unidades: `e` en grados, `ω` en °/s y `u` en cuentas de PWM (±255), así que `Kp = 10` PWM/° y `Kd = 2` PWM/(°/s). PWM mínimo de ±2 y cambio máximo de 10 por ciclo.
- MPU6050 configurado a ±250 °/s y ±2 g, con su filtro interno de unos 44 Hz.
- PWM de **20 kHz** y 8 bits, con un límite al cambio de PWM entre ciclos para evitar tirones.
- Los motores se paran si el robot se inclina más de **50°**.
- Las dos ruedas reciben siempre la misma velocidad: `moverMotores(velocidad)`.

## Pruebas de hardware

En la carpeta `pruebas/` hay dos programas para comprobar cada parte por separado antes de cerrar el lazo de control:

- [`Prueba_ESP32_MPU6050`](pruebas/Prueba_ESP32_MPU6050/Prueba_ESP32_MPU6050.ino): comprueba la comunicación I2C con el sensor y muestra el *roll* y el *pitch* por el monitor serie. Sirve para ver hacia qué lado crece el ángulo al inclinar el robot con la mano. Usa la librería **Adafruit MPU6050**.
- [`Prueba_ESP32_TB6612FNG`](pruebas/Prueba_ESP32_TB6612FNG/Prueba_ESP32_TB6612FNG.ino): mueve los motores hacia delante y hacia atrás, y gira a cada lado, para comprobar el driver, el PWM y el sentido de giro de cada rueda.

## Pines (montaje final)

| Señal | GPIO | | Señal | GPIO |
|---|---|---|---|---|
| SDA (MPU6050) | 21 | | STBY | 26 |
| SCL (MPU6050) | 22 | | BIN1 | 27 |
| PWMA | 32 | | BIN2 | 14 |
| AIN1 | 25 | | PWMB | 12 |
| AIN2 | 33 | | | |

Estos son los pines que declara el código. En la PCB (KiCad), en cambio, **AIN1 va a IO33 y AIN2 a IO25**: el código los tiene al revés. AIN1 y AIN2 solo sirven para elegir el sentido de giro del motor A (el código pone uno en alto y el otro en bajo según el signo de la velocidad), así que este cruce solo invierte el sentido de giro de ese canal respecto a lo que indica el código. La velocidad (PWMA, GPIO32) no cambia.

## Requisitos

- Arduino IDE con el **core de ESP32 versión 3.x** (el código usa `ledcAttach`, de la API nueva).
- Los controladores leen el MPU6050 directamente por I2C con `Wire`, así que no necesitan librerías externas.
- Solo la prueba del sensor necesita **Adafruit MPU6050** y **Adafruit Unified Sensor**.

La arquitectura completa del sistema se explica en [`../documentacion.md`](../documentacion.md).
