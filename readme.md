# Hackbadge R1A

Hackbadge R1A es una insignia electrónica programable pensada para talleres y eventos de thebadg.es. El diseño está centrado en un módulo **ESP32-C3 SuperMini (through-hole)**, iluminación RGB addressable y un conjunto de botones que permiten crear experiencias interactivas sin añadir hardware extra.

## Características principales del hardware

- **Control principal:** ESP32-C3 SuperMini, compatible con Wi-Fi 2.4 GHz y Bluetooth LE, expuesto mediante cabeceras de 2.54 mm para facilitar reemplazos o pruebas rápidas.
- **Iluminación:** 4 × LEDs WS2812B (PLCC4 5 × 5 mm) conectados en cadena y alimentados desde un riel de 5 V protegido; la línea de datos está etiquetada como `LED`.
- **Interacción física:** Hasta 5 botones táctiles tipo Omron B3FS (`PB_UP`, `PB_DOWN`, `PB_LEFT`, `PB_RIGHT`, `RETURN`) y un interruptor SPDT JS202011AQN (`SW6`) para encendido general.
- **Alimentación flexible:** Portapilas Keystone 2479 (3 × AAA) con doble diode Schottky 1N5819 y regulador AMS1117-3.3, lo que permite disponer simultáneamente de rieles `+5V` (para LEDs) y `+3V3` (lógica).
- **Expansión y depuración:** Cabeceras J1 (1 × 4) y J2 (2 × 4) que sacan buses `I2C_SDA/SCL`, `SPI_MOSI/MISO/SCK/CSn`, líneas `GDO0/GDO2` pensadas para módulos sub-GHz y la línea `LED`. Diversos testpoints (TP1–TP4) permiten pinchar alimentación y señales críticas sin soldar cables.
- **Bibliotecas propias:** Carpeta `kicad/lib/` con símbolos y footprints específicos (ESP32-C3 SuperMini, displays OLED, logos) para mantener coherencia gráfica entre revisiones.

## Contenido del repositorio

- `kicad/hackbat_taller.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: proyecto KiCad 8/9 (formato 20250114) listo para edición.
- `kicad/gerber/`: fabricación lista (F/B Copper, Soldermask, Silkscreen, Pastas y archivos de taladro PTH/NPTH).
- `kicad/lib/`: bibliotecas locales de símbolos, footprints y logotipos.
- `kicad/fp-lib-table` y `kicad/sym-lib-table`: referencias a las bibliotecas internas del proyecto.
- `kicad/hackbat_taller-backups/`: copias automáticas generadas por KiCad (útiles si deseas rastrear cambios rápidos durante un taller).

## Flujo de trabajo recomendado con KiCad

1. Clona este repositorio y abre `hackbat_taller.kicad_pro` con **KiCad 8.0 nightly o superior** (las versiones previas no entienden el formato 20250114).
2. Ve a `Preferencias → Administrar bibliotecas simbólicas/de footprint` y verifica que las rutas relativas apuntan a `kicad/lib/`.
3. Revisa el esquema (`hackbat_taller.kicad_sch`) para validar conexiones o adaptar la badge a tu evento (logos, numeración de pines, etc.).
4. En PCB Editor ejecuta DRC y actualiza el enrutado cuando hagas cambios de botones o conectores.
5. Exporta manufactura si modificas la placa. Puedes usar KiCad GUI o la CLI:

   ```bash
   kicad-cli pcb export gerbers kicad/hackbat_taller.kicad_pcb --output gerbers_r1a
   kicad-cli pcb export drill kicad/hackbat_taller.kicad_pcb --output gerbers_r1a
   ```

6. Empaqueta los archivos resultantes (incluyendo `.gbrjob` y `.drl`) antes de enviarlos a tu fabricante preferido.

## Fabricación y montaje

- Los Gerbers oficiales de la revisión R1A están en `kicad/gerber/`. Incluyen capas F/B Copper, máscara, serigrafía, pastas y taladros (`hackbat_taller-PTH.drl`, `hackbat_taller-NPTH.drl`).
- Se recomienda ensamblar primero los componentes SMD (WS2812B, resistencias 0603 de 4k7, capacitores de 100 nF) y luego los THT (diodos DO-41, interruptor, portapilas).
- El regulador AMS1117-3.3 (SOT-223) requiere disipación básica; deja cobre libre alrededor si haces modificaciones.
- Los botones B3FS y el SPDT son montados en el frontal para interacción; verifica su orientación respecto a la serigrafía.
- Los testpoints permiten inyectar 5 V o 3.3 V durante pruebas sin usar el portapilas.

## Programación y pruebas

- El ESP32-C3 SuperMini se puede programar a través de su USB nativo o desde los testpoints/cabeceras. Para flasheo directo:

  ```bash
  esptool.py --chip esp32c3 --port /dev/ttyACM0 --baud 460800 write_flash 0x0 firmware.bin
  ```

  Ajusta puerto y `firmware.bin` según tu aplicación.
- Las entradas `PB_*` usan resistencias de 4k7 como pull-ups/pull-downs, por lo que puedes mapearlas directamente en el firmware como GPIOs con interrupciones.
- La línea `LED` alimenta la cadena WS2812B; recuerda configurar `RMT` o `I2S` en el ESP32-C3 a 800 kHz.
- Los buses I²C y SPI están presentes en la cabecera J2, lo que facilita agregar sensores, pantallas o radios (p. ej. CC1101 usando `GDO0/GDO2`).

## Lista parcial de materiales (BOM)

| Bloque              | Referencias aproximadas | Descripción / huella                               |
|---------------------|-------------------------|----------------------------------------------------|
| MCU                 | U1 – ESP32-C3 SuperMini | Módulo TH 2.54 mm (Wi-Fi + BLE).                   |
| Regulador           | U2 – AMS1117-3.3        | LDO SOT-223, entrada 5 V, salida 3.3 V.            |
| LEDs addressable    | D1–D4 – WS2812B         | RGB PLCC4 5×5 mm, cadena única.                    |
| Botones direccionales | SW1–SW5 – SW_Push     | Botones B3FS SMD para UP/DOWN/LEFT/RIGHT/RETURN.   |
| Interruptor general | SW6 – SPDT               | CK JS202011AQN, palanca para encendido.            |
| Diodos de protección| D1–D2 – 1N5819           | Schottky DO-41 para protección/reducción de caída. |
| Portapilas          | BT1 – Keystone 2479      | 3×AAA, montaje trasero.                            |
| Resistencias pull-up| R1–R6 – 4k7 0603         | Pull-ups para I²C/botones y atenuación LED.        |
| Capacitores         | C1–C3 – 100 nF 0603      | Desacoplo en rieles de 3.3 V y 5 V.                |

*(Los nombres exactos pueden cambiar según cómo etiquetes cada bloque en KiCad, pero la tabla resume los componentes críticos del esquema R1A.)*

