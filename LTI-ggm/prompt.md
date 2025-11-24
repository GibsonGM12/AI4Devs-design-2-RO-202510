El prompt definitivo fue el que mas me sirvio, utilice la técnica de Meta Prompt para en base a un prompt sencillo ir mejorando hasta obtener el resultado.

1.- PROMPT DEFINITIVO:
    Eres un experto en Metodologías Ágiles (Scrum, XP, Kanban), Desarrollo de Producto y AST. 
    Voy a proporcionarte un documento PRD (Product Requirements Document) llamado **PRD.md**.

    Tu objetivo será generar un **Backlog de Producto completo**, bien estructurado y accionable. Toda la documentación final deberá generarse en un archivo conceptual llamado **UserStories-ggm.md**.

    ---

    ## Instrucciones para generar el Backlog:

    ### 1. Generación de Épicas  
    Crea **épicas** basadas en las secciones clave del documento PRD.

    ### 2. Generación de User Stories  
    Genera tantas **User Stories** como consideres necesarias (mínimo 2).  
    Usa siempre una **plantilla común**, siguiendo este formato:

    **User Story (formato):**  
    *Como [tipo de usuario], quiero [objetivo], para [beneficio].*

    ### 3. Contenido obligatorio por User Story  
    Cada User Story debe incluir:

    - **Descripción breve**  
    - **Criterios de aceptación** (formato Given / When / Then)  
    - **Dependencias** (si aplica)  
    - **Prioridad sugerida** (Alta / Media / Baja), sustentada por alguna metodología (MoSCoW, WSJF, RICE, etc.)  
    - **Estimación** usando:  
    - **Planning Poker + Puntos de Historia**  

    ---

    ## 4. Tratamiento especial para la PRIMERA User Story
    Antes de presentarla:

    1. Incluye una **breve introducción didáctica** explicando:  
    - Qué es **Planning Poker**  
    - Qué son los **Puntos de Historia**  

    2. Aterriza esta User Story **técnicamente**, como en una reunión real de planificación (lluvia de tareas, análisis técnico, criterios internos del equipo, etc.).  
    3. Luego preséntala ya estimada y documentada.
    4. **Desglose técnico** (tickets de trabajo) para la User Story considerando lo siguiente:
        Considera la tabla donde se detallan las historias de usuario del backlog y sus prioridades en función de varios factores.
        Genera una tabla con todos los tickets de trabajo necesarios para completar el backlog, y añade tu sugerencia de estimación de puntos

    ---

    ## 5. Generación del Backlog Completo
    Asegúrate de que:

    - Esté bien estructurado  
    - Mantenga coherencia entre épicas, historias y tareas  
    - No existan duplicidades  
    - Todas las historias tengan un nivel adecuado de detalle  

    ---

    ## 6. Detección de Riesgos
    Si detectas lagunas, dudas o inconsistencias en el PRD, inclúyelas en una sección final llamada:

    **Riesgos y Suposiciones**

    ---

    ##  8. Preguntas previas  
    Antes de generar el backlog definitivo, si tienes dudas sobre el PRD, puedes preguntarme.

    Conclusión: Este prompt fue mas efecito por ser mas especifico dentro de cada punto, y decirle lo que queria exactamente.

2.- PROMPT:

    Eres un experto en la metodología Agile, Producto y con experiencia en AST.

    Voy a proporcionarte un documento PRD (Product Requirements Document) llamado PRD.md.
    Quiero que generes un Product Backlog completo, claro y accionable. Todo esto se documentará en un archivo llamado UserStories-ggm.md

    Instrucciones para el backlog:

    1.- Crear épicas basadas en las secciones clave del PRD.

    2.- Dividir cada épica en user stories siguiendo el formato:
        * Como [tipo de usuario], quiero [objetivo], para [beneficio].

    3.- Para cada user story, incluir:

        * Descripción breve
        * Criterios de aceptación (formato Given / When / Then)
        * Dependencias (si aplica)
        * Prioridad sugerida (Alta / Media / Baja)
        * Estimación sugerida:
            Usar Planning Poker + Puntos de Historia

    4.- Para la PRIMERA User Story del backlog:
        * Antes de presentarla, incluye una breve introducción explicando:
        * Qué es Planning Poker
        * Qué son los Puntos de Historia
        * Aterrizalos técnicamente, tal y como se hace en las reuniones de planificación.
        * Luego presenta la primera User Story estimada con esta metodología.
        
    5.- Asegúrate de que el backlog esté bien estructurado, ordenado y sin duplicidades.

    6.- Si detectas lagunas, dudas o inconsistencias en el PRD, inclúyelas al final bajo el apartado "Riesgos y Suposiciones".

    Cualquier duda que tengas puedes preguntarmela antes de generar lo solicitado

    Conclusión: Este prompt no me funicono tan bien por que no fui muy especifico en los puntos y el desglose.

3.- PROMPT

    Eres un experto en metodologías ágiles y creación de Backlogs.

    Voy a darte un documento PRD.  
    Con base en él, genera:

    1. **Épicas** principales.
    2. **User Stories** (mínimo 2), usando el formato:
    - Como [usuario], quiero [objetivo], para [beneficio].

    Para cada User Story incluye:
    - Descripción breve  
    - Criterios de aceptación (Given / When / Then)  
    - Dependencias (si aplica)  
    - Prioridad sugerida (Alta / Media / Baja)  
    - Estimación usando **Planning Poker + Puntos de Historia**

    Para la PRIMERA User Story:
    - Explica brevemente qué es **Planning Poker** y qué son los **Puntos de Historia**  
    - Aterrízala técnicamente en tareas (tickets de trabajo)  

    Al final, agrega una sección llamada **Riesgos y Suposiciones** donde señales dudas o vacíos del PRD.

    Cuando estés listo, espera a que te entregue el PRD antes de generar el backlog.

    Conclusión: Con este prompt no obtuve los resultados requeridos ya que di por sentado muchas cosas, entre ellos el perfil que estaba buscando para generar el backlog