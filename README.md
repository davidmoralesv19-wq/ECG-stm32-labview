# ECG-stm32-labview

Sistema de adquisición, acondicionamiento y procesamiento digital de señales ECG con INA128, ADS1115, STM32 y LabVIEW.

Proyecto final del curso de Procesamiento Digital de Señales. Universidad Nacional de Piura, Escuela de Ingeniería Electrónica y Telecomunicaciones. Piura, Perú. Diciembre 2026.

Integrantes: Chapilliquen Prado Bernardo Geanpier, Morales Vilchez José David, Chero Suarez Donald, Ipanaque Silva Brayan.

Docente: Ing. Carmen Aguirre Roosebelt Yonatan.

> Alcance: prototipo académico. No es un electrocardiógrafo validado para uso clínico. Las pruebas deben hacerse con fuente de prueba y sin electrodos sobre una persona mientras no se verifiquen aislamiento, corrientes de fuga y protección.

## 1. Descripción general del proyecto

El proyecto implementa una cadena completa de adquisición de señal electrocardiográfica (ECG). La señal se amplifica y se filtra con un circuito analógico, se digitaliza con un ADC externo, la lee un microcontrolador STM32 y se envía por UART a una computadora, donde una aplicación en LabVIEW la visualiza, la filtra digitalmente y calcula la frecuencia cardíaca.

Cadena de la señal:

Electrodos / fuente de prueba → INA128 → pasaaltas → pasabajas → ganancia → Notch 60 Hz → adaptación al ADC → ADS1115 → STM32 → LabVIEW

Objetivos:

- Determinar la amplitud y el ancho de banda de la señal ECG.
- Diseñar y simular el acondicionamiento analógico.
- Justificar la frecuencia de muestreo e implementar la adquisición con el ADC.
- Obtener el espectro mediante FFT.
- Evaluar SNR, atenuación, retardo y costo computacional.
- Extraer la frecuencia cardíaca a partir de los picos R.

Resultados principales (valores del informe):

- Frecuencia de muestreo: 200 Hz (periodo de 5 ms).
- Ganancia total nominal: 988,96 V/V (59,90 dB).
- Frecuencia cardíaca: entre 67 y 68 BPM, coherente con la señal de prueba de 68 BPM.
- Atenuación de la banda de 60 Hz en los registros de LabVIEW: unos 42 dB.

La señal de prueba se basa en el canal MLII del registro 100 de MIT-BIH (PhysioNet), remuestreado a 200 Hz y modificado a unos 68 BPM.

## 2. Hardware de acondicionamiento de señal

El acondicionamiento analógico está en una PCB de componentes pasantes con borneras. Etapas:

- **Red RLD (pierna derecha):** U2:A. Realimenta el modo común por RL para reducir la interferencia de red.
- **Amplificador de instrumentación INA128:** RG = 2 kΩ, ganancia G1 = 1 + 50 000 / RG = 26 V/V. Entrada diferencial LA − RA.
- **Filtro pasaaltas (U2:B):** Sallen-Key de segundo orden, ganancia unitaria. R6 = 10 kΩ, R7 = 47 kΩ, C = 66 µF. Frecuencia natural 0,111 Hz y corte de −3 dB cerca de 0,457 Hz.
- **Filtro pasabajas (U3:A):** segundo orden con R = 10 kΩ y C = 100 nF. Frecuencia natural 159,15 Hz y corte de −3 dB cerca de 102,43 Hz.
- **Segunda amplificación (U3:B, TL082):** no inversor, R11 = 10 kΩ y R10 = 270 Ω, G2 = 38,037 V/V.
- **Filtro Notch activo de doble T (U4:A y U4:B):** frecuencia nominal 60,29 Hz. Atenuación teórica de 38,91 dB a 60 Hz.
- **Adaptación al ADC:** la señal debe quedar entre GND y VDD del ADS1115, que se alimenta a 3,3 V.

Alimentación del circuito analógico: ±5 V. Amplificadores operacionales: TL082. Los valores son nominales, calculados con un modelo ideal, no un barrido medido del montaje.

Nota: el esquemático de Proteus de referencia muestra un AD620 y rieles de ±12 V. El prototipo físico usa INA128 y ±5 V, y los cálculos del diseño se hacen con INA128.

Simulación: el proyecto de Proteus usa un Arduino UNO que carga el archivo EKG_UNO_MIT100_68BPM(2).hex como fuente de la señal de prueba.

## 3. Descripción general del firmware

El firmware corre en una placa NUCLEO-G474RE (STM32G474RET6), generado con STM32CubeMX y compilado con STM32CubeIDE. Archivo principal: Core/Src/main.c. Configuración: EKG_ADS1115.ioc.

Funcionamiento:

1. Un temporizador TIM6 genera una interrupción cada 5 ms, es decir 200 Hz. Reloj de 170 MHz, prescaler 169 y periodo 4999.
2. En cada evento se activa una bandera de adquisición. Si la bandera seguía pendiente, se incrementa el contador muestrasPerdidas.
3. El STM32 escribe la configuración 0x83E3 en el ADS1115 por I²C: conversión única, entrada diferencial AIN0 − AIN1, rango de ±4,096 V, 860 conversiones por segundo.
4. Lee los dos bytes del resultado y arma el entero de 16 bits con signo.
5. Aplica la calibración: V_ADC (mV) = código × 0,125, y V_EKG (mV) = (V_ADC − 13,0) × 3,9521.
6. Envía el resultado en microvoltios como una línea de texto ASCII terminada en CR/LF. Si falla la lectura, envía −9999999.

Pines y comunicación:

- PB8 / I2C1_SCL y PB9 / I2C1_SDA: comunicación con el ADS1115, dirección 0x48.
- PA2 / LPUART1_TX y PA3 / LPUART1_RX: serial hacia la computadora, a 115200 baudios, 8N1, sin control de flujo.
- PA13, PA14 y PB3: depuración (SWDIO, SWCLK, SWO).

El firmware no hace FFT, ni detección de picos R, ni filtrado digital. Eso se hace en la computadora.

Aplicación de PC (LabVIEW): el VI EKG_ADS1115.vi recibe los datos por VISA (puerto COM), convierte de µV a mV, muestra la señal recibida y la filtrada con un Butterworth pasabajas de cuarto orden (corte de 25 Hz), detecta la onda R, calcula BPM, intervalo RR, latidos y voltaje pico a pico, y exporta un CSV con el encabezado: Tiempo_s;EKG_original_mV;EKG_filtrada_mV;BPM;Intervalo_RR_ms.

## 4. Requerimientos para la reproducibilidad

Hardware:

- Placa NUCLEO-G474RE (STM32G474RET6) con cable USB.
- Módulo ADS1115 (alimentado a 3,3 V).
- PCB de acondicionamiento con INA128 y TL082, alimentada a ±5 V.
- Fuente de prueba o generador de señal. No conectar electrodos a una persona sin aislamiento y revisión especializada.

Software y versiones:

- STM32CubeMX 6.19.0.
- Paquete STM32Cube FW_G4 V1.6.3 (bibliotecas HAL y BSP incluidas en el ZIP del firmware).
- STM32CubeIDE (versión exacta por confirmar).
- LabVIEW (marcador de versión del VI: 26.3.1; edición instalada por confirmar).
- NI-VISA y la biblioteca PtByPt de LabVIEW (Butterworth Filter PtByPt, Array Max & Min PtByPt, Mean PtByPt).
- Proteus 8 Professional, para abrir ECG.pdsprj.
- Python con NumPy y SciPy, usados para el análisis numérico del informe (FFT, picos R, correlación).

Archivos del repositorio:

- Simulación Proteus: ECG.pdsprj y EKG_UNO_MIT100_68BPM(2).hex.
- Firmware: proyecto STM32 (Core/Src/main.c y EKG_ADS1115.ioc).
- PC: EKG_ADS1115.vi.
- Datos: MIT100_MLII_200Hz.csv, MIT100_ADS1115_simulado.csv, mit100_dac (1).h, MUESTRAS_EKG.csv y EKG_LabVIEW_30s(1).xlsx.

Pasos para reproducir:

1. Abrir el proyecto del firmware en STM32CubeIDE, compilar y cargarlo en la NUCLEO-G474RE.
2. Conectar el ADS1115 por I²C (PB8 y PB9) y la PCB de acondicionamiento a sus entradas.
3. Conectar la NUCLEO por USB y verificar el número de puerto COM en el Administrador de dispositivos.
4. Abrir EKG_ADS1115.vi en LabVIEW, elegir el puerto COM (115200 baudios, 8N1) y ejecutar.
5. Para guardar datos, activar Grabar datos e indicar la ruta del CSV.
6. Para la simulación, abrir ECG.pdsprj en Proteus y cargar el archivo HEX en el Arduino UNO.

Datos de referencia: MIT-BIH Arrhythmia Database v1.0.0, PhysioNet (Moody y Mark, 2005), con licencia ODC Attribution 1.0. Los datos usados son derivados y modificados.

## Alcance y limitaciones

Los registros de LabVIEW incluidos son compatibles con la calibración previa del proyecto, no con el firmware final. Quedan pendientes ensayos independientes de adaptación de entrada del ADC, seguridad eléctrica, calibración definitiva, rechazo de banda y latencia de extremo a extremo.
