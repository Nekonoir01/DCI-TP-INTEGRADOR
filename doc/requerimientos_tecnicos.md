# Requerimientos técnicos del PCB

Proyecto: **ESP32 + MPU-6050 + monitor de batería** (`pcb/CESE RABG.kicad_pro`, KiCad 10.0).
Este documento responde a la sección *Requerimientos técnicos* de las pautas del TP INTEGRADOR.

## 1. Unidades y grillas

* Todo el PCB se trabaja en **milímetros**.
* Origen de la placa en (100, 80) mm, con contorno de **50 × 45 mm** y esquinas redondeadas.

| Uso | Grilla |
|---|---|
| Ubicación de componentes | 0,5 mm; 0,1 mm para ajuste fino (todas las huellas menos una caen en grilla de 0,1 mm) |
| Ruteo en zonas densas (MPU-6050, CH340K) | 0,25 mm y 0,1 mm |
| Esquemático | 50 mil (1,27 mm), la grilla estándar de KiCad para que conecten los pines |

## 2. Cantidad de capas: doble faz

Se eligió **2 capas** porque:
* El ESP32-WROOM-32D, el MPU-6050 (QFN-24 de 0,5 mm de paso) y el CH340K (ESSOP-10) no se pueden rutear en simple faz sin una gran cantidad de puentes.
* Con 2 capas hay plano de GND en ambas caras, que da retorno de corriente corto para el boost TPS61023 y desacople efectivo.
* No hace falta 4 capas: no hay señales de alta velocidad aparte del USB 2.0 Full Speed (12 Mb/s), que en 2 capas funciona sin control de impedancia estricto.

Como es doble faz, el límite de fabricación es el de los fabricantes de la tabla siguiente.

## 3. Fabricantes y tabla comparativa

Los fabricantes locales consultados no cubren estas capacidades, así que se usan **tres fabricantes internacionales** con envío a Sudamérica.
Valores para FR-4 de 1,6 mm, 2 capas, cobre de 1 oz, en servicio estándar (sin costo adicional).
Datos de las páginas oficiales, consultadas el 10/12/2026.

| Parámetro | JLCPCB | PCBWay | OSH Park | **Límite común** (el más exigente) |
|---|---|---|---|---|
| Ancho mínimo de pista | 0,10 mm (4 mil) | 0,10 mm (4 mil) | 0,152 mm (6 mil) | **0,152 mm** |
| Separación mínima | 0,10 mm (4 mil) | 0,10 mm (4 mil) | 0,152 mm (6 mil) | **0,152 mm** |
| Agujero mínimo de vía | 0,15 mm (0,20 recomendado) | 0,15 mm (< 0,2 con recargo) | 0,254 mm (10 mil) | **0,254 mm** |
| Diámetro mínimo de vía | 0,25 mm | — | 0,508 mm (20 mil) | **0,508 mm** |
| Anillo anular mínimo | 0,18 mm PTH (0,25 recomendado) | 0,15 mm | 0,127 mm (5 mil) | **0,18 mm** (PTH) |
| Cobre al borde de placa | 0,20 mm | 0,25 mm (fresado CNC) | 0,381 mm (15 mil) | **0,381 mm** |
| Agujero a agujero | 0,20 mm vía / 0,45 mm pad | — | 0,127 mm | **0,45 mm** |
| Agujero sin metalizar mínimo | 0,50 mm | 0,15 mm | 0,254 mm | **0,50 mm** |
| Serigrafía: ancho de línea | 0,15 mm | 0,15 mm | 0,127 mm | **0,15 mm** |
| Serigrafía: altura de texto | 1,0 mm | 0,8 mm | a elección | **1,0 mm** |
| Puente de máscara | 0,10 mm | 0,10 mm (4 mil) | 0,10 mm (4 mil) | **0,10 mm** |
| Espesores disponibles | 0,4–2,0 mm (1,6 ✓) | 0,2–3,2 mm (1,6 ✓) | 1,6 mm | **1,6 mm** |
| Costo orientativo | Bajo, 5 placas mínimo | Bajo, 5 placas mínimo | USD 5/pulg² por 3 placas | — |

Fuentes:
* JLCPCB: https://jlcpcb.com/capabilities/pcb-capabilities
* PCBWay: https://www.pcbway.com/capabilities.html
* OSH Park: https://docs.oshpark.com/services/two-layer/ y https://docs.oshpark.com/design-tools/kicad/kicad-design-rules/

## 4. Reglas cargadas en KiCad

Las pautas piden **alejarse de los valores límite**. Por eso se distinguen dos niveles:
* **Mínimos del DRC** (*Board Setup → Constraints*): el límite común de la tabla, redondeado hacia arriba. Si algo queda por debajo, no se podría fabricar en alguno de los tres.
* **Valores de diseño** (*Net Classes*): los que se usan al rutear, con margen respecto del límite.

| Regla | Mínimo DRC | Valor de diseño usado | Margen sobre el límite común |
|---|---|---|---|
| Ancho de pista | 0,20 mm | 0,20 mm señal, 0,28 mm alimentación | +31 % |
| Separación | 0,16 mm | 0,20 mm (0,22 mm en zonas) | +31 % |
| Vía (diámetro / agujero) | 0,55 / 0,30 mm | 0,70 / 0,35 mm | agujero +38 % |
| Anillo de vía | 0,13 mm | 0,175 mm | +38 % |
| Cobre al borde | 0,50 mm | 0,50 mm | +31 % |
| Agujero a cobre | 0,25 mm | — | ver excepción |
| Agujero a agujero | 0,45 mm | — | = límite de JLCPCB |
| Texto de serigrafía | 1,0 mm alto / 0,15 mm trazo | — | = límite |

**Excepción justificada (agujero a cobre):** JLCPCB recomienda 0,28 mm entre un agujero metalizado y una pista. Con ese valor el DRC marca 14 avisos, todos dentro de la huella del conector USB-C GCT USB4105 (J1), entre los pads VBUS/GND y los agujeros de la carcasa. Es la geometría que publica el fabricante del conector y no depende del ruteo, así que se deja el mínimo en 0,25 mm.

## 5. Agujeros de montaje

El módulo original tiene agujeros de sujeción. Se agregó **H1**, un agujero **M2.5 sin metalizar** (huella `MountingHole:MountingHole_2.7mm_M2.5`), en (146,9; 83,2) mm. Figura en el esquemático, en el recuadro *Montaje*, y está vinculado a la huella del PCB.

## 6. Componentes, serigrafía y bibliotecas

* **Tamaño de pasivos:** todos los resistores, capacitores y el LED son **0805**, con huellas *HandSolder* (pads alargados) para facilitar el soldado a mano y el retrabajo.
* **Componentes de un solo lado:** los 45 componentes están en la cara superior (F.Cu).
* **Serigrafía de un solo lado:** solo hay serigrafía superior (F.Silkscreen).
* **Bibliotecas:** se usan las de KiCad, con estas excepciones:
  * `CESE_RABG:TPS61023`: KiCad no trae símbolo para el TPS61023. Se dibujó a partir del datasheet de TI (encapsulado SOT-563).
  * `CESE_PCB:ESP32-WROOM-32D_Borde`, `CESE_PCB:USB4105_Margen` y `CESE_PCB:TPS61023_DRL`: copias de huellas de KiCad con ajustes de borde y margen para esta placa.
* **Réplica no idéntica:** respecto del original se agregó USB-C, conversor CH340K con auto-reset y selección de alimentación USB/batería.

## 7. Verificación

| Chequeo | Resultado |
|---|---|
| DRC con paridad esquemático-PCB y zonas rellenadas | 0 pistas sin conectar; 2 avisos: la huella propia del ESP32 difiere de la de la biblioteca (modificación intencional) y una superposición de serigrafía |
| ERC | 0 errores, 0 advertencias |

**Correcciones del ERC:**
* El símbolo +5V estaba corrido respecto de su cable; se lo movió al extremo correcto.
* El PWR_FLAG que estaba en VBOOST se quitó, porque la salida VOUT del TPS61023 ya alimenta ese nodo. Se lo trasladó a VBAT, que se alimenta desde la batería a través de la resistencia shunt R9.
* Se agregó un PWR_FLAG en +5V, porque ese nodo se alimenta a través de los diodos D1 y D2, que para el ERC no cuentan como fuente.
