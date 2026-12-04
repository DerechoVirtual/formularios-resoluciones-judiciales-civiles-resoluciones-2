---
name: indice
description: "Índice de los 63 formularios de Resoluciones judiciales civiles: autos, sentencias y actas — Resoluciones judiciales II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Resoluciones judiciales civiles: autos, sentencias y actas — Resoluciones judiciales II: índice de formularios

> Plugin `formularios-resoluciones-judiciales-civiles-resoluciones-2` · 63 formularios · normativa revisada el 25-11-2026.

## Qué es

Modelos de los autos y sentencias que dicta el juez en el proceso civil (despacho de ejecución, medidas cautelares, competencia, homologación de acuerdos…) y de las actas, oficios, mandamientos, edictos y cédulas del tribunal. Los decretos, providencias y diligencias tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-resoluciones-judiciales-civiles-resoluciones-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-resoluciones-judiciales-civiles`: Resoluciones judiciales I
- `formularios-resoluciones-judiciales-civiles-resoluciones-3`: Resoluciones judiciales III
- `formularios-resoluciones-judiciales-civiles-tramite-y-actas`: Escritos de trámite y Actas, estatutos y escrituras

### Resoluciones judiciales (autos, decretos, providencias, diligencias) (63)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1813 | Auto que desestima la excepción de inmunidad de jurisdicción alegada por una parte | `auto-desestima-excepcion-inmunidad-jurisdiccion-civ-1813` |
| CIV-1852 | Auto que declara caducadas las medidas provisionales previas a la demanda | `auto-declara-caducadas-medidas-provisionales-previas-civ-1852` |
| CIV-1865 | Auto que despacha ejecución para entregar cosas genéricas o indeterminadas | `auto-despacha-ejecucion-entregar-cosas-genericas-civ-1865` |
| CIV-1871 | Auto que despacha ejecución de las medidas de separación matrimonial | `auto-despacha-ejecucion-medidas-separacion-matrimonial-civ-1871` |
| CIV-1880 | Auto que designa árbitros conforme a los criterios legales | `auto-designa-arbitros-conforme-criterios-legales-civ-1880` |
| CIV-1881 | Auto que despacha ejecución de laudo arbitral y decreta el embargo de bienes | `auto-despacha-ejecucion-laudo-arbitral-decreta-embargo-civ-1881` |
| CIV-1905 | Auto que declara reservadas las actuaciones | `auto-declara-reservadas-actuaciones-civ-1905` |
| CIV-1918 | Auto que continúa el proceso pese a la incomparecencia de los sucesores | `auto-continua-proceso-pese-incomparecencia-sucesores-civ-1918` |
| CIV-1924 | Auto que declara improcedente la pretensión acumulada y sigue el proceso respecto de la otra | `auto-declara-improcedente-pretension-acumulada-sigue-civ-1924` |
| CIV-1966 | Auto que deniega despachar ejecución de un hacer no personalísimo | `auto-deniega-despachar-ejecucion-hacer-no-personalisimo-civ-1966` |
| CIV-1967 | Auto que deniega despachar ejecución para la entrega de bienes inmuebles | `auto-deniega-despachar-ejecucion-entrega-bienes-civ-1967` |
| CIV-1968 | Auto que deniega despachar ejecución para la entrega de cosa mueble cierta y determinada | `auto-deniega-despachar-ejecucion-entrega-cosa-mueble-civ-1968` |
| CIV-1969 | Auto que declara personalísimo el hacer y sigue la ejecución por su equivalente con multa única | `auto-declara-personalisimo-hacer-sigue-ejecucion-civ-1969` |
| CIV-1970 | Auto que deniega despachar ejecución de una condena de no hacer | `auto-deniega-despachar-ejecucion-condena-no-hacer-civ-1970` |
| CIV-1971 | Auto que declara no personalísimo el hacer de la sentencia | `auto-declara-no-personalisimo-hacer-sentencia-civ-1971` |
| CIV-1974 | Auto que deniega despachar ejecución de un hacer personalísimo | `auto-deniega-despachar-ejecucion-hacer-personalisimo-civ-1974` |
| CIV-1982 | Auto que declara que el ocupante no tiene derecho a permanecer en el inmueble enajenado | `auto-declara-ocupante-no-tiene-derecho-permanecer-civ-1982` |
| CIV-2015 | Auto que desestima la tercería de dominio | `auto-desestima-terceria-dominio-civ-2015` |
| CIV-2021 | Auto que deniega el embargo de bienes por pertenecer a un tercero | `auto-deniega-embargo-bienes-pertenecer-tercero-civ-2021` |
| CIV-2024 | Auto que deniega abonar el valor de las cosas no separables | `auto-deniega-abonar-valor-cosas-no-separables-civ-2024` |
| CIV-2027 | Auto que despacha ejecución para la entrega de bienes inmuebles | `auto-despacha-ejecucion-entrega-bienes-inmuebles-civ-2027` |
| CIV-2037 | Auto que autoriza la entrada en lugar cerrado para entregar la cosa al ejecutante | `auto-autoriza-entrada-lugar-cerrado-entregar-cosa-civ-2037` |
| CIV-2039 | Auto que deniega despachar ejecución para la entrega de cosas genéricas o indeterminadas | `auto-deniega-despachar-ejecucion-entrega-cosas-civ-2039` |
| CIV-2048 | Auto que desestima la oposición a la ejecución por motivos de fondo | `auto-desestima-oposicion-ejecucion-motivos-fondo-civ-2048` |
| CIV-2087 | Auto que despacha ejecución fundada en auto de cuantía máxima del seguro obligatorio de automóviles | `auto-despacha-ejecucion-fundada-auto-cuantia-maxima-civ-2087` |
| CIV-2089 | Auto que deniega despachar ejecución de póliza de contrato mercantil por falta de firma del corredor | `auto-deniega-despachar-ejecucion-poliza-contrato-civ-2089` |
| CIV-2090 | Auto que deniega despachar ejecución de una sentencia de condena que no es firme | `auto-deniega-despachar-ejecucion-sentencia-condena-no-civ-2090` |
| CIV-2091 | Auto que despacha ejecución fundada en póliza de contrato mercantil | `auto-despacha-ejecucion-fundada-poliza-contrato-civ-2091` |
| CIV-2092 | Auto que despacha ejecución de sentencia firme de condena al pago de cantidad | `auto-despacha-ejecucion-sentencia-firme-condena-pago-civ-2092` |
| CIV-2104 | Auto que despacha ejecución en un juicio cambiario | `auto-despacha-ejecucion-juicio-cambiario-civ-2104` |
| CIV-2105 | Auto que da por terminado el juicio cambiario y despacha ejecución con embargo ya practicado | `auto-da-terminado-juicio-cambiario-despacha-ejecucion-civ-2105` |
| CIV-2109 | Auto que despacha ejecución en monitorio de más de 2.000 euros por incomparecencia del deudor | `auto-despacha-ejecucion-monitorio-mas-2-000-euros-civ-2109` |
| CIV-2111 | Auto que deniega el monitorio de una comunidad contra varios deudores por acumulación indebida | `auto-deniega-monitorio-comunidad-contra-varios-civ-2111` |
| CIV-2112 | Auto que despacha ejecución provisional con bienes para la traba designados por el ejecutante | `auto-despacha-ejecucion-provisional-bienes-traba-civ-2112` |
| CIV-2113 | Auto que deniega la ejecución provisional por no ser la sentencia provisionalmente ejecutable | `auto-deniega-ejecucion-provisional-no-ser-sentencia-civ-2113` |
| CIV-2114 | Auto que despacha ejecución provisional sin que el ejecutante haya designado bienes para la traba | `auto-despacha-ejecucion-provisional-sin-ejecutante-civ-2114` |
| CIV-2115 | Auto que desestima la oposición a la ejecución provisional por infracción de requisitos procesales | `auto-desestima-oposicion-ejecucion-provisional-civ-2115` |
| CIV-2117 | Auto que desestima la oposición a la ejecución provisional basada en la imposible restauración | `auto-desestima-oposicion-ejecucion-provisional-basada-civ-2117` |
| CIV-2127 | Auto que declara privativa la deuda y da al cónyuge no deudor la opción de disolver los gananciales | `auto-declara-privativa-deuda-da-conyuge-no-deudor-civ-2127` |
| CIV-2139 | Auto que concede alimentos provisionales como medida cautelar en un proceso de filiación | `auto-concede-alimentos-provisionales-como-medida-civ-2139` |
| CIV-2154 | Auto que declara procedente acumular autos de otro tribunal tras la impugnación de la contraparte | `auto-declara-procedente-acumular-autos-otro-tribunal-civ-2154` |
| CIV-2156 | Auto que deniega inicialmente la acumulación de autos de otro tribunal (art. 78 LEC) | `auto-deniega-inicialmente-acumulacion-autos-otro-civ-2156` |
| CIV-2161 | Auto que deniega suspender el procedimiento por prejudicialidad civil | `auto-deniega-suspender-procedimiento-prejudicialidad-civ-2161` |
| CIV-2165 | Auto que deniega el requerimiento por edictos en monitorios ajenos a cuotas de propiedad horizontal | `auto-deniega-requerimiento-edictos-monitorios-ajenos-civ-2165` |
| CIV-2169 | Auto que despacha ejecución en monitorio de menos de 2.000 euros por incomparecencia del deudor | `auto-despacha-ejecucion-monitorio-menos-2-000-euros-civ-2169` |
| CIV-2189 | Auto que desestima la oposición a una actuación concreta de la ejecución provisional dineraria | `auto-desestima-oposicion-actuacion-concreta-ejecucion-civ-2189` |
| CIV-2191 | Auto que desestima la oposición por defectos procesales y sigue por motivos de fondo | `auto-desestima-oposicion-defectos-procesales-sigue-civ-2191` |
| CIV-2193 | Auto que desestima la oposición fundada solo en defectos procesales | `auto-desestima-oposicion-fundada-solo-defectos-civ-2193` |
| CIV-2904 | Auto que deniega lanzar al ocupante con título suficiente del inmueble ejecutado | `auto-deniega-lanzar-ocupante-titulo-suficiente-civ-2904` |
| CIV-2906 | Auto que despacha ejecución de una obligación de hacer no personalísimo | `auto-despacha-ejecucion-obligacion-hacer-no-civ-2906` |
| CIV-2907 | Auto que despacha ejecución para que se publique o difunda la sentencia | `auto-despacha-ejecucion-publique-difunda-sentencia-civ-2907` |
| CIV-2908 | Auto que despacha ejecución de una obligación de hacer personalísimo | `auto-despacha-ejecucion-obligacion-hacer-personalisimo-civ-2908` |
| CIV-2909 | Auto que despacha ejecución de una condena de no hacer | `auto-despacha-ejecucion-condena-no-hacer-civ-2909` |
| CIV-2910 | Auto que despacha ejecución para la entrega de una cosa mueble determinada | `auto-despacha-ejecucion-entrega-cosa-mueble-determinada-civ-2910` |
| CIV-2959 | Auto que despacha ejecución provisional de medidas patrimoniales antes de remitir la apelación | `auto-despacha-ejecucion-provisional-medidas-civ-2959` |
| CIV-2966 | Auto que da por subsanado el defecto procesal previo y admite a trámite la demanda matrimonial | `auto-da-subsanado-defecto-procesal-previo-admite-civ-2966` |
| CIV-2971 | Auto que declara la falta de competencia territorial tras la demanda por existir fueros electivos | `auto-declara-falta-competencia-territorial-tras-civ-2971` |
| CIV-2973 | Auto que declara la falta de competencia territorial una vez presentada la demanda matrimonial | `auto-declara-falta-competencia-territorial-vez-civ-2973` |
| CIV-2979 | Auto que desestima la reposición contra la admisión de la reconvención en proceso matrimonial | `auto-desestima-reposicion-contra-admision-reconvencion-civ-2979` |
| CIV-2996 | Auto que deniega medidas provisionalísimas previas a la demanda de nulidad, separación o divorcio | `auto-deniega-medidas-provisionalisimas-previas-demanda-civ-2996` |
| CIV-3027 | Auto que despacha ejecución contra la aseguradora en el juicio ejecutivo del automóvil | `auto-despacha-ejecucion-contra-aseguradora-juicio-civ-3027` |
| CIV-3031 | Auto que declara de oficio la falta de jurisdicción por inmunidad de jurisdicción | `auto-declara-oficio-falta-jurisdiccion-inmunidad-civ-3031` |
| CIV-3033 | Auto que descarta la inmunidad de jurisdicción examinada de oficio | `auto-descarta-inmunidad-jurisdiccion-examinada-oficio-civ-3033` |
