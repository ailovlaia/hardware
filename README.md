# componentes y conexiones del ordenador

> [!NOTE]
> Apuntes de referencia basados en los contenidos de hardware y seguridad del currículo **IT Essentials** de [Cisco Networking Academy](https://netacad.com).

## Índice

* **Bloque I: Componentes principales del equipo**
  * [1. La placa base (Motherboard)](#1-la-placa-base-motherboard)
  * [2. Conectores y alimentación de la placa base](#2-conectores-y-alimentación-de-la-placa-base)
  * [3. Unidades de almacenamiento: HDD y SSD](#3-unidades-de-almacenamiento-hdd-y-ssd)
  * [4. Conectores de almacenamiento: IDE, PATA y SATA](#4-conectores-de-almacenamiento-ide-pata-y-sata)
  * [5. Conexiones M.2 y NVMe](#5-conexiones-m2-y-nvme)
  * [6. Ranuras de expansión PCI Express (PCIe)](#6-ranuras-de-expansión-pci-express-pcie)
  * [7. Bahías de expansión y unidades ópticas](#7-bahías-de-expansión-y-unidades-ópticas)
  * [8. Ventiladores y refrigeración](#8-ventiladores-y-refrigeración)
  * [9. La fuente de alimentación (PSU)](#9-la-fuente-de-alimentación-psu)
  * [10. Memoria RAM](#10-memoria-ram)
  * [11. Procesador (CPU)](#11-procesador-cpu)

* **Bloque II: Montaje y seguridad eléctrica**
  * [12. Conexiones del panel frontal de la caja](#12-conexiones-del-panel-frontal-de-la-caja)
  * [13. ESD y protección de los componentes](#13-esd-y-protección-de-los-componentes)
  * [14. Conexión a tierra y protección eléctrica](#14-conexión-a-tierra-y-protección-eléctrica)
  * [15. Seguridad contra incendios: método P-A-S-S](#15-seguridad-contra-incendios-método-p-a-s-s)

* **Bloque III: Resumen rápido**
  * [16. Resumen de conectores importantes](#16-resumen-de-conectores-importantes)

* **Bloque IV: Evolución y arquitectura**
  * [17. Evolución histórica del almacenamiento: HDD y SSD](#17-evolución-histórica-del-almacenamiento-hdd-y-ssd)
  * [18. Evolución de las conexiones de red: Ethernet y WiFi](#18-evolución-de-las-conexiones-de-red-ethernet-y-wifi)
  * [19. Arquitectura de la placa base: Northbridge y Southbridge](#19-arquitectura-de-la-placa-base-northbridge-y-southbridge)
  * [20. BIOS y UEFI: evolución del firmware](#20-bios-y-uefi-evolución-del-firmware)

* **Bloque V: Gráficos y conectividad externa**
  * [21. Tarjeta gráfica (GPU) y puertos externos](#21-tarjeta-gráfica-gpu-y-puertos-externos)

---

# Bloque I: Componentes principales del equipo

## 1. La placa base (Motherboard)

La **placa base** es el circuito principal del ordenador. Es el componente que conecta todos los elementos del equipo y permite que se comuniquen entre sí. En ella se instalan o conectan el procesador, la memoria RAM, las unidades de almacenamiento, la tarjeta gráfica y otros dispositivos.

### Componentes principales de la placa base

- **Socket del procesador (CPU):** Zócalo donde se instala el procesador.
- **Ranuras RAM (DIMM):** Espacios donde se instalan los módulos de memoria RAM, principalmente DDR4 o DDR5.
- **Ranuras PCI Express (PCIe):** Permiten instalar tarjetas gráficas, tarjetas de sonido o tarjetas de red.
- **Conectores SATA:** Permiten conectar discos duros HDD, SSD SATA y unidades ópticas.
- **Ranuras M.2:** Permiten instalar SSD directamente sobre la placa base.
- **Conector ATX de 24 pines:** Recibe la alimentación principal de la placa base.
- **Conector EPS de CPU:** Proporciona alimentación al procesador.
- **Conectores de ventiladores:** Permiten conectar los ventiladores de la caja y del procesador.
- **Conectores USB internos:** Conectan los puertos USB delanteros de la caja.
- **Conector de audio frontal:** Permite conectar las entradas y salidas de audio delanteras.
- **Conectores del panel frontal:** Conectan los botones de encendido y reinicio y los indicadores luminosos.

### Otros elementos importantes

- **Chipset:** Controla y organiza la comunicación entre diferentes dispositivos y funciones de la placa base.
- **BIOS/UEFI:** Firmware que inicializa el hardware y permite configurar el equipo antes de iniciar el sistema operativo.
- **Pila CMOS:** Mantiene determinados ajustes del firmware y el reloj cuando el ordenador está desconectado.
- **VRM:** Circuito encargado de regular y adaptar el suministro eléctrico que recibe el procesador y otros componentes.
- **Disipadores:** Ayudan a evacuar el calor generado por componentes como los VRM o las unidades M.2.

---

## 2. Conectores y alimentación de la placa base

La placa base necesita recibir energía de la fuente de alimentación para funcionar. Los principales conectores son:

| Conector | Función |
|---|---|
| ATX de 24 pines | Alimentación principal de la placa base. |
| EPS de 8 pines (4+4) | Alimentación del procesador. |
| PCIe de 6/8 pines | Alimentación adicional de tarjetas gráficas. |
| SATA Power de 15 pines | Alimentación de discos y unidades SATA. |
| Conectores de ventilador | Alimentación y control de los ventiladores. |

> [!IMPORTANT]
> El conector ATX de 24 pines no alimenta por sí solo todos los componentes. El procesador y algunas tarjetas gráficas necesitan conexiones adicionales.

---

## 3. Unidades de almacenamiento: HDD y SSD

Los dispositivos de almacenamiento permiten guardar el sistema operativo, programas y archivos.

### HDD (Hard Disk Drive)

Es un disco duro mecánico que almacena información mediante platos magnéticos giratorios y cabezales de lectura y escritura.

- Tiene partes mecánicas móviles.
- Suele ofrecer mayor capacidad por un precio inferior.
- Es más lento que un SSD.
- Es sensible a golpes y movimientos mientras está funcionando.

### SSD (Solid State Drive)

Es una unidad de almacenamiento que utiliza memoria flash NAND y no tiene partes mecánicas móviles.

- Mayor velocidad de lectura y escritura que un HDD tradicional.
- Menor tiempo de acceso a los datos.
- Menor consumo energético en general.
- Mayor resistencia a vibraciones y movimientos.

Existen principalmente dos formatos:

- **SSD SATA de 2,5 pulgadas:** Tiene un formato similar al de algunos discos duros de portátil. Se conecta mediante un cable SATA de datos y otro de alimentación SATA. Su velocidad está limitada por la interfaz SATA.
- **SSD M.2:** Es una unidad compacta que se instala directamente en una ranura M.2. No necesita cables de datos ni alimentación. Puede utilizar la interfaz SATA o PCI Express (PCIe). Los SSD M.2 NVMe utilizan PCIe y suelen alcanzar velocidades superiores a los SSD SATA.

> [!IMPORTANT]
> M.2 es un formato físico, mientras que NVMe es un protocolo de comunicación. No todos los SSD M.2 son NVMe.

---

## 4. Conectores de almacenamiento: IDE, PATA y SATA

A lo largo de los años han cambiado las conexiones utilizadas para comunicar los discos duros y las unidades ópticas con la placa base.

### IDE / PATA

IDE (Integrated Drive Electronics) es el nombre tradicional de una interfaz de almacenamiento que se conoce también como ATA paralelo o PATA.

- Utilizaba un cable plano y ancho, normalmente de 40 u 80 conductores.
- Permitía conectar hasta dos dispositivos en un mismo canal.
- Los dispositivos podían configurarse como maestro (Master) y esclavo (Slave).
- Se utilizaba para conectar discos duros y unidades ópticas.
- Ha quedado prácticamente obsoleto en los ordenadores actuales.

### SATA

SATA (Serial ATA) sustituyó a PATA y se convirtió en el estándar habitual para conectar unidades de almacenamiento.

- Utiliza cables mucho más pequeños y estrechos.
- Cada dispositivo tiene su propia conexión de datos.
- Permite conectar discos HDD, SSD SATA y unidades ópticas compatibles.
- Es más sencillo de instalar y organizar dentro de la caja.

Las principales generaciones son:

| Versión | Velocidad teórica de transferencia |
|---|---:|
| SATA I | 1,5 Gbit/s |
| SATA II | 3 Gbit/s |
| SATA III | 6 Gbit/s |

### Diferencia entre los conectores SATA

Una unidad SATA utiliza dos conexiones independientes:

- **SATA Data:** Conector de 7 pines que transmite los datos entre la unidad y la placa base.
- **SATA Power:** Conector de 15 pines que proporciona alimentación desde la fuente.

Una unidad SSD SATA de 2,5 pulgadas y un HDD SATA de 3,5 pulgadas utilizan este mismo tipo de conexiones. Las unidades ópticas SATA, como los lectores y grabadores de DVD, también utilizan conexiones SATA de datos y alimentación.

---

## 5. Conexiones M.2 y NVMe

Los SSD modernos han evolucionado hacia formatos más compactos y rápidos.

### M.2

Es un formato de conexión que permite instalar unidades directamente en la placa base.

- No necesita cables.
- Ocupa muy poco espacio.
- Facilita una instalación más limpia.
- Puede utilizar diferentes interfaces, dependiendo de la unidad y de la placa base.

### NVMe

NVMe (Non-Volatile Memory Express) es un protocolo diseñado para aprovechar la velocidad de las unidades de memoria flash mediante PCI Express.

Los SSD M.2 NVMe pueden utilizar diferentes generaciones de PCIe:

- PCIe 3.0.
- PCIe 4.0.
- PCIe 5.0.

Cuanto mayor es la generación y el número de carriles utilizados, mayor puede ser la velocidad de transferencia.

> [!NOTE]
> **Diferencia clave:**
> - **SATA** es una interfaz de conexión.
> - **PCIe** es un bus de comunicación.
> - **M.2** es un formato físico.
> - **NVMe** es un protocolo de comunicación utilizado habitualmente sobre PCIe.

---

## 6. Ranuras de expansión PCI Express (PCIe)

PCI Express es una interfaz que permite conectar tarjetas de expansión a la placa base. Se utiliza principalmente para tarjetas gráficas, tarjetas de red, tarjetas de sonido y otros dispositivos.

Existen cuatro tamaños habituales de ranura:

| Ranura | Característica |
|---|---|
| PCIe x1 | Ranura corta, utilizada para tarjetas pequeñas. |
| PCIe x4 | Ofrece cuatro carriles de comunicación. |
| PCIe x8 | Ofrece ocho carriles de comunicación. |
| PCIe x16 | Ranura larga, utilizada habitualmente para tarjetas gráficas. |

La letra `x` indica el número de carriles de comunicación disponibles. Una ranura PCIe x16 puede tener una longitud física x16, pero eso no significa necesariamente que funcione eléctricamente con 16 carriles.

> [!IMPORTANT]
> PCIe también tiene diferentes generaciones (3.0, 4.0, 5.0, etc.). Cada nueva generación aumenta la velocidad de transferencia por carril.

---

## 7. Bahías de expansión y unidades ópticas

Las bahías son los espacios de la caja del ordenador destinados a instalar determinados componentes. Las más conocidas son:

- **Bahía de 5,25 pulgadas:** Se utilizaba principalmente para instalar unidades ópticas, como lectores y grabadores de CD, DVD y Blu-ray.
- **Bahía de 3,5 pulgadas:** Se utiliza habitualmente para discos duros HDD.
- **Bahía o soporte de 2,5 pulgadas:** Se utiliza para instalar SSD SATA y discos duros de formato pequeño.

En los ordenadores modernos las unidades ópticas son cada vez menos habituales y muchas cajas ya no incluyen bahías externas de 5,25 pulgadas. Los SSD M.2 no necesitan una bahía de almacenamiento convencional, ya que se instalan directamente en la placa base.

---

## 8. Ventiladores y refrigeración

Los ventiladores permiten mover el aire dentro de la caja y evacuar el calor generado por los componentes.

Los principales elementos de refrigeración son:

- Ventilador del procesador (CPU Fan).
- Ventiladores de la caja (Case Fans).
- Ventiladores de la tarjeta gráfica.
- Disipadores de calor.
- Sistemas de refrigeración líquida.

### Conectores de ventiladores

- **Ventilador de 3 pines:** Alimentación, Tierra y señal de lectura de revoluciones (RPM). Normalmente permite regular la velocidad mediante control de voltaje DC.
- **Ventilador de 4 pines (PWM):** Alimentación, Tierra, señal de lectura de revoluciones y señal PWM para controlar la velocidad mediante pulsos.

### Refrigeración de la caja

Una distribución habitual consiste en:

- Ventiladores delanteros: Introducen aire fresco.
- Ventiladores traseros: Expulsan aire caliente.
- Ventiladores superiores: Ayudan a evacuar el aire caliente.

El objetivo es mantener una circulación de aire adecuada y evitar que los componentes alcancen temperaturas excesivas.

---

## 9. La fuente de alimentación (PSU)

La fuente de alimentación es el componente encargado de transformar la corriente alterna (CA) de la red eléctrica en corriente continua (CC) con los voltajes que necesita el ordenador.

Los voltajes principales utilizados son:

- +12 V
- +5 V
- +3,3 V

### Conectores principales

- **ATX de 24 pines:** Alimenta la placa base.
- **EPS de 4+4 pines:** Alimenta el procesador.
- **PCIe de 6+2 pines:** Alimenta determinadas tarjetas gráficas.
- **12V-2x6:** Conector moderno de alimentación para tarjetas gráficas de alto consumo.
- **SATA Power:** Alimenta discos duros, SSD SATA y unidades ópticas.
- **Molex de 4 pines:** Conector antiguo que todavía puede aparecer en algunos ventiladores y accesorios.

### Tipos de fuente según su formato

- **ATX:** Formato habitual en ordenadores de sobremesa.
- **SFX:** Formato más pequeño utilizado en equipos compactos.
- **TFX:** Formato alargado y estrecho utilizado en determinadas cajas de tamaño reducido.

### Tipos de fuente según sus cables

- **No modular:** Todos los cables están unidos a la fuente.
- **Semimodular:** Algunos cables son fijos y otros se pueden conectar o retirar.
- **Modular:** Permite conectar únicamente los cables necesarios.

### Certificación 80 PLUS

Es una certificación relacionada con la eficiencia energética de las fuentes de alimentación. Sus categorías más conocidas son:

- 80 PLUS.
- Bronze.
- Silver.
- Gold.
- Platinum.
- Titanium.

> [!TIP]
> Una mayor eficiencia significa que la fuente aprovecha mejor la energía eléctrica y pierde menos energía en forma de calor, aunque no indica por sí sola la calidad general de construcción de una fuente.

---

## 10. Memoria RAM

La memoria RAM es una memoria temporal que almacena los datos y programas que el procesador necesita utilizar mientras el ordenador está funcionando.

- **Es volátil:** Pierde su contenido cuando se apaga el equipo.
- **Acceso rápido:** Permite acceder rápidamente a los datos.
- **Rendimiento:** Influye en la fluidez general y multitarea del ordenador.
- **Instalación:** Se instala en las ranuras DIMM de la placa base en equipos de sobremesa (SO-DIMM en portátiles).

Las generaciones más habituales en ordenadores modernos son DDR4 y DDR5. No son intercambiables: la placa base debe ser compatible con la generación correspondiente. También es importante aprovechar el Dual Channel, que permite utilizar dos módulos de memoria compatibles en paralelo para aumentar el ancho de banda disponible.

---

## 11. Procesador (CPU)

La CPU (Central Processing Unit) es el componente encargado de ejecutar instrucciones y realizar operaciones. Sus funciones principales son:

- Ejecutar programas.
- Realizar operaciones matemáticas y lógicas.
- Coordinar diferentes tareas del sistema.
- Comunicarse con la memoria RAM y otros componentes.

### Conceptos importantes

- **Núcleos (Cores):** Unidades de procesamiento físicas dentro del procesador.
- **Hilos (Threads):** Procesos de ejecución simultáneos que puede gestionar el procesador.
- **Frecuencia (GHz):** Indica la velocidad de ciclos de funcionamiento del procesador.
- **Caché:** Memoria interna de altísima velocidad que permite acceder rápidamente a datos utilizados con frecuencia.

El procesador necesita siempre un sistema de refrigeración, compuesto por un disipador y un ventilador o un sistema de refrigeración líquida.

---

# Bloque II: Montaje y seguridad eléctrica

## 12. Conexiones del panel frontal de la caja

La parte delantera de la caja suele incluir botones, indicadores luminosos y puertos de conexión. Estos elementos se conectan a la placa base mediante pequeños cables.

Los conectores habituales son:

- **Power SW:** Botón de encendido.
- **Reset SW:** Botón de reinicio.
- **Power LED:** Indicador luminoso de encendido.
- **HDD LED:** Indicador de actividad del almacenamiento.
- **USB Header:** Conexión de los puertos USB delanteros.
- **HD AUDIO:** Conexión de los auriculares y micrófono delanteros.

> [!NOTE]
> Los conectores Power SW y Reset SW son interruptores simples y no tienen polaridad. Los LED sí deben conectarse respetando la polaridad positiva (+) y negativa (-) indicada por el fabricante.

---

## 13. ESD y protección de los componentes

ESD significa Electrostatic Discharge (descarga electrostática). Se produce cuando la electricidad estática acumulada en una persona u objeto se descarga al entrar en contacto con otro elemento. Puede dañar componentes electrónicos sensibles, como la memoria RAM, el procesador o la placa base.

Para evitarlo:

- Utilizar una pulsera antiestática correctamente conectada a un punto de referencia de tierra adecuado.
- Manipular los componentes por los bordes.
- Evitar tocar los contactos metálicos o pines.
- Trabajar sobre una superficie adecuada (alfombrilla antiestática).
- Mantener los componentes en sus bolsas antiestáticas hasta el momento de utilizarlos.

> [!WARNING]
> Antes de manipular el interior del ordenador, el equipo debe estar completamente apagado y desconectado de la red eléctrica.

---

## 14. Conexión a tierra y protección eléctrica

La conexión a tierra es una medida de seguridad que permite proporcionar un camino de baja impedancia para las corrientes de defecto. Su función es ayudar a evitar que las partes metálicas accesibles de un equipo alcancen tensiones peligrosas cuando se produce un fallo eléctrico.

También existen dispositivos de protección eléctrica:

- **Supresor de sobretensiones:** Protege los equipos frente a determinados picos de tensión puntuales.
- **UPS (SAI):** Proporciona alimentación temporal mediante baterías cuando falla la corriente eléctrica.
- **SPS:** Sistema de alimentación de reserva que proporciona energía de respaldo mediante una fuente alternativa.

> [!CAUTION]
> Estos dispositivos complementan la seguridad del equipo, pero no sustituyen a una instalación eléctrica segura ni a una conexión a tierra adecuada.

---

## 15. Seguridad contra incendios: método P-A-S-S

P-A-S-S es una regla mnemotécnica en inglés que explica cuatro acciones básicas para utilizar un extintor:

- **P — Pull:** Tirar de la anilla de seguridad.
- **A — Aim:** Apuntar hacia la base del fuego.
- **S — Squeeze:** Presionar la maneta.
- **S — Sweep:** Realizar un movimiento de barrido de lado a lado.

> [!CAUTION]
> Utiliza siempre un extintor adecuado para el tipo de fuego (por ejemplo, clase C o CO₂ para equipos eléctricos). Si existe peligro, evacúa la zona y avisa a los servicios de emergencia. La seguridad personal siempre tiene prioridad.

---

# Bloque III: Resumen rápido

## 16. Resumen de conectores importantes

| Conector | Uso principal |
|---|---|
| ATX 24 pines | Alimentación de placa base. |
| EPS 4+4 pines | Alimentación de CPU. |
| PCIe 6+2 pines | Alimentación de GPU. |
| 12V-2x6 | Alimentación moderna de GPU. |
| SATA Data 7 pines | Transmisión de datos. |
| SATA Power 15 pines | Alimentación de unidades SATA. |
| IDE/PATA | Conexión antigua de almacenamiento. |
| M.2 | Instalación de SSD en placa base. |
| PCIe x1/x4/x8/x16 | Tarjetas de expansión. |
| DIMM | Instalación de memoria RAM. |
| CPU FAN 3/4 pines | Conexión del ventilador del procesador. |
| USB Header | Puertos USB delanteros. |
| HD AUDIO | Audio frontal de la caja. |
| Molex 4 pines | Alimentación de accesorios antiguos. |

---

# Bloque IV: Evolución y arquitectura

## 17. Evolución histórica del almacenamiento: HDD y SSD

Los discos duros mecánicos (HDD) fueron durante décadas el sistema de almacenamiento habitual en los ordenadores personales. Con la llegada de las memorias flash NAND y la evolución de los SSD, comenzó una transición hacia unidades más rápidas y sin partes mecánicas.

### Cronología de adopción de los SSD

- **2006:** Aparecen algunos de los primeros ordenadores de consumo con almacenamiento SSD.
- **2007-2009:** Empiezan a aparecer SSD SATA de 2,5 pulgadas en portátiles y equipos de gama alta.
- **2010-2012:** Su popularidad aumenta gracias a la reducción de precios y al incremento de capacidad. Empiezan a utilizarse como unidad principal para instalar el sistema operativo.
- **2013-2016:** Se extiende su utilización en ordenadores de sobremesa y portátiles. Los SSD comienzan a convertirse en una opción habitual de fábrica.
- **2017 en adelante:** Los SSD pasan a ser el estándar como almacenamiento principal de los equipos nuevos y se extiende el formato M.2 NVMe.

> [!NOTE]
> No existe un año exacto en el que los SSD sustituyeran por completo a los HDD. La transición fue progresiva y actualmente ambos conviven: los SSD destacan por su velocidad y los HDD siguen siendo rentables para almacenar grandes volúmenes de datos fríos.

---

## 18. Evolución de las conexiones de red: Ethernet y WiFi

Durante muchos años, los ordenadores se conectaban a las redes mediante cables Ethernet (normalmente con conectores RJ45), tecnología que sigue siendo muy utilizada por su estabilidad y baja latencia. Con la llegada del WiFi, los dispositivos comenzaron a conectarse de forma inalámbrica mediante ondas de radio.

### Evolución del estándar WiFi (IEEE 802.11)

- **1997:** Se publica el primer estándar IEEE 802.11 para redes inalámbricas.
- **1999:** Aparecen 802.11a y 802.11b, y comienza la comercialización del WiFi para el mercado de consumo.
- **2003:** Aparece 802.11g, que mejora considerablemente la velocidad.
- **2009:** Llega 802.11n (WiFi 4). Mejora la velocidad y la cobertura mediante tecnologías como MIMO.
- **2013:** Aparece 802.11ac (WiFi 5).
- **2019:** Comienza la comercialización de WiFi 6 (802.11ax).

Durante los años 2000, el WiFi empezó a extenderse con la popularización de los portátiles. A partir de 2009, con WiFi 4, se convirtió en una alternativa práctica para el uso diario. Hoy en día, el WiFi domina en movilidad, mientras que Ethernet sigue siendo imprescindible en servidores, centros de datos y puestos fijos que exigen máxima estabilidad.

---

## 19. Arquitectura de la placa base: Northbridge y Southbridge

En las placas base de generaciones anteriores, la comunicación entre el procesador, la memoria RAM y los periféricos se organizaba mediante dos circuitos principales que formaban parte del chipset:

- **Northbridge (puente norte):** Gestionaba las comunicaciones de mayor velocidad: comunicación entre CPU y memoria RAM, tarjeta gráfica (AGP o PCIe) y enlace con el Southbridge.
- **Southbridge (puente sur):** Gestionaba las comunicaciones con los dispositivos de entrada/salida más lentos: puertos USB, SATA, IDE, PCI, audio, red y firmware.

### ¿Por qué desaparecieron?

Entre finales de los años 2000 y principios de los 2010, muchas funciones del Northbridge (controlador de memoria RAM, carriles PCIe principales y gráficos integrados) se integraron directamente dentro del propio procesador (CPU) para reducir latencias. Intel introdujo el Platform Controller Hub (PCH) para asumir las funciones restantes del Southbridge.

> [!IMPORTANT]
> El chipset no ha desaparecido. En las placas actuales el controlador de memoria y los carriles principales están en la CPU, mientras que el chipset (PCH) gestiona los puertos USB, SATA y ranuras secundarias.

---

## 20. BIOS y UEFI: evolución del firmware

La BIOS y UEFI son sistemas de firmware encargados de inicializar el hardware y preparar el ordenador para arrancar el sistema operativo.

### BIOS (Basic Input/Output System)

Firmware tradicional de los ordenadores personales durante décadas. Realiza el proceso POST (Power-On Self-Test), comprueba el hardware básico y busca un dispositivo de arranque.

### UEFI (Unified Extensible Firmware Interface)

Tecnología moderna que sustituye progresivamente a la BIOS tradicional. Ofrece una interfaz gráfica más avanzada, soporte para discos de más de 2 TB mediante GPT, tiempos de arranque más rápidos y funciones de seguridad como Secure Boot.

### Cronología de UEFI

- **2000:** Intel desarrolla EFI como evolución del sistema de arranque tradicional.
- **2005:** Se crea el UEFI Forum y se publica la especificación UEFI.
- **2008-2011:** Empieza a extenderse en los ordenadores personales.
- **2012:** Con la llegada de Windows 8, UEFI y Secure Boot se generalizan en los equipos nuevos.

> [!NOTE]
> Aunque el firmware actual es técnicamente UEFI, sigue siendo habitual que fabricantes y usuarios llamen coloquialmente «BIOS» al menú de configuración de la placa base.

---

# Bloque V: Gráficos y conectividad externa

## 21. Tarjeta gráfica (GPU) y puertos externos

La GPU (Graphics Processing Unit) es el componente encargado de procesar los gráficos y enviar la señal de vídeo al monitor. Puede estar integrada en el propio procesador (iGPU) o instalarse como una tarjeta de expansión dedicada en una ranura PCIe x16.

### Puertos de salida de vídeo habituales

- **HDMI:** Transmite vídeo y audio digital de alta definición; estándar en monitores y televisores.
- **DisplayPort (DP):** Interfaz digital de alto ancho de banda muy habitual en monitores de ordenador.
- **USB-C (con modo DisplayPort Alt Mode):** Permite transmitir vídeo, datos y energía en un mismo cable, frecuente en portátiles.
- **DVI y VGA:** Conectores más antiguos (analógico en el caso de VGA) en desuso en equipos modernos.

### Puertos externos de periféricos (Panel trasero E/S)

- **USB (Tipo A y Tipo C):** Conexión estándar para periféricos (teclado, ratón, impresoras, almacenamiento externo).
- **RJ45 (Ethernet):** Puerto de red cableada.
- **Jacks de audio (3,5 mm):** Conexiones analógicas para altavoces, auriculares y micrófono.

---
