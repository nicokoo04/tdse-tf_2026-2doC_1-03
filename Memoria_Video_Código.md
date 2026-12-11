<img src="https://www.fi.uba.ar/images/logo-fiuba.png" alt="Logo FIUBA" width="50%">

# SmartGrow (Cuidador de planta automático)

Autores: Lucas Santiago Pozo (113786), Nicolás Uriel Koo (113609), Andrés Maturano (113884)  
Fecha: 2do cuatrimestre 2026

---

# CAPÍTULO 1: Introducción general

## 1.1 Objetivo del trabajo y contexto

El objetivo del presente trabajo fue diseñar e implementar un sistema de cuidado de plantas automático orientado a monitorear y controlar las condiciones del suelo y del entorno en cultivos de interiores, tales como hogares o pequeñas oficinas. Se buscó lograr que el mantenimiento de la planta resulte autónomo, promoviendo su crecimiento mediante el control del riego, la ventilación y la iluminación con luces rojas para estimulación fotosintética. Adicionalmente, se planteó la visualización del estado del equipo y la modificación de los parámetros operativos a través de una aplicación móvil conectada de forma inalámbrica.

En entornos urbanos actuales, muchas personas viven en departamentos con escasa exposición solar y disponen de poco tiempo para el cuidado diario de sus plantas. Si bien existen soluciones comerciales de jardinería inteligente, en el mercado local su oferta es limitada y de costo elevado. Frente a esta problemática, el desarrollo realizado buscó ofrecer una alternativa abierta, adaptable a macetas tradicionales y con capacidad de control ambiental integral a un costo accesible.

En la figura 1.1 se presenta el diagrama en bloques general del sistema, donde se observa la interacción entre el microcontrolador, las entradas de sensores y comandos manuales, los actuadores y el módulo de comunicación inalámbrica Bluetooth que vincula al equipo con la aplicación móvil.

<p align="center">
  <img src="Imagenes/TPF_Sistemas_Embebidos.drawio.png" alt="Diagrama en bloques general del sistema" width="80%">
</p>
<p align="center"><em>Figura 1.1: Diagrama en bloques general del sistema SmartGrow, donde se muestran las entradas, el procesamiento central, las salidas de actuación y el enlace inalámbrico.</em></p>

## 1.2 Análisis de sistemas similares al desarrollado

Antes de definir la arquitectura del trabajo, se analizaron soluciones comerciales disponibles en el mercado global orientadas al cultivo automatizado en interiores. En la tabla 1.1 se resumen las principales características de los productos tomados como referencia.

Tabla 1.1: Análisis de productos comerciales similares disponibles en el mercado.

| Producto | Fabricante | Riego | Iluminación | Ventilación forzada | Conectividad | Sistema |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| The Smart Garden 3 [1] | Click & Grow | Pasivo (mecha) | LED integrado | No | No (modelos base) | Cerrado (pods propios) |
| Harvest [2] | AeroGarden | Bomba temporizada | LED integrado | No | Notificaciones en modelos superiores | Semi-cerrado |

El primer competidor analizado fue The Smart Garden 3 de Click & Grow [1], un jardín de interior que integra iluminación LED y riego pasivo. Su diseño es compacto y estético, pero se trata de un ecosistema cerrado que exige la compra de cápsulas (pods) de sustrato y semillas del propio fabricante, y sus versiones base carecen de sensores de retroalimentación o ventilación activa.

El segundo producto evaluado fue el modelo Harvest de AeroGarden [2], el cual incorpora bombas de agua temporizadas e iluminación dedicada. Sin embargo, su costo resulta elevado en el mercado local debido a la importación, y al igual que la mayoría de los equipos comerciales de esta gama, no dispone de ventilación forzada para la renovación de aire en interiores.

En el capítulo 4 se retomará este análisis para comparar directamente las prestaciones y ventajas del prototipo desarrollado frente a estos productos comerciales.

---

# CAPÍTULO 2: Introducción específica

## 2.1 Requisitos del sistema

A partir del relevamiento inicial, se definieron los requisitos funcionales y de software del sistema. Durante el transcurso del desarrollo se realizaron ajustes en el alcance original para priorizar la estabilidad del prototipo mínimo viable. En particular, se eliminaron los requisitos 4.2 (sensor de temperatura y humedad ambiente DHT11/DHT22) y 5.1 (indicador LED de depósito de agua vacío o bajo). Asimismo, la activación física de la micro-bomba, el ventilador y las tiras LED fue implementada mediante señalización con diodos LED para validar la lógica de control y potencia.

En la tabla 2.1 se detallan los requisitos finales del sistema junto con el estado de modificación respecto a la propuesta original.

Tabla 2.1: Requisitos finales del sistema y cambios respecto a la propuesta inicial.

| Grupo | ID | Descripción | Estado respecto a la propuesta |
| :--- | :---: | :--- | :--- |
| Actuadores de riego | 1.1 | El sistema cuenta con una salida para el accionamiento de una micro-bomba de agua (implementada mediante señalización LED). | Modificado (simulación con LED) |
| | 1.2 | El sistema acciona la bomba únicamente cuando la lectura de humedad del suelo cae por debajo del umbral configurado. | Mantenido |
| Climatización | 2.1 | El sistema cuenta con una salida para un ventilador destinado a renovar el aire (implementada mediante señalización LED). | Modificado (simulación con LED) |
| | 2.2 | El ventilador se activa automáticamente cuando se supera el umbral máximo configurado. | Mantenido |
| Iluminación | 3.1 | El sistema cuenta con una salida para tiras de luz LED orientadas a la planta (implementada mediante señalización LED). | Modificado (simulación con LED) |
| | 3.2 | El encendido de las luces sigue un ciclo diario programable. | Mantenido |
| Sensores | 4.1 | El sistema cuenta con un sensor de humedad de suelo. | Mantenido |
| | 4.2 | Sensor de temperatura y humedad ambiente (DHT11/DHT22). | Eliminado |
| Indicadores y hardware | 5.1 | Indicador visual (LED) para alertar depósito de agua vacío o bajo. | Eliminado |
| | 5.2 | El sistema cuenta con indicadores de estado de conexión Bluetooth (conectando, conectado, error). | Mantenido |
| | 5.3 | El sistema integra dip switches para habilitación manual, botones, buzzer para alarmas sonoras y memoria Flash interna para persistencia de configuración. | Mantenido |
| Comunicación Bluetooth | 6.1 | El sistema se conecta mediante Bluetooth para interactuar con la aplicación móvil. | Mantenido |
| | 6.2 | El sistema envía periódicamente los datos medidos a la aplicación. | Mantenido |
| | 6.3 | El sistema recibe comandos manuales (forzar riego, encender luces, modificar umbrales) desde la aplicación. | Mantenido |
| Aplicación | 7.1 | La aplicación muestra un panel de control con los valores actuales del sistema. | Mantenido |
| | 7.2 | La aplicación permite al usuario ajustar los umbrales de humedad de suelo que disparan el riego. | Mantenido |
| Software | 8.1 | Arquitectura Bare Metal, modular (escrutar, procesar y actuar) y patrón Super-Loop con vuelta menor a 1 ms. | Mantenido |
| | 8.2 | Máquinas de estado finitas (FSM) y temporización no bloqueante por SysTick de 1 ms. | Mantenido |
| | 8.3 | Gestión de modos de operación (NORMAL, SET_UP, FALLA) e implementación de bajo consumo. | Mantenido |
| | 8.4 | Control por modulación por ancho de pulso (PWM) y protocolo de comunicación serie UART para Bluetooth. | Mantenido |

## 2.2 Casos de uso

Para definir el comportamiento esperado del sistema frente a distintos eventos, se establecieron tres casos de uso principales. En la tabla 2.2 se describe el riego automático disparado por baja humedad del suelo.

Tabla 2.2: Caso de uso 1: Riego automático por baja humedad.

| Elemento | Definición |
| :--- | :--- |
| Disparador | La humedad del suelo desciende por debajo del umbral mínimo configurado. |
| Precondiciones | El sistema se encuentra encendido en modo NORMAL. |
| Flujo principal | El sensor de suelo detecta que la humedad cayó por debajo del umbral configurado. El microcontrolador procesa la lectura y activa la salida correspondiente a la bomba de agua durante un tiempo preestablecido. Finalizado el riego, el sistema espera un tiempo de absorción antes de realizar una nueva evaluación para evitar sobrerriego. Finalmente, se envía un registro del evento a la aplicación. |
| Flujos alternativos | a. El usuario modifica el umbral desde la aplicación justo antes del riego, cancelando o retrasando la acción si el nuevo umbral es inferior a la lectura actual.<br>b. Se produce una falla en la lectura del sensor de humedad; el sistema pasa a modo FALLA, detiene los actuadores y emite una alerta sonora mediante el buzzer. |

En la tabla 2.3 se detalla el caso de uso correspondiente a la activación de la ventilación.

Tabla 2.3: Caso de uso 2: Activación de ventilación.

| Elemento | Definición |
| :--- | :--- |
| Disparador | Se supera el umbral máximo de climatización fijado por el usuario o se solicita ventilación desde el sistema. |
| Precondiciones | El sistema se encuentra encendido y operando en modo NORMAL. |
| Flujo principal | Al superarse el umbral configurado, el microcontrolador acciona la salida del ventilador mediante señal PWM. El ventilador permanece activo renovando el aire del entorno hasta que la condición vuelve por debajo del umbral con histéresis, momento en el cual se desactiva. |
| Flujos alternativos | a. El usuario fuerza la anulación manual del actuador mediante el dip switch correspondiente, impidiendo su activación automática. |

En la tabla 2.4 se presenta el caso de uso asociado al control remoto de la iluminación desde la aplicación móvil.

Tabla 2.4: Caso de uso 3: Control remoto de iluminación desde la aplicación.

| Elemento | Definición |
| :--- | :--- |
| Disparador | El usuario desea encender las luces rojas manualmente fuera del horario programado. |
| Precondiciones | El sistema está encendido y vinculado mediante Bluetooth con la aplicación abierta. |
| Flujo principal | El usuario presiona el botón de encendido de luces en la aplicación. El microcontrolador recibe el comando por interfaz UART, acciona la salida de iluminación y devuelve una confirmación de estado. La aplicación actualiza el indicador visual a encendido. |
| Flujos alternativos | a. Se pierde la conexión Bluetooth antes de enviar el comando; la orden no llega al microcontrolador, las luces mantienen su estado y la aplicación informa un error de conexión.<br>b. Las luces ya se encontraban encendidas por el ciclo automático; el sistema confirma que el estado actual ya es encendido. |

## 2.3 Descripción de módulos y componentes utilizados

En esta sección se describen los componentes comerciales y plataformas de terceros integrados en el trabajo, cuyas características condicionaron las decisiones de diseño de hardware y firmware detalladas en el capítulo 3.

### 2.3.1 Plataforma de desarrollo STM32

Para el procesamiento central se empleó la placa de desarrollo STM32 NUCLEO-F103RB [3], basada en un microcontrolador ARM Cortex-M3. Su elección se fundamentó en la disponibilidad de periféricos integrados requeridos por la cátedra, tales como conversor analógico-digital (ADC), temporizadores con salida PWM, interfaz UART, memoria Flash interna para almacenamiento no volátil y modos de bajo consumo nativos.

### 2.3.2 Módulo Bluetooth HM-10

La comunicación inalámbrica entre el prototipo y el teléfono móvil se resolvió mediante el módulo HM-10, basado en tecnología BLE. Este módulo opera con alimentación de 3,3 V y se comunica con el microcontrolador a través de una interfaz serie UART, lo que permitió enviar mediciones periódicas y recibir comandos de configuración sin sobrecargar el procesador.

### 2.3.3 Sensor de humedad de suelo

Para relevar el estado del sustrato se utilizó un sensor de humedad de suelo con salida analógica. El dispositivo entrega una tensión proporcional al nivel de humedad detectado, la cual es digitalizada por el ADC del microcontrolador para determinar si resulta necesario activar el ciclo de riego.

---

# CAPÍTULO 3: Diseño e implementación

## 3.1 Hardware del sistema SmartGrow

El diseño del hardware se encuentra actualmente en etapa de desarrollo. Su objetivo es integrar el sensor de humedad de suelo, los indicadores LED de actuación simulada, los elementos de interfaz local (dip switches, pulsadores y buzzer) y el módulo de comunicación inalámbrica Bluetooth HM-10 junto a la placa de desarrollo STM32 NUCLEO-F103RB. Para cumplir con las pautas de la cátedra y evitar el uso de protoboard y cables tipo Dupont, la interconexión definitiva se implementará mediante un circuito impreso diseñado y fabricado en un PCB.

Como criterio de diseño para el prototipo mínimo viable, las etapas de actuación correspondientes a la micro-bomba, el ventilador y las tiras de luz se representan mediante diodos LED con sus respectivas resistencias limitadoras, permitiendo validar la lógica de control, las temporizaciones y la señal PWM.

En la figura 3.1 se presentará el diagrama en bloques detallado del hardware, en la figura 3.2 el esquema eléctrico definitivo y en la figura 3.3 las vistas físicas del PCB fabricado y ensamblado.

(Pendiente: imagen del diagrama en bloques detallado del hardware de SmartGrow — Figura 3.1).

(Pendiente: imagen del esquema eléctrico definitivo del circuito implementado — Figura 3.2).

(Pendiente: imágenes de las vistas superior e inferior del PCB fabricado y ensamblado — Figura 3.3).

En la tabla 3.1 se detallará la lista definitiva de materiales una vez cerrado el diseño del PCB.

Tabla 3.1: Lista de componentes de hardware del prototipo (pendiente de confirmación).

| Componente | Categoría | Cantidad | Función en el sistema |
| :--- | :--- | :---: | :--- |
| Placa STM32 NUCLEO-F103RB | Obligatorio | 1 | Unidad central de procesamiento y periféricos integrados |
| PCB diseñado y fabricado al efecto | Obligatorio | 1 | Soporte mecánico e interconexión eléctrica definitiva |
| Módulo Bluetooth BLE HM-10 | Comunicación | 1 | Enlace inalámbrico UART a 9600 bps con la aplicación móvil |
| Sensor de humedad de suelo analógico | Sensor | 1 | Medición de humedad del sustrato mediante entrada ADC |
| Diodos LED indicadores y resistencias | Actuación | 3 | Simulación visual de bomba de agua, ventilador e iluminación |
| Zumbador (buzzer) | Indicador | 1 | Alarma sonora modulada por PWM ante sequía crítica del suelo |
| Pulsador táctil | Interfaz local | 1 | Encendido y apagado general del sistema con antirrebote |
| Banco de interruptores dip switch (3 vías) | Interfaz local | 1 | Habilitación o anulación manual de luz, bomba y ventilador |

En la tabla 3.2 se completará la asignación final de pines del microcontrolador NUCLEO-F103RB una vez finalizado el ruteo del PCB.

Tabla 3.2: Asignación de pines del microcontrolador STM32 NUCLEO-F103RB.

| **Pin STM32** | **Periférico / Modo** | **Dirección** | **Señal / Módulo conectado** |
| :--- | :--- | :---: | :--- |
| PA0 | ADC1_IN0 (Analógico) | Entrada | Sensor de humedad de suelo (salida analógica) |
| PA2 | USART2_TX | Salida | Comunicación serie de depuración (*ST-Link Virtual COM Port*) |
| PA3 | USART2_RX | Entrada | Comunicación serie de depuración (*ST-Link Virtual COM Port*) |
| PA5 | GPIO_Output (LD2) | Salida | LED verde integrado en placa Nucleo (indicador de estado) |
| PA6 | TIM3_CH1 (PWM) | Salida | Actuador de bomba de agua (simulado mediante LED) |
| PA7 | TIM3_CH2 (PWM) | Salida | Actuador de ventilador (simulado mediante LED) |
| PA10 | GPIO_Input (Pull-up, BTN) | Entrada | Pulsador externo de encendido y apagado general |
| PB0 | TIM3_CH3 (PWM, BUZZER) | Salida | Zumbador (*buzzer*) para alarma sonora por suelo seco |
| PB3 | GPIO_Input (Pull-up, LLAVE_LUZ) | Entrada | Interruptor *dip switch* 1 (habilitación/anulación manual de iluminación) |
| PB4 | GPIO_Input (Pull-up, LLAVE_BOMBA) | Entrada | Interruptor *dip switch* 2 (habilitación/anulación manual de bomba) |
| PB5 | GPIO_Input (Pull-up, LLAVE_VENT) | Entrada | Interruptor *dip switch* 3 (habilitación/anulación manual de ventilador) |
| PB6 | GPIO_Output (LUZ_LED) | Salida | Iluminación LED para estimulación fotosintética |
| PB10 | USART3_TX | Salida | Módulo Bluetooth HM-10 (conectado al pin RXD del módulo) |
| PB11 | USART3_RX | Entrada | Módulo Bluetooth HM-10 (conectado al pin TXD del módulo) |
| PC13 | GPIO_EXTI13 (B1) | Entrada | Pulsador azul integrado en placa Nucleo |
## 3.2 Firmware del sistema SmartGrow

El firmware se desarrolla en lenguaje C utilizando la herramienta STM32CubeIDE y las bibliotecas HAL provistas por STMicroelectronics. Se adopta una arquitectura Bare Metal (sin sistema operativo) diseñada bajo el enfoque Event-Triggered System.

### 3.2.1 Arquitectura: ejecutivo cíclico y programación no bloqueante

La estructura principal del programa responde al patrón de ejecutivo cíclico (Super-Loop), organizado en tres etapas diferenciadas: escrutar, procesar y actuar, con un tiempo de vuelta inferior a 1 ms. La base de tiempos se implementa mediante el temporizador SysTick configurado a 1 ms, evitando retardos bloqueantes. Cuando no existen eventos pendientes, el microcontrolador ingresa en modo de bajo consumo (Sleep) mediante la instrucción WFI.

(Pendiente: imagen del diagrama de arquitectura modular del firmware — Figura 3.4).

### 3.2.2 Módulos, interfaces y gestión de periféricos

El código fuente se estructura de forma modular mediante estructuras de datos, arreglos de estructuras y colas de eventos (queues). La persistencia de la configuración de SET_UP se resuelve utilizando la memoria Flash interna del microcontrolador. En la tabla 3.3 se resume la estructura de módulos y tareas prevista, pendiente de ajuste final con el código definitivo.

Tabla 3.3: Descripción de los módulos y tareas del firmware (pendiente de cierre).

| Módulo / Tarea | Tipo de ejecución | Periférico / Recurso | Responsabilidad principal |
| :--- | :--- | :--- | :--- |
| app (despachador) | Cíclica (1 ms) | SysTick y contador DWT | Ejecución secuencial de tareas y medición de tiempos de peor caso (WCET) |
| task_button | Temporizada (1 ms) | GPIO (PA10 con pull-up) | Lectura y filtrado antirrebote (50 ms) del pulsador general mediante FSM |
| task_adc | Temporizada (1 ms) | ADC1 (canal IN0 en PA0) | Conversión analógico-digital del sensor de humedad de suelo |
| task_pwm | Temporizada / FSM | TIM3 (PWM CH1, CH2, CH3) y GPIO | Control de riego (ESPERA, REGANDO, ABSORCION, MANUAL), ventilador, buzzer y llaves |
| task_light | Temporizada (1 s) | GPIO (PB6 y PB3) | Ciclo diario programable de iluminación y anulación manual |
| task_bt | Por interrupción / 1 s | USART3 (9600 bps) | Recepción no bloqueante de comandos BLE y envío periódico de telemetría |
| task_system y Flash | Por eventos / A demanda | Colas de eventos y Flash interna | Gestión de modos globales (NORMAL, SET_UP, FALLA) y guardado de umbrales |

### 3.2.3 Máquinas de estado finitas

El comportamiento del sistema se modela mediante máquinas de estado finitas (FSM). La máquina principal gestiona los modos NORMAL, SET_UP y FALLA, complementada por máquinas específicas para el control de riego.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> MODO_NORMAL : Power ON / app_init()

    state MODO_NORMAL {
        [*] --> OPERACION_AUTO
        OPERACION_AUTO : entry / Habilitar control automatico y telemetria BLE
        OPERACION_AUTO : do / Ejecutar monitoreo ADC, riego, ciclo de luz y LCD
    }

    state MODO_SET_UP {
        [*] --> CONFIG_UMBRALES
        CONFIG_UMBRALES : entry / Inhibir actuadores automaticos (bomba = 0)
        CONFIG_UMBRALES : do / Mostrar menu interactivo en LCD y leer pulsadores
        CONFIG_UMBRALES : exit / Activar flash_save_requested = true
    }

    state MODO_FALLA {
        [*] --> ALARMA_ACTIVA
        ALARMA_ACTIVA : entry / Apagar actuadores (bomba, luz, ventilador = 0)
        ALARMA_ACTIVA : entry / Activar buzzer (1 Hz) y alerta en LCD y BLE
        ALARMA_ACTIVA : do / Monitorear condicion de recuperacion
        ALARMA_ACTIVA : exit / Apagar buzzer de alarma
    }

    MODO_NORMAL --> MODO_SET_UP : ev_btn_menu [pulsacion larga]
    MODO_SET_UP --> MODO_NORMAL : ev_btn_ok [confirmar cambios]
    MODO_NORMAL --> MODO_FALLA : ev_falla [adc_value >= UMBRAL_BUZZER || error_sensor]
    MODO_SET_UP --> MODO_FALLA : ev_falla [adc_value >= UMBRAL_BUZZER || error_sensor]
    MODO_FALLA --> MODO_NORMAL : ev_recuperacion [adc_value < UMBRAL_BUZZER && sensor_ok]
```

Figura 3.5: Diagrama de la máquina de estados principal con los modos NORMAL, SET_UP y FALLA.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> ESPERA : task_pwm_init()

    ESPERA : entry / pwm_bomba = 0
    ESPERA : do / Comparar adc_value con umbral_humedad_suelo

    REGANDO : entry / pwm_bomba = 100, iniciar_timer_riego()
    REGANDO : do / Mantener riego activo hasta cumplir tiempo fijo

    ABSORCION : entry / pwm_bomba = 0, iniciar_timer_absorcion()
    ABSORCION : do / Esperar filtracion antes de reevaluar humedad

    MANUAL : do / pwm_bomba segun bomba_manual_state o LLAVE_BOMBA

    ESPERA --> REGANDO : [adc_value > umbral_humedad_suelo]
    REGANDO --> ABSORCION : [tiempo_riego cumplido]
    ABSORCION --> ESPERA : [tiempo_absorcion cumplido]

    ESPERA --> MANUAL : [bomba_manual_override || llave_bomba]
    REGANDO --> MANUAL : [bomba_manual_override || llave_bomba]
    ABSORCION --> MANUAL : [bomba_manual_override || llave_bomba]
    MANUAL --> ESPERA : [!bomba_manual_override && !llave_bomba]
```

Figura 3.6: Diagrama de la máquina de estados del subsistema de riego automático y control manual.

### 3.2.4 Fragmentos relevantes de código

En el código 3.1 se presenta la función principal de planificación del ejecutivo cíclico (app_update) implementada en el archivo app.c, encargada de despachar las tareas cada 1 ms y registrar el tiempo de ejecución en el peor caso (WCET) mediante el contador de ciclos DWT.

```c
void app_update(void)
{
    uint32_t index;
    uint32_t cycle_counter_time_us;
    uint32_t current_tick = HAL_GetTick();

    if (G_APP_TICK_CNT_INI < g_app_tick_cnt)
    {
        g_app_tick_cnt--;
        g_app_cnt++;
        g_app_time_us = 0;

        for (index = 0; TASK_QTY > index; index++)
        {
            cycle_counter_reset();
            (*task_cfg_list[index].task_update)(task_cfg_list[index].parameters);
            cycle_counter_time_us = cycle_counter_time_us();

            g_app_time_us += cycle_counter_time_us;
            if (task_dta_list[index].WCET < cycle_counter_time_us)
            {
                task_dta_list[index].WCET = cycle_counter_time_us;
            }
        }
    }
}
```

Código 3.1: Planificador no bloqueante del Super-Loop y medición de WCET en app.c.

El funcionamiento de la rutina mostrada en el código 3.1 se detalla a continuación:

* Verificación de base de tiempo (líneas 7 a 11): la condición evalúa la variable volátil g_app_tick_cnt, incrementada cada 1 ms por la interrupción del SysTick. Al detectarse un tick pendiente, se decrementa el contador de ticks y se reinicia el acumulador de tiempo del ciclo.
* Despacho modular de tareas (líneas 13 a 17): mediante un bucle que recorre el arreglo de estructuras task_cfg_list, se invoca por puntero a función la actualización de cada tarea pasándole como argumento la estructura global shared_data.
* Medición de tiempo de ejecución en el peor caso (líneas 15 a 23): antes y después de ejecutar cada tarea se reinicia y consulta el contador por hardware DWT a través de cycle_counter_reset y cycle_counter_time_us. Si la duración obtenida supera el máximo histórico almacenado en task_dta_list[index].WCET, se actualiza dicho registro para el análisis posterior de uso de CPU.

### 3.2.5 Repositorio del trabajo

* Repositorio del trabajo en GitHub: (https://github.com/nicokoo04/tdse-tf_2026-2doC_1-03/tree/main)

---

# CAPÍTULO 4: Ensayos y resultados

## 4.1 Pruebas funcionales del hardware

[Pendiente: describir los ensayos realizados sobre el PCB fabricado (alimentación, sensor de humedad, LEDs de actuación, señal PWM, dip switches, pulsadores, buzzer y módulo HM-10) junto con la Figura 4.1 del banco de pruebas.]

(Pendiente: fotografía del banco de pruebas de hardware — Figura 4.1).

### 4.1.1 Medición y análisis de consumo eléctrico

[Pendiente: completar con las mediciones de corriente en 3,3 V y 5 V realizadas con miliamperímetro y osciloscopio, sin y con bajo consumo.]

Tabla 4.1: Medición de consumo eléctrico en 3,3 V y 5 V (pendiente).

| Escenario de medición | Línea de 3,3 V (mA) | Línea de 5 V (mA) | Potencia total (mW) | Observaciones |
| :--- | :---: | :---: | :---: | :--- |
| Sin bajo consumo (espera activa) | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| Con bajo consumo (__WFI()) | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| Con bajo consumo y BLE transmitiendo | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |
| Con actuadores LED y buzzer activos | [Pendiente] | [Pendiente] | [Pendiente] | [Pendiente] |

## 4.2 Pruebas funcionales del firmware

### 4.2.1 Asignación de memoria (Console y Build Analyzer)

[Pendiente: capturas de Console y Build Analyzer de STM32CubeIDE y completar la tabla 4.2.]

(Pendiente: imagen de la salida de Console y Build Analyzer de la compilación definitiva — Figura 4.2).

Tabla 4.2: Asignación de memoria del firmware final por secciones y regiones (pendiente).

| Categoría | Elemento | Tamaño (bytes) | Porcentaje ocupado (%) |
| :--- | :--- | :---: | :---: |
| Secciones | text | [Pendiente] | — |
| | data | [Pendiente] | — |
| | bss | [Pendiente] | — |
| Regiones | RAM | [Pendiente] | [Pendiente] % |
| | FLASH | [Pendiente] | [Pendiente] % |

### 4.2.2 Medición de tiempos de ejecución (WCET) y factor de uso de la CPU

El factor de uso de la CPU ($U$) se calculará a partir de los tiempos de ejecución en el peor caso (WCET) de cada tarea respecto de su período, según la ecuación (4.1):

$$
U = \sum_{i=1}^{n} \frac{\text{WCET}_i}{T_i} \qquad (4.1)
$$

Tabla 4.3: Tiempos de ejecución en el peor caso (WCET) y factor de uso de la CPU (pendiente).

| Tarea | Período $T_i$ (ms) | WCET medido (µs) | Aporte al uso de CPU (%) |
| :--- | :---: | :---: | :---: |
| task_button | [Pendiente] | [Pendiente] | [Pendiente] % |
| task_adc | [Pendiente] | [Pendiente] | [Pendiente] % |
| task_pwm | [Pendiente] | [Pendiente] | [Pendiente] % |
| task_light | [Pendiente] | [Pendiente] | [Pendiente] % |
| task_bt | [Pendiente] | [Pendiente] | [Pendiente] % |
| *Total del ciclo* | *1,0* | *[Pendiente]* | *[Pendiente] %* |

## 4.3 Pruebas de integración

* Video demostrativo de funcionamiento de SmartGrow: [Pendiente: enlace al video].

Tabla 4.4: Pruebas de integración del sistema SmartGrow (pendiente).

| ID | Prueba de integración | Procedimiento | Resultado esperado | Estado |
| :---: | :--- | :--- | :--- | :---: |
| PI-01 | Riego automático y absorción | [Pendiente] | Activación del LED de bomba, espera de absorción y evento en la app. | Pendiente |
| PI-02 | Activación de ventilación PWM | [Pendiente] | Encendido PWM del LED de ventilador y apagado por histéresis. | Pendiente |
| PI-03 | Control remoto de iluminación | [Pendiente] | Cambio de estado del LED de luces desde la app móvil. | Pendiente |
| PI-04 | Persistencia de SET_UP | [Pendiente] | Conservación de umbrales en memoria Flash tras reinicio. | Pendiente |
| PI-05 | Detección de falla y alarma | [Pendiente] | Paso a modo FALLA, apagado de salidas y activación de buzzer. | Pendiente |
| PI-06 | Anulación manual por dip switch | [Pendiente] | Bloqueo de actuación automática mediante dip switch. | Pendiente |

## 4.4 Cumplimiento de requisitos

Tabla 4.5: Matriz de cumplimiento de requisitos del sistema (pendiente).

| ID | Requisito resumido | Estado | Verificación / Evidencia |
| :---: | :--- | :---: | :--- |
| 1.1 – 8.4 | [Pendiente: completar fila por fila según Tabla 2.1] | Pendiente | [Pendiente] |

## 4.5 Comparación con otros sistemas similares

Tabla 4.6: Comparación del prototipo SmartGrow frente a productos comerciales similares (pendiente de resultados finales).

| Característica | The Smart Garden 3 [1] | Harvest [2] | SmartGrow (prototipo) |
| :--- | :--- | :--- | :--- |
| Riego | Pasivo (mecha) | Bomba temporizada | Lazo cerrado por sensor de humedad (LED) |
| Iluminación | LED integrado | LED integrado | Ciclo programable y control manual (LED) |
| Ventilación forzada | No | No | Sí, con control PWM (LED) |
| Conectividad | No (modelos base) | Modelos superiores | Bluetooth BLE (HM-10) |
| Sistema | Cerrado (pods) | Semi-cerrado | Abierto, adaptable a cualquier maceta |

## 4.6 Documentación del desarrollo realizado

Tabla 4.7: Resumen de la documentación del trabajo final (pendiente de cierre).

| Entregable | Archivo / Formato | Estado |
| :--- | :--- | :---: |
| Entrega 01 | README.md | Entregado |
| Entrega 02 | Propuesta.md | Entregado |
| Entrega 03 | Informe_de_Avance.md | Entregado |
| Entrega 04 | Memoria_Video_Código.md, código y video | En desarrollo |

---

# CAPÍTULO 5: Conclusiones

## 5.1 Resultados obtenidos

[Pendiente de redacción definitiva al finalizar el prototipo.]

Hasta el momento actual del desarrollo se definieron los requisitos, casos de uso y la arquitectura general del sistema SmartGrow, y se realizaron únicamente pruebas mínimas preliminares sobre los sensores. El diseño y fabricación del PCB, la integración completa del firmware y la totalidad de los ensayos funcionales y de consumo quedan pendientes para la etapa final del trabajo.

## 5.2 Próximos pasos

[Pendiente: completar con las mejoras futuras una vez cerrado el prototipo mínimo viable (por ejemplo, reemplazo de LEDs por etapas de potencia reales, reincorporación de sensor ambiente y gabinete protector).]

---

# CAPÍTULO 6: Uso de herramientas de inteligencia artificial

En la tabla 6.1 se resumen las herramientas de inteligencia artificial utilizadas durante el desarrollo del trabajo, detallando los participantes, el uso que se les dio y la verificación humana realizada.

Tabla 6.1: Uso declarado de herramientas de inteligencia artificial.

| Participante | Herramienta | Uso | Verificación humana requerida |
| :--- | :--- | :--- | :--- |
| Todos los integrantes | Gemini | Ayuda para redactar y armar el esqueleto de la memoria. | Revisión y corrección humana de los textos y verificación contra las pautas de la cátedra. |
| Pozo, Lucas Santiago | [Pendiente] | [Pendiente] | [Pendiente] |
| Koo, Nicolás Uriel | [Pendiente] | [Pendiente] | [Pendiente] |
| Maturano, Andrés | [Pendiente] | [Pendiente] | [Pendiente] |

---

# CAPÍTULO 7: Bibliografía y referencias

[Pendiente de completar y verificar enlaces finales.]

[1] Click & Grow, "The Smart Garden 3". Disponible en: https://www.clickandgrow.com/products/the-smart-garden-3

[2] AeroGarden, "Harvest Indoor Garden". Disponible en: https://aerogarden.com/gardens/harvest-family/

[3] STMicroelectronics, "STM32 Nucleo-64 boards (UM1724 User Manual)". Disponible en: https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf

[4] A. Lutenberg, P. Gomez y E. Pernia, A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers, Arm Education Media, 2022.

[5] Jinan Huamao Technology Co., Ltd., "HM Bluetooth module datasheet (Bluetooth 4.0 BLE module, Datasheet V303)". Disponible en: https://www.alldatasheet.com/datasheet-pdf/pdf/1179058/ETC1/HM-10.html
