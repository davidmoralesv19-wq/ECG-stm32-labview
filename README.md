# ECG-stm32-labview

Sistema de adquisición, acondicionamiento y procesamiento digital de señales ECG con INA128, ADS1115, STM32 y LabVIEW.

Proyecto final del curso de Procesamiento Digital de Señales. Universidad Nacional de Piura, Escuela de Ingeniería Electrónica y Telecomunicaciones. Piura, Perú. Diciembre 2026.

**Integrantes:** Chapilliquen Prado Bernardo Geanpier, Morales Vilchez José David, Chero Suarez Donald, Ipanaque Silva Brayan.

**Docente:** Ing. Carmen Aguirre Roosebelt Yonatan.

> Alcance: prototipo académico. No es un electrocardiógrafo validado para uso clínico. Las pruebas deben hacerse con fuente de prueba y sin electrodos sobre una persona mientras no se verifiquen aislamiento, corrientes de fuga y protección.

## 1. Descripción general

La señal ECG se amplifica y filtra con un circuito analógico, se digitaliza con un ADC externo, la lee un STM32 y se envía por UART a una computadora, donde LabVIEW la visualiza, la filtra y calcula la frecuencia cardíaca.

Electrodos / fuente de prueba → INA128 → pasaaltas → pasabajas → ganancia → Notch 60 Hz → adaptación al ADC → ADS1115 → STM32 → LabVIEW

Objetivos:

- Determinar la amplitud y el ancho de banda de la señal ECG.
- Diseñar y simular el acondicionamiento analógico.
- Justificar la frecuencia de muestreo e implementar la adquisición.
- Obtener el espectro mediante FFT.
- Evaluar SNR, atenuación, retardo y costo computacional.
- Extraer la frecuencia cardíaca a partir de los picos R.

Resultados principales (valores del informe):

- Frecuencia de muestreo: 200 Hz (periodo de 5 ms).
- Ganancia total nominal: 988,96 V/V (59,90 dB).
- Frecuencia cardíaca: entre 67 y 68 BPM con la señal de prueba de 68 BPM.
- Atenuación de la banda de 60 Hz en los registros de LabVIEW: unos 42 dB.

La señal de prueba se basa en el canal MLII del registro 100 de MIT-BIH (PhysioNet), remuestreado a 200 Hz y modificado a unos 68 BPM.

## 2. Hardware de acondicionamiento

PCB de componentes pasantes con borneras. Etapas:

- **Red RLD (pierna derecha):** U2:A. Realimenta el modo común por RL para reducir la interferencia de red.
- **Amplificador INA128:** RG = 2 kΩ, G1 = 1 + 50 000 / RG = 26 V/V. Entrada diferencial LA − RA.
- **Pasaaltas (U2:B):** Sallen-Key de segundo orden, ganancia unitaria. R6 = 10 kΩ, R7 = 47 kΩ, C = 66 µF. Frecuencia natural 0,111 Hz, corte de −3 dB cerca de 0,457 Hz.
- **Pasabajas (U3:A):** segundo orden, R = 10 kΩ, C = 100 nF. Frecuencia natural 159,15 Hz, corte de −3 dB cerca de 102,43 Hz.
- **Segunda amplificación (U3:B, TL082):** no inversor, R11 = 10 kΩ, R10 = 270 Ω, G2 = 38,037 V/V.
- **Notch activo de doble T (U4:A y U4:B):** 60,29 Hz. Atenuación teórica de 38,91 dB a 60 Hz.
- **Adaptación al ADC:** la señal debe quedar entre GND y VDD del ADS1115 (3,3 V).

Alimentación analógica: ±5 V. Operacionales: TL082. Los valores son nominales, calculados con un modelo ideal.

Nota: el esquemático de Proteus de referencia muestra un AD620 y rieles de ±12 V. El prototipo físico usa INA128 y ±5 V.

## 3. Firmware

Corre en una NUCLEO-G474RE (STM32G474RET6), generado con STM32CubeMX y compilado con STM32CubeIDE. Archivo principal: `Core/Src/main.c`. Configuración: `EKG_ADS1115.ioc`. Proyecto completo: `EKG_ADS1115_RESPALDO.zip`.

1. TIM6 genera una interrupción cada 5 ms (200 Hz): reloj de 170 MHz, prescaler 169, periodo 4999.
2. Cada evento activa una bandera de adquisición. Si seguía pendiente, se incrementa `muestrasPerdidas`.
3. El STM32 escribe `0x83E3` en el ADS1115 por I²C: conversión única, AIN0 − AIN1, ±4,096 V, 860 SPS.
4. Lee los dos bytes y arma el entero de 16 bits con signo.
5. Calibración: V_ADC (mV) = código × 0,125 y V_EKG (mV) = (V_ADC − 13,0) × 3,9521.
6. Envía el resultado en microvoltios como texto ASCII terminado en CR/LF. Si falla la lectura, envía −9999999.

Pines:

- PB8 (I2C1_SCL) y PB9 (I2C1_SDA): ADS1115, dirección 0x48.
- PA2 (LPUART1_TX) y PA3 (LPUART1_RX): serial a la PC, 115200 baudios, 8N1.
- PA13, PA14 y PB3: depuración (SWDIO, SWCLK, SWO).

El firmware no hace FFT, detección de picos R ni filtrado digital. Eso se hace en la PC.

**LabVIEW:** el VI `EKG_ADS1115_PRUEBA.vi` recibe los datos por VISA, convierte de µV a mV, filtra con un Butterworth pasabajas de cuarto orden (25 Hz), detecta la onda R, calcula BPM, intervalo RR, latidos y voltaje pico a pico, y exporta un CSV.

## 4. Reproducibilidad

### Hardware

- NUCLEO-G474RE con cable USB.
- Módulo ADS1115 (3,3 V).
- PCB de acondicionamiento con INA128 y TL082 (±5 V).
- Fuente de prueba o generador de señal.

### Software

- STM32CubeMX 6.19.0 y STM32Cube FW_G4 V1.6.3.
- STM32CubeIDE.
- LabVIEW con NI-VISA y la biblioteca PtByPt.
- Proteus 8 Professional.
- Python con NumPy y SciPy (análisis del informe).

### Archivos del repositorio

| Archivo | Contenido |
|---|---|
| `ECG.pdsprj` | Simulación en Proteus |
| `PRUEBA_EKG_ESTABLE_UNO.hex` | Programa del Arduino UNO para la señal de prueba |
| `EKG_ADS1115_RESPALDO.zip` | Proyecto STM32 |
| `EKG_ADS1115_PRUEBA.vi.zip` | Aplicación de LabVIEW |
| `PRUEBA_EKG.csv` | Registro de prueba (Tiempo_s; EKG_original_mV; EKG_filtrada_mV; BPM; Intervalo_RR_ms) |

### Pasos

1. Descomprimir `EKG_ADS1115_RESPALDO.zip`, abrir el proyecto en STM32CubeIDE, compilar y cargarlo en la NUCLEO.
2. Conectar el ADS1115 (PB8 y PB9) y la PCB de acondicionamiento a sus entradas.
3. Conectar la NUCLEO por USB y ver el puerto COM en el Administrador de dispositivos.
4. Descomprimir `EKG_ADS1115_PRUEBA.vi.zip`, abrir el VI, elegir el puerto COM y ejecutar.
5. Para guardar datos, activar **Grabar datos** e indicar la ruta del CSV.
6. Para simular, abrir `ECG.pdsprj` en Proteus y cargar `PRUEBA_EKG_ESTABLE_UNO.hex` en el Arduino UNO.

Datos de referencia: MIT-BIH Arrhythmia Database v1.0.0, PhysioNet (Moody y Mark, 2005), licencia ODC Attribution 1.0. Los datos usados son derivados y modificados.

## Alcance y limitaciones

Los resultados principales provienen del informe y no necesariamente del registro `PRUEBA_EKG.csv`. Quedan pendientes los ensayos de adaptación de entrada del ADC, seguridad eléctrica, calibración definitiva, rechazo de banda y latencia de extremo a extremo.
