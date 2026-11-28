# Sistema nervioso – Fisiología humana

**Nivel:** universitario – Medicina Humana  
**Unidad:** Fisiología del sistema nervioso  
**Propósito:** explicar cómo el sistema nervioso recibe, integra y transmite información para coordinar respuestas motoras, autónomas, cognitivas y homeostáticas.

## Índice

1. [Organización funcional](#1-organización-funcional)
2. [Neuronas y glía](#2-neuronas-y-células-gliales)
3. [Potencial de membrana y potencial de acción](#3-potencial-de-membrana-y-potencial-de-acción)
4. [Transmisión sináptica](#4-transmisión-sináptica)
5. [Neurotransmisores y receptores](#5-neurotransmisores-y-receptores)
6. [Organización sensitiva y motora](#6-organización-sensitiva-y-motora)
7. [Sistema nervioso autónomo](#7-sistema-nervioso-autónomo)
8. [Cuadros comparativos](#8-cuadros-comparativos)
9. [Datos clave para estudiar](#9-datos-clave-para-estudiar)
10. [Preguntas de autoevaluación](#10-preguntas-de-autoevaluación)
11. [Casos clínicos de integración](#11-casos-clínicos-de-integración)
12. [Referencias bibliográficas](#12-referencias-bibliográficas)

---

## 1. Organización funcional

El sistema nervioso es una red de comunicación que detecta cambios del medio interno y externo, procesa la información y genera respuestas. Participa en la homeostasis, el movimiento, la percepción, la conducta, la memoria y las funciones superiores.

### Divisiones anatómicas y funcionales

- **Sistema nervioso central (SNC):** encéfalo y médula espinal. Integra y procesa información.
- **Sistema nervioso periférico (SNP):** nervios craneales, nervios espinales, ganglios y receptores. Conecta el SNC con el resto del organismo.
- **Vía aferente o sensitiva:** lleva información desde receptores hacia el SNC.
- **Vía eferente o motora:** conduce órdenes desde el SNC hacia músculos y glándulas.
- **Sistema somático:** controla músculo esquelético y recibe sensibilidad somática y especial.
- **Sistema autónomo o vegetativo:** regula músculo liso, músculo cardíaco y glándulas. Incluye divisiones simpática, parasimpática y el sistema entérico.

### Mapa conceptual: organización general

```mermaid
flowchart TD
    A["Sistema nervioso"] --> B["SNC"]
    A --> C["SNP"]
    B --> D["Encéfalo"]
    B --> E["Médula espinal"]
    C --> F["Vía aferente"]
    C --> G["Vía eferente"]
    F --> H["Receptores sensoriales"]
    H --> I["Información al SNC"]
    I --> J["Integración"]
    J --> G
    G --> K["Sistema somático"]
    G --> L["Sistema autónomo"]
    K --> M["Músculo esquelético"]
    L --> N["Músculo liso, cardíaco y glándulas"]
```

### Secuencia funcional básica

**Estímulo → receptor → transducción → vía aferente → integración en SNC → vía eferente → efector → respuesta.**

La respuesta puede modificar el estímulo inicial mediante retroalimentación negativa, mecanismo central de la homeostasis.

---

## 2. Neuronas y células gliales

### Neurona

Es la unidad funcional especializada en recibir, integrar y transmitir señales electroquímicas.

- **Soma o cuerpo celular:** contiene núcleo y organelos; mantiene el metabolismo neuronal.
- **Dendritas:** reciben gran parte de las señales sinápticas.
- **Cono axónico/segmento inicial:** zona donde suele iniciarse el potencial de acción por su alta densidad de canales de Na⁺ dependientes de voltaje.
- **Axón:** conduce el potencial de acción.
- **Terminal presináptica:** libera neurotransmisores.

### Clasificación neuronal

- **Morfológica:** multipolares, bipolares y seudounipolares.
- **Funcional:** sensitivas (aferentes), motoras (eferentes) e interneuronas.

### Células gliales

| Célula | Localización | Función principal |
|---|---|---|
| Astrocito | SNC | Soporte metabólico, regulación del K⁺ extracelular, captación de neurotransmisores y participación en la barrera hematoencefálica |
| Oligodendrocito | SNC | Forma mielina alrededor de segmentos de varios axones |
| Microglía | SNC | Vigilancia inmunitaria y fagocitosis |
| Célula ependimaria | SNC | Reviste ventrículos y conducto central; participa en dinámica del LCR |
| Célula de Schwann | SNP | Forma mielina de un segmento de un axón periférico y favorece la reparación axonal |
| Célula satélite | Ganglios del SNP | Regula el microambiente alrededor de somas neuronales |

**Mielina:** aislamiento eléctrico que aumenta la velocidad de conducción. En axones mielinizados, el potencial de acción se regenera en los nodos de Ranvier: conducción saltatoria.

---

## 3. Potencial de membrana y potencial de acción

### Potencial de membrana en reposo

Es la diferencia de voltaje entre el interior y el exterior celular. En muchas neuronas se encuentra alrededor de −70 mV, aunque varía según el tipo neuronal y las condiciones experimentales.

Se explica por:
1. Distribución desigual de iones: K⁺ alto intracelular; Na⁺ y Cl⁻ generalmente más altos extracelularmente.
2. Permeabilidad selectiva de la membrana, especialmente a K⁺ en reposo.
3. Aniones intracelulares no difusibles.
4. Bomba Na⁺/K⁺-ATPasa, que expulsa 3 Na⁺ e introduce 2 K⁺ por ATP hidrolizado. Mantiene gradientes iónicos y es electrogénica, pero no es la causa inmediata única del potencial de reposo.

### Potencial de acción

Cambio rápido y transitorio del potencial de membrana que permite transmitir señales a lo largo del axón.

1. **Reposo:** canales de Na⁺ y K⁺ dependientes de voltaje predominantemente cerrados.
2. **Umbral:** la despolarización alcanza el nivel necesario para activar suficientes canales de Na⁺.
3. **Despolarización:** apertura rápida de canales de Na⁺; entra Na⁺ y el potencial se hace menos negativo y puede volverse positivo.
4. **Repolarización:** inactivación de canales de Na⁺ y apertura de canales de K⁺; sale K⁺.
5. **Hiperpolarización posterior:** la conductancia de K⁺ permanece elevada transitoriamente.
6. **Retorno al reposo:** se restablecen las condiciones basales por la dinámica de canales y los mecanismos de transporte.

### Mapa conceptual: potencial de acción

```mermaid
flowchart TD
    A["Estímulo despolarizante"] --> B{"¿Alcanza el umbral?"}
    B -- "No" --> C["No se genera potencial de acción"]
    B -- "Sí" --> D["Apertura de canales de Na⁺"]
    D --> E["Entrada de Na⁺"]
    E --> F["Despolarización rápida"]
    F --> G["Inactivación de canales de Na⁺"]
    G --> H["Apertura de canales de K⁺"]
    H --> I["Salida de K⁺"]
    I --> J["Repolarización"]
    J --> K["Hiperpolarización transitoria"]
    K --> L["Retorno al potencial de reposo"]
```

### Períodos refractarios

- **Absoluto:** no puede generarse otro potencial de acción, porque una proporción importante de canales de Na⁺ está inactivada.
- **Relativo:** puede generarse otro potencial, pero requiere un estímulo mayor debido a la hiperpolarización y a la conductancia de K⁺ aún elevada.

### Propiedades

- **Todo o nada:** una vez alcanzado el umbral, el potencial de acción tiene amplitud estereotipada en una fibra dada.
- **Propagación no decremental:** conserva su amplitud porque se regenera a lo largo del axón.
- **Codificación de intensidad:** un estímulo más intenso suele aumentar la frecuencia de potenciales de acción y/o reclutar más fibras, no la amplitud de cada potencial.

---

## 4. Transmisión sináptica

La sinapsis es la unión funcional mediante la cual una neurona comunica información a otra célula.

### Sinapsis química

1. El potencial de acción llega a la terminal presináptica.
2. Se abren canales de Ca²⁺ dependientes de voltaje.
3. Entra Ca²⁺ al terminal.
4. El Ca²⁺ activa la maquinaria de fusión vesicular.
5. Se libera neurotransmisor por exocitosis.
6. El neurotransmisor se une a receptores postsinápticos.
7. Se modifica la conductancia iónica o una vía de señalización.
8. La señal termina por recaptación, degradación enzimática o difusión.

### Sinapsis eléctrica

Las células se comunican mediante uniones comunicantes (gap junctions), que permiten el paso directo de corriente iónica entre células. Suele ser muy rápida y puede sincronizar actividad; la dirección puede ser bidireccional, según la unión.

### Potenciales postsinápticos

- **PPSE (potencial postsináptico excitador):** despolarización que aumenta la probabilidad de alcanzar el umbral.
- **PPSI (potencial postsináptico inhibidor):** cambio que reduce la probabilidad de disparo, por hiperpolarización o por inhibición por derivación (aumento de conductancia que amortigua cambios de voltaje).

La integración ocurre mediante:
- **Sumación temporal:** potenciales sucesivos de una misma entrada se superponen.
- **Sumación espacial:** potenciales de distintas entradas coinciden en el tiempo.
- **Integración axónica:** el segmento inicial integra señales excitadoras e inhibidoras.

---

## 5. Neurotransmisores y receptores

| Neurotransmisor | Receptores/acción general | Funciones destacadas |
|---|---|---|
| Acetilcolina (ACh) | Nicotínicos ionotrópicos; muscarínicos metabotrópicos | Unión neuromuscular, ganglios autónomos, funciones parasimpáticas y modulación central |
| Glutamato | AMPA, NMDA, kainato y metabotrópicos | Principal neurotransmisor excitador del SNC; plasticidad sináptica |
| GABA | GABA-A ionotrópico; GABA-B metabotrópico | Principal neurotransmisor inhibidor del encéfalo adulto |
| Glicina | Receptor ionotrópico | Inhibición, especialmente en médula espinal y tronco encefálico |
| Dopamina | Receptores D1-like y D2-like | Movimiento, motivación, recompensa y modulación endocrina |
| Noradrenalina | Receptores α y β adrenérgicos | Alerta, atención y respuesta simpática |
| Serotonina (5-HT) | Diversas familias receptoras | Estado de ánimo, sueño, apetito, dolor y funciones gastrointestinales |
| Histamina | Receptores H1–H3 en SNC, entre otros | Vigilia y regulación de funciones centrales |
| Sustancia P | Receptor NK1 | Transmisión y modulación nociceptiva |

**Importante:** el efecto depende del receptor, la célula y el contexto. No debe afirmarse que un neurotransmisor es siempre excitador o siempre inhibidor.

### Receptores ionotrópicos y metabotrópicos

- **Ionotrópicos:** son canales activados por ligando; generan respuestas rápidas.
- **Metabotrópicos:** activan proteínas G y segundos mensajeros; suelen tener respuestas más lentas y moduladoras, con efectos más prolongados.

---

## 6. Organización sensitiva y motora

### Vías sensitivas

Los receptores convierten energía mecánica, térmica, química o luminosa en señales eléctricas: proceso llamado **transducción sensorial**.

- **Cordones posteriores–lemnisco medial:** tacto discriminativo, vibración y propiocepción consciente. Cruza principalmente en el bulbo raquídeo.
- **Sistema anterolateral/espinotalámico:** dolor, temperatura y parte del tacto grosero. Las fibras suelen cruzar en la médula espinal cerca del nivel de entrada.
- **Vías espinocerebelosas:** llevan información propioceptiva al cerebelo para coordinación motora.

### Vías motoras

- **Corticoespinal:** control voluntario, especialmente de movimientos finos y fraccionados.
- **Vías del tronco encefálico:** contribuyen a postura, equilibrio, tono y orientación de cabeza y cuerpo.
- **Unidad motora:** una motoneurona alfa y todas las fibras musculares que inerva.

### Reflejo medular

Arco reflejo básico:
**receptor → neurona aferente → centro integrador → neurona eferente → efector.**

El reflejo miotático se activa por el estiramiento muscular detectado por los husos musculares y contribuye al mantenimiento del tono y la postura.

---

## 7. Sistema nervioso autónomo

Regula funciones involuntarias del músculo liso, músculo cardíaco y glándulas.

### Organización

La vía eferente autónoma clásica utiliza dos neuronas:
1. Neurona preganglionar, con soma en el SNC.
2. Neurona posganglionar, con soma en un ganglio autónomo.

Todas las neuronas preganglionares simpáticas y parasimpáticas liberan ACh sobre receptores nicotínicos neuronales en el ganglio. La mayoría de las neuronas posganglionares parasimpáticas liberan ACh sobre receptores muscarínicos. La mayoría de las posganglionares simpáticas liberan noradrenalina sobre receptores adrenérgicos; existen excepciones, como las fibras simpáticas que inervan glándulas sudoríparas ecrinas, que liberan ACh.

### Comparación funcional

| Característica | Simpático | Parasimpático |
|---|---|---|
| Origen | Toracolumbar (T1–L2, descripción clásica) | Craneosacro |
| Función global | Moviliza recursos ante demanda | Favorece mantenimiento, digestión y recuperación |
| Ganglios | Cerca de columna vertebral o delante de ella | Cerca del órgano o dentro de él |
| Fibras | Preganglionares generalmente cortas; posganglionares largas | Preganglionares generalmente largas; posganglionares cortas |
| Neurotransmisor posganglionar típico | Noradrenalina | Acetilcolina |
| Corazón | Aumenta frecuencia y contractilidad | Disminuye frecuencia |
| Pupila | Midriasis | Miosis |
| Tubo digestivo | Disminuye generalmente motilidad y secreción | Aumenta generalmente motilidad y secreción |

El efecto autónomo depende del órgano, subtipo de receptor y estado fisiológico. Las dos divisiones no siempre actúan como simples antagonistas.

### Receptores autónomos

- **Nicotínicos neuronales (Nn):** ganglios autónomos y médula suprarrenal.
- **Muscarínicos:** órganos efectores parasimpáticos y algunos efectores simpáticos colinérgicos.
- **Adrenérgicos α y β:** efectores simpáticos que responden a noradrenalina/adrenalina.

---

## 8. Cuadros comparativos

### SNC frente a SNP

| Característica | SNC | SNP |
|---|---|---|
| Componentes | Encéfalo y médula espinal | Nervios, ganglios y terminaciones |
| Función predominante | Integración y procesamiento | Comunicación entre SNC y tejidos |
| Mielina | Oligodendrocitos | Células de Schwann |
| Tejido de soporte | Astrocitos, microglía, ependimarias y otras | Células satélite y de Schwann |

### Potencial graduado frente a potencial de acción

| Característica | Potencial graduado | Potencial de acción |
|---|---|---|
| Amplitud | Variable según estímulo | Estereotipada en una fibra |
| Umbral | No requiere umbral fijo para existir | Requiere alcanzar umbral |
| Propagación | Decremental | No decremental |
| Sumación | Temporal y espacial | No se suman en amplitud |
| Localización típica | Dendritas y soma; receptores | Segmento inicial y axón |
| Función | Integrar señales | Transmitir señales a distancia |

### Sinapsis química frente a eléctrica

| Característica | Química | Eléctrica |
|---|---|---|
| Mecanismo | Neurotransmisor y receptor | Paso de corriente por gap junctions |
| Velocidad | Presenta retardo sináptico | Muy rápida |
| Dirección | Generalmente unidireccional | Frecuentemente bidireccional |
| Modulación | Amplia | Más limitada |
| Plasticidad | Alta | Variable, generalmente menor |

### Receptores ionotrópicos frente a metabotrópicos

| Característica | Ionotrópico | Metabotrópico |
|---|---|---|
| Estructura funcional | Canal activado por ligando | Receptor acoplado a proteína G u otra vía |
| Inicio | Rápido | Generalmente más lento |
| Duración | Habitualmente breve | Puede ser prolongada |
| Efecto | Cambia directamente el flujo iónico | Modula canales, enzimas y segundos mensajeros |
| Ejemplos | Nicotínico, GABA-A, AMPA | Muscarínico, GABA-B, dopaminérgico |

### Simpático frente a parasimpático

Consultar la tabla de la sección 7. Para estudiar, relacionar siempre origen, longitud de fibras, neurotransmisor y receptor con la respuesta del órgano.

---

## 9. Datos clave para estudiar

1. La neurona recibe, integra y transmite información; la glía mantiene y modula el entorno neuronal.
2. La mielina aumenta la velocidad de conducción al permitir conducción saltatoria entre nodos de Ranvier.
3. El potencial de reposo depende principalmente de gradientes iónicos y permeabilidad selectiva, especialmente al K⁺.
4. La Na⁺/K⁺-ATPasa mantiene los gradientes: 3 Na⁺ salen y 2 K⁺ entran por ATP.
5. La fase ascendente del potencial de acción neuronal típico se debe a entrada de Na⁺; la repolarización, a salida de K⁺.
6. El período refractario absoluto se relaciona con la inactivación de canales de Na⁺.
7. El Ca²⁺ presináptico desencadena la liberación vesicular del neurotransmisor.
8. El glutamato es el principal neurotransmisor excitador del SNC; GABA es el principal inhibidor del encéfalo adulto.
9. Todas las neuronas preganglionares autónomas liberan acetilcolina.
10. El simpático tiene origen toracolumbar; el parasimpático, craneosacro.
11. La intensidad del estímulo se codifica, entre otros mecanismos, por frecuencia de descarga y reclutamiento de fibras.
12. La integración sináptica determina si la neurona postsináptica alcanza el umbral.

---

## 10. Preguntas de autoevaluación

### Opción múltiple

**1. ¿Qué célula forma mielina en el sistema nervioso central?**

A. Célula de Schwann  
B. Oligodendrocito  
C. Astrocito  
D. Microglía  

**Respuesta:** B. El oligodendrocito mieliniza segmentos de varios axones en el SNC.

**2. ¿Cuál es el evento que desencadena directamente la exocitosis de neurotransmisor en una sinapsis química típica?**

A. Salida de Cl⁻  
B. Entrada de Ca²⁺ presináptico  
C. Inactivación de canales de Na⁺  
D. Activación de la bomba Na⁺/K⁺  

**Respuesta:** B. La entrada de Ca²⁺ activa la maquinaria de fusión de vesículas.

**3. La fase ascendente del potencial de acción neuronal típico se debe principalmente a:**

A. Salida de K⁺  
B. Entrada de Na⁺  
C. Entrada de Cl⁻  
D. Salida de Ca²⁺  

**Respuesta:** B. La apertura de canales de Na⁺ dependientes de voltaje produce despolarización rápida.

**4. ¿Qué neurotransmisor es el principal inhibidor del encéfalo adulto?**

A. Glutamato  
B. Dopamina  
C. GABA  
D. Acetilcolina  

**Respuesta:** C. El GABA ejerce gran parte de la inhibición sináptica encefálica.

**5. Las neuronas preganglionares simpáticas liberan principalmente:**

A. Noradrenalina  
B. Dopamina  
C. Acetilcolina  
D. Serotonina  

**Respuesta:** C. La acetilcolina actúa sobre receptores nicotínicos neuronales del ganglio.

**6. La vía de cordones posteriores–lemnisco medial conduce principalmente:**

A. Dolor y temperatura  
B. Vibración, tacto discriminativo y propiocepción consciente  
C. Olfato y gusto  
D. Visión  

**Respuesta:** B. Esta vía transmite modalidades sensitivas finas y propioceptivas.

### Preguntas de desarrollo

1. Explique cómo se genera y propaga un potencial de acción.
2. Diferencie sumación temporal y espacial.
3. Describa el mecanismo de transmisión de una sinapsis química.
4. Compare la organización anatómica y funcional del sistema simpático y parasimpático.
5. Explique cómo la mielina modifica la velocidad de conducción.

---

## 11. Casos clínicos de integración

### Caso 1. Desmielinización periférica

Un paciente presenta debilidad progresiva, parestesias y disminución de reflejos osteotendinosos. Los estudios de conducción nerviosa muestran enlentecimiento de la conducción.

**Análisis fisiológico:**
- La mielina permite que la corriente se propague eficazmente entre nodos de Ranvier.
- La pérdida de mielina aumenta la fuga de corriente y altera la conducción saltatoria.
- Puede producir enlentecimiento, dispersión temporal o bloqueo de conducción.

**Pregunta:** ¿Qué célula glial se afecta principalmente en una neuropatía desmielinizante periférica?

**Respuesta orientativa:** célula de Schwann. En una desmielinización central, la célula implicada sería el oligodendrocito.

### Caso 2. Alteración de la unión neuromuscular

Una persona presenta ptosis y fatiga muscular que empeoran con la actividad repetida y mejoran parcialmente con el reposo.

**Análisis fisiológico:**
- La unión neuromuscular utiliza acetilcolina.
- La ACh se une a receptores nicotínicos musculares de la placa motora.
- La activación genera un potencial de placa terminal que, si alcanza umbral, desencadena un potencial de acción muscular.
- Una reducción funcional de receptores nicotínicos disminuye el margen de seguridad de la transmisión neuromuscular.

**Pregunta:** ¿Qué mecanismo explica la debilidad fatigable en la miastenia gravis?

**Respuesta orientativa:** autoanticuerpos contra componentes postsinápticos de la unión neuromuscular, con frecuencia el receptor nicotínico de ACh, reducen la eficacia de la transmisión.

### Caso 3. Respuesta simpática

Un estudiante se enfrenta a una situación de estrés agudo y presenta taquicardia, dilatación pupilar y disminución transitoria de la actividad digestiva.

**Análisis fisiológico:**
- Se incrementa la actividad simpática.
- La noradrenalina posganglionar y la adrenalina circulante actúan sobre receptores adrenérgicos.
- La activación β1 cardíaca aumenta frecuencia y contractilidad.
- La activación α1 del músculo radial del iris favorece midriasis.
- La actividad digestiva suele disminuir por modulación autonómica.

**Pregunta:** ¿Por qué no debe considerarse que todos los efectos simpáticos dependen exclusivamente de noradrenalina?

**Respuesta orientativa:** porque la médula suprarrenal libera adrenalina y noradrenalina a la sangre, y existen excepciones colinérgicas en algunas fibras simpáticas posganglionares.

---

## 12. Referencias bibliográficas

- Barrett, K. E., Barman, S. M., Brooks, H. L., & Yuan, J. X.-J. (2019). *Ganong. Fisiología médica* (26.ª ed.). McGraw-Hill Education.
- Boron, W. F., & Boulpaep, E. L. (2017). *Medical physiology* (3rd ed.). Elsevier.
- Costanzo, L. S. (2018). *Physiology* (6th ed.). Elsevier.
- Hall, J. E., & Hall, M. E. (2021). *Guyton and Hall textbook of medical physiology* (14th ed.). Elsevier.
- Kandel, E. R., Koester, J. D., Mack, S. H., & Siegelbaum, S. A. (2021). *Principles of neural science* (6th ed.). McGraw Hill.

**Nota bibliográfica:** verifica la edición y los datos editoriales de acuerdo con el ejemplar que utilices. Las referencias están presentadas en formato APA adaptado a libros de texto; añade DOI o URL solo cuando corresponda a una versión consultada en línea.
