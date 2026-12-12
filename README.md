<p align="center">
  <img src="assets/banner.svg" alt="Péndulo Invertido: robot autoequilibrado de dos ruedas" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Teor%C3%ADa_de_control-2025%2F26-9d4edd" alt="Teoría de control, curso 2025/26">
  <img src="https://img.shields.io/badge/equipo-2_personas-c77dff" alt="Equipo de 2 personas">
  <img src="https://img.shields.io/badge/ESP32-MPU6050-ff7ab6" alt="ESP32 y MPU6050">
  <img src="https://img.shields.io/badge/coste-%E2%89%88_20%2C60_%E2%82%AC-c77dff" alt="Coste de unos 20,60 €">
  <img src="https://img.shields.io/badge/licencia-MIT-5a2d82" alt="Licencia MIT">
</p>

<p align="center">
  <img src="assets/robot_ensamblado.jpeg" alt="Robot péndulo invertido ensamblado" width="420">
</p>

<p align="center">
  <b>Robot autoequilibrado de dos ruedas con ESP32 y control PID</b><br>
  Grado en Robótica · Escola Politécnica Superior de Enxeñaría (EPSE) · USC<br>
  Asignatura: <a href="https://www.usc.gal/es/estudios/grados/ingenieria-arquitectura/grado-robotica-2a-edicion/20252026/teoria-control-19946-19042-2-105704">Teoría de control</a> (curso 2025/2026)
</p>

<div align="center">

[Documentación técnica](documentacion.md) · [Costes (≈ 20,60 €)](costes.md) · [Fotos y vídeos](fotos.md) · [Código](software/README.md)

</div>

---

## 🤖 Descripción

Proyecto de la asignatura **Teoría de control** del Grado en Robótica.

Robot de dos ruedas que **se mantiene en equilibrio por sí solo**. Un sensor **MPU6050** mide la inclinación, un **filtro complementario** junta los datos del acelerómetro y del giroscopio, y un controlador **PD** (los programas se llaman PID, pero se usan con `Ki = 0`) que corre en una **ESP32** mueve los motores en tiempo real para devolver el robot a la vertical.

- **Electrónica:** PCB propia diseñada en KiCad y fabricada en JLCPCB.
- **Mecánica:** chasis modelado en Fusion 360 e impreso en 3D, con el centro de gravedad bajo.
- **Software:** tres implementaciones del mismo controlador (la original, la forma directa y la forma incremental), con `Kp = 10` y `Kd = 2`.
- **Coste:** unos **20,60 €** en materiales.

## 🔁 Cómo funciona

```txt
MPU6050 → Estimación del ángulo (filtro complementario) → PD → TB6612FNG → Motores
   ↑                                                                         │
   └──────────────────────────── corrección de la inclinación ←──────────────┘
```

| Controlador | Qué hace |
|---|---|
| [`03_PID_derivada_filtrada_original`](software/03_PID_derivada_filtrada_original/03_PID_derivada_filtrada_original.ino) | **El que usó el robot.** Un PD: la derivada sale del giroscopio, suavizada con un filtro pasa-bajos. `Kp = 10`, `Kd = 2`. |
| [`01_PID_directo`](software/01_PID_directo/01_PID_directo.ino) | PID en forma directa: suma por separado las acciones P, I y D. La D también sale del giroscopio filtrado, como en el original. |
| [`02_PID_IIR`](software/02_PID_IIR/02_PID_IIR.ino) | El mismo PID en forma incremental: cada salida es la anterior más los incrementos de P, I y D (la D, también con el giroscopio). |

Con `Ki = 0`, que es el valor que tienen 01 y 02, los tres calculan la misma ley de control, `u = Kp·e − Kd·ω` (`e`: error del ángulo; `ω`: velocidad angular filtrada del giroscopio). Son tres formas de escribir el mismo controlador; el detalle está en [`software/`](software/README.md).

El bucle de control se ejecuta cada **5 ms** (200 Hz). Hay vídeos del robot equilibrándose con cada versión en la [página de fotos y vídeos](fotos.md).

## 🧩 Problemas y soluciones

- **Salidas del ESP32 mal asignadas en la PCB:** al compararla con el pinout vimos que el SCL y el SDA del sensor iban a IO0 e IO2 en vez de a GPIO22 y GPIO21, los pines I2C. Cortamos las pistas, hicimos puentes con hilo de cobre hasta los pines correctos y los aislamos con celo.
- **Salida del driver quemada:** un cortocircuito quemó la salida del TB6612FNG de una de las ruedas. Como las dos ruedas están en el mismo eje y siempre hacen lo mismo, conectamos los dos motores a la salida que funcionaba, y el robot siguió equilibrándose.

Más detalles en la [documentación técnica](documentacion.md#problemas-encontrados-y-soluciones).

## 🔌 Hardware

| Componente | Función |
|---|---|
| ESP32 DevKitC | Microcontrolador principal |
| MPU6050 (GY-521) | IMU: acelerómetro y giroscopio |
| TB6612FNG | Driver de los motores |
| LM7805 | Regulador de tensión |
| 2 motores TT con ruedas | Tracción |
| Pila 3R12 de 4,5 V | Alimentación |

## 🧱 Del diseño al robot

| Esquemático (KiCad) | Diseño de la PCB | PCB fabricada | Montaje |
|---|---|---|---|
| ![Esquemático](assets/esquematico_kicad.jpg) | ![Diseño PCB](assets/pcb_diseno_kicad.jpeg) | ![PCB fabricada](assets/pcb_fabricada.jpeg) | ![Montaje](assets/montaje_componentes.jpeg) |

## 📁 Estructura del repositorio

```txt
Pendulo_Invertido/
├── README.md
├── LICENSE
├── documentacion.md   → Explicación técnica completa
├── costes.md          → Desglose de materiales y coste
├── fotos.md           → Fotos y vídeos del proceso
├── assets/            → Fotos, pinout del ESP32 y vídeos (assets/videos/)
├── electronica/       → Esquemático y PCB en KiCad
├── mecanica/          → Modelo 3D (.3mf) y G-code del chasis
└── software/          → Los tres controladores y pruebas de hardware (pruebas/)
```

## 🚀 Cómo usarlo

1. Instala en el Arduino IDE el **core de ESP32 versión 3.x**. Los controladores leen el MPU6050 directamente por I2C, así que no necesitan librerías externas.
2. Abre la carpeta del controlador que quieras de [`software/`](software/README.md), selecciona la placa **ESP32 Dev Module** y súbelo.
3. Para ajustar el controlador, cambia `Kp` y `Kd` al principio del código (por defecto `Kp = 10` y `Kd = 2`). `Ki` solo existe en 01 y 02, y vale `0`. Con el monitor serie puedes ver el ángulo mientras pruebas.
4. Si es la primera vez, usa antes los [programas de prueba](software/README.md#pruebas-de-hardware) para comprobar el sensor y los motores por separado.

## 👥 Equipo

| Integrante |
|---|
| **Carla Freire Muíño** · [@carlafreeire](https://github.com/carlafreeire) |
| **Noelia Castro Rodríguez** · [@liln0e](https://github.com/liln0e) |

## 📜 Licencia

Proyecto académico publicado bajo la [licencia MIT](./LICENSE).

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%">
</p>
