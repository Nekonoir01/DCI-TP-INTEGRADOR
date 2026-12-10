## Archivos KiCad ##

Proyecto realizado con **KiCad 10.0**. Abrir `CESE RABG.kicad_pro`.

* `CESE RABG.kicad_pro`: proyecto, con las reglas de diseño cargadas (ver [doc/requerimientos_tecnicos.md](../doc/requerimientos_tecnicos.md)).
* `CESE RABG.kicad_sch`: esquemático. Cada símbolo tiene sus campos *Datasheet* y *MPN*.
* `CESE RABG.kicad_pcb`: PCB de doble faz de 50 × 45 mm, ruteado, con plano de GND en ambas caras y un agujero de montaje M2.5.
* `lib/CESE_RABG.kicad_sym`: biblioteca de símbolos propia (TPS61023), registrada en `sym-lib-table`.
* `lib/CESE_PCB.pretty/`: huellas propias derivadas de las de KiCad (`ESP32-WROOM-32D_Borde`, `USB4105_Margen`, `TPS61023_DRL`), registradas en `fp-lib-table`.
* `salidas/`: archivos generados.
  * `BOM.csv`: lista de materiales agrupada por valor, huella y MPN.
  * `esquematico.pdf`: esquemático en PDF.
  * `ERC.rpt` y `DRC.rpt`: reportes de verificación (ERC sin errores; DRC con paridad esquemático-PCB, sin pistas sin conectar).

Las bibliotecas se registran con la ruta relativa `${KIPRJMOD}`.

### Modelos 3D ###

Casi todos los modelos 3D son los estándar de KiCad. Hay dos excepciones, que se buscan en `lib/3d/`:

* `ESP32-WROOM-32D-N4.step`, descargado de SnapMagic (SnapEDA).
* `QFN24_4X4X0P9-0P5_TDK.step`, del MPU-6050.

Ninguno de los dos está en el repositorio, porque la licencia de SnapMagic no permite redistribuir los modelos por separado. Para verlos en 3D hay que descargarlos de la página de cada componente y copiarlos a `lib/3d/`. Sin ellos, el PCB abre igual y solo faltan esos dos cuerpos en la vista 3D.
