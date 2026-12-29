# Nolvus Ultra · Conciliación de retenciones de las PR #30, #31 y #32

29 de noviembre de 2026

Se conciliaron **3.338 campos por identidad de registro y procedencia**, sin duplicados. Se recuperaron **624** en esta revisión. El gasto adicional fue **US$0** y el API Lock permaneció activo.

| Población | Retenidos de referencia | Recuperados antes | Recuperados ahora | Siguen retenidos | Total exportado de la población |
|---|---:|---:|---:|---:|---:|
| Primera producción · PR #30 | 3.099 | 744 | **513** | **1.842** | 18.120 de 19.962 |
| Cohorte 1 · PR #31 | 101 | 78 | **5** | **18** | 932 de 950 |
| Cohorte 2 · PR #32 | 138 | 0 | **106** | **32** | 1.291 de 1.323 |
| **Total** | **3.338** | **822** | **624** | **1.892** | **20.343 de 22.235** |

Los recuentos de partida de las cohortes 1 y 2 ya descontaban las recuperaciones documentadas de 44 y 30 campos. La revisión actual editó **101** candidatas y conservó los textos de los **523** campos recuperados restantes.

## Recuperación por origen y causa

| Origen | #30 | #31 | #32 | Total |
|---|---:|---:|---:|---:|
| Legacy of the Dragonborn | 203 | 0 | 0 | 203 |
| Vigilant | 105 | 0 | 0 | 105 |
| Fanatical Enemies | 90 | 0 | 0 | 90 |
| Adamant | 0 | 1 | 52 | 53 |
| Beyond Skyrim Bruma y BSAssets | 50 | 0 | 0 | 50 |
| Ordinator | 38 | 0 | 0 | 38 |
| Apachii Divine Elegance Store | 0 | 2 | 35 | 37 |
| Apocalypse | 26 | 0 | 0 | 26 |
| Interesting NPCs | 0 | 2 | 19 | 21 |
| Vokrii | 1 | 0 | 0 | 1 |
| **Total** | **513** | **5** | **106** | **624** |

| Causa principal | Recuperados ahora | Retenidos #30 | Retenidos #31 | Retenidos #32 |
|---|---:|---:|---:|---:|
| Dependencia de familia | 452 | 982 | 6 | 16 |
| Terminología o referencia | 152 | 661 | 3 | 9 |
| Fidelidad, cifras, fuente u ortografía | 9 | 53 | 2 | 2 |
| Inicial ilustrada pendiente | 11 | 115 | 0 | 2 |
| Incidencia estructural con candidata | 0 | 11 | 0 | 1 |
| Sin candidata íntegra | 0 | 20 | 7 | 2 |
| **Total** | **624** | **1.842** | **18** | **32** |

El registro de conciliación conserva el motivo por campo y los recibos disponibles. Las 1.004 dependencias siguen ligadas a familias con una observación abierta. Se evaluó la separación por identidad y se mantuvieron juntas las familias con observaciones abiertas. Los 673 avisos directos de terminología o referencias requieren cotejo por grupo. Algunos son variantes legítimas todavía sin evidencia suficiente. El diario con el ejemplo de paridad alterado conserva su retención.

## Mejoras implementadas y verificadas

- **Contexto y nombres.** Se usaron las denominaciones publicadas de «Malla del Señor» y «Sanación salvaje» como referencias para misión y tomo. Se normalizaron nombres de efectos de Vigilant, Fanatical Enemies, Ordinator y Adamant dentro de sus variantes comprobadas por Editor ID. Apachii conserva pieza, color, material y lado. Se mantuvieron las condiciones y las descripciones mecánicas.
- **QA de cifras y formato.** La comparación reconoce «tres objetos» en las dos entradas comprobadas de *Shattered Legacy* y sigue reteniendo una cantidad distinta. La detección de iniciales distingue el posesivo de `CYRODIIL'S` de una firma real. La composición exige texturas verificadas y admite aperturas contrastadas, como «Siete». Sigue reteniendo el número alterado y la textura ausente.
- **Glosario, memoria y prompt.** Las decisiones se guardaron en la capa aislada de recuperación. Se verificaron las huellas del glosario y la TM maestra, así como los hashes de recibos. El prompt y los contextos de los planes sellados se conservaron. Los ajustes de QA se aplican al revisar sus candidatas. Sol conserva el criterio selectivo vigente.
- **Continuidad.** Pasaron **430 pruebas offline**. Se cotejaron los casos reales de cifras, textos relacionados e iniciales y las pruebas confirmaron que los cambios de significado siguen activando la QA. La cobertura mide exportación provisional. Las regresiones respaldan los casos verificados.

## Paquete y continuidad

El ZIP acumulativo consolidado añade **492 campos DSD y 132 inline**. Las **19.850 entradas DSD anteriores** se conservaron. En las copias inline se compararon los subregistros para acreditar que solo varían los campos autorizados. Se verificaron ganadores, hashes y ausencia de destinos duplicados. La revisión anterior sigue disponible para revertir en un perfil clonado de MO2.

SHA-256 del ZIP `dd16b0f734278eb6ad2d0ad4dada69444cd39bff87567824e25775a369f34415`.

Las cohortes **3 y 4** conservan sus sellos y quedaron preparadas para partir de este acumulativo. La tercera mantiene **1.296 campos**, 149 solicitudes Luna previstas y **US$0,432669** de reserva incremental. La cuarta mantiene **1.333 campos**, 199 solicitudes Luna y **US$0,562827**. Cada cifra incluye US$0,02 para Sol si se justifica. Se verificaron manifiestos y destinos de ambas cohortes sin enviarlas.

Los **29 campos sin candidata íntegra** están separados del trabajo de producción. Para volver a solicitarlos a Luna, la reserva estimada es **US$0,140560 en 54 solicitudes**. El desglose es US$0,130736 para 20 campos históricos, US$0,002756 para siete de la cohorte 1 y US$0,007068 para dos de la cohorte 2. La reserva se estimó para una autorización separada. Los recibos, el registro por identidad y el ZIP se conservan en el espacio privado del proyecto.
