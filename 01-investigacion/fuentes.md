# Fuentes de investigación (Perplexity)

**Enlace compartido del hilo de Perplexity:** [(https://use.ai/share/57d87184-f6c5-4b61-a9f7-f8f02570067c)]


Me equivoque de aplicacion y volvi a hacer la busqueda en donde correspondia, Perplexity. 
[(https://www.perplexity.ai/session/fb838d8d-e375-499f-a486-ca83b2c53c02)]

---

## Búsqueda 1
- **Pregunta que hice:**Requerimiento: Riesgos habituales en alojamientos turísticos y en actividades de naturaleza. Tarea: los 5 riesgos principales, cada uno con probabilidad (1 a 5) e impacto (1 a 5).
- **Dato obtenido:** Riesgos principales del alojamiento y las actividades de naturaleza
Los cinco riesgos más relevantes para un lodge con cabañas, senderismo, avistaje de aves y kayak, con probabilidad (1 = muy baja, 5 = muy alta) e impacto (1 = leve, 5 = catastrófico):

#	Riesgo	Prob.	Impacto	Puntaje
1	Accidente de huésped en actividad guiada (caída en sendero, vuelco de kayak, lesión en traslado)	4	4	16
2	Incendio o daño de instalaciones por cortocircuito, cocina o tormenta eléctrica	2	5	10
3	Enfermedad o emergencia médica súbita del huésped (con o sin actividad)	4	3	12
4	Responsabilidad civil frente a terceros: caída en el predio, intoxicación alimentaria, daño a bienes del huésped	3	4	12
5	Accidentes laborales del personal (guías, mantenimiento, cocina) y no renovación/cancelaciones masivas	4	2	8
Notas de calificación. El riesgo 1 puntúa alto porque combina tres actividades con exposición física, guías a cargo y clientes sin experiencia en selva. El 3 es casi seguro en temporada (calor, deshidratación, cuadros gastrointestinales) pero rara vez grave si hay respuesta rápida. El 5 queda en 4×2 porque la frecuencia es alta (8 empleados, tareas con herramienta y machete) pero el impacto se contiene con ART y protocolos.

## Búsqueda 2
- **Pregunta que hice:**Requerimiento: Coberturas aplicables: responsabilidad civil, incendio, accidentes personales y asistencia al viajero. Tarea: los riesgos ordenados por prioridad (probabilidad × impacto), con grafico. 
- **Dato obtenido:** Riesgos ordenados por prioridad (probabilidad × impacto)
Prioridad	Riesgo	Prob.	Impacto	Puntaje
1	Accidente de huésped en actividad guiada	4	4	16
2	Emergencia médica / enfermedad del huésped	4	3	12
3	Responsabilidad civil frente a terceros	3	4	12
4	Incendio o daño de instalaciones	2	5	10
5	Accidente laboral del personal	4	2	8
Empate en 12 entre emergencia médica y RC: se prioriza la emergencia médica por ser el evento más frecuente en verano, y RC por su techo económico (un solo siniestro grave puede superar el valor de las instalaciones).

Gráfico de priorización


Puntaje (Probabilidad × Impacto)
16 |  ████████████████  Accidente de huésped en actividad guiada
12 |  ████████████      Emergencia médica del huésped
12 |  ████████████      Responsabilidad civil a terceros
10 |  ██████████        Incendio / daño de instalaciones
 8 |  ████████          Accidente laboral del personal
   +-----------------------------------------------
Matriz de riesgo (Probabilidad ↓ / Impacto →)

Prob. \ Imp.	2	3	4	5
5				
4	R5 · 8	R2 · 12	R1 · 16	
3			R3 · 12	
2				R4 · 10
Zona roja: R1 (16). Zona amarilla: R2, R3 (12) y R4 (10). Zona verde: R5 (8).

## Búsqueda 3
- **Pregunta que hice:**  Requerimiento: Marco regulatorio del seguro en la Argentina (Superintendencia de Seguros de la Nación) y exigencias de seguro para prestadores turísticos. Tarea: coberturas recomendadas, en orden de prioridad y con su justificación (tomá como referencia el valor a asegurar de Datos base del caso.
- **Dato obtenido:** Marco regulatorio y coberturas recomendadas
Marco regulatorio
SSN: la Superintendencia de Seguros de la Nación es el organismo de contralor del mercado asegurador argentino; autoriza aseguradoras, aprueba planes y condiciones, y registra a los productores asesores. Toda póliza debe estar emitida por una entidad autorizada por la SSN.
Ley 17.418 de Seguros: rige el contrato de seguro (interés asegurable, denuncia del siniestro, caducidades). Es el marco de derecho privado que ordena las pólizas. 
argentina.gob.ar
Exigencias al prestador turístico: no hay una obligación nacional general de RC para alojamientos; la exigencia baja por provincia, municipio y jurisdicción de área protegida. En Misiones, la Ley XXIII N° 10 (art. 9 inc. a) obliga a los prestadores de turismo alternativo a contar con responsabilidad civil, y la Resolución 845/22 (art. 6 inc. e) del Registro de Prestadores de Actividades Turísticas en Entornos Naturales suma accidentes personales. 
farello.com.ar
Si opera en Parque Nacional Iguazú (o predios bajo administración de APN), rige la Resolución 531/2019: RC comprensiva con adicional de turismo activo nombrando cada actividad, y accidentes personales para personal autónomo. 
argentina.gob.ar
Personal en relación de dependencia: ART obligatoria por Ley 24.557, con nómina presentada ante el organismo habilitante.
Turistas de Brasil y Paraguay: conviene exigir asistencia al viajero con cobertura en Argentina; para vehículos, la Carta Verde MERCOSUR es obligatoria y la contrata el país de registro. 
cancilleria.gob.ar
Coberturas recomendadas, en orden de prioridad
Base de referencia: valor a asegurar USD 250.000 (instalaciones y equipamiento); ingreso proyectado del lanzamiento = 300 noches × 45% × USD 90 ≈ USD 12.150/mes.

Responsabilidad civil comprensiva + adicional turismo activo — prioridad máxima. Es la cobertura que responde por el riesgo 1 y 3 (los de mayor puntaje) y la que exige la normativa provincial. Debe nombrar expresamente senderismo, avistaje, kayak y cena, y cubrir daños corporales, materiales y patrimoniales a terceros. Suma asegurada sugerida: USD 300.000 (por encima del valor de instalaciones, dado que una indemnización por incapacidad puede superarlo).
Accidentes personales para pasajeros y guías — prioridad alta. Paga sin discutir culpas, lo que resuelve rápido el siniestro y evita el juicio. En Misiones es requisito del registro. Suma sugerida: USD 50.000 por persona (muerte/incapacidad) + asistencia médica.
Incendio y siniestros patrimoniales (instalaciones y equipamiento) — prioridad alta. Riesgo 4: baja probabilidad, impacto máximo. Suma asegurada: USD 250.000 a valores de reposición, con cobertura de humo, caída de rayo y daños por tormenta, más lucro cesante por 3 meses (~USD 36.000) dado el carácter estacional del verano.
Asistencia al viajero (médica y farmacéutica en destino) — prioridad media-alta. Es la cobertura que espera el turista brasileño y paraguayo, y la que evita que el lodge adelante gastos de una evacuación desde la selva. Contratación por pasajero y por estadía.
ART y accidentes personales del personal — prioridad media. Obligatoria la ART; el complemento de AP cubre a guías monotributistas o temporales que la Ley de Riesgos de Trabajo no alcanza, exigido por APN si opera en predios administrados.
Excluyentes a verificar antes de firmar: si el kayak y el senderismo figuran por nombre (no basta "actividades de bajo riesgo"), franquicia, ámbito territorial, y que el lodge figure como asegurado —no solo el operador tercero que provea la excursión.

Fuente complementaria sobre criterios de pólizas y actividades nombradas: 
anfy.app








