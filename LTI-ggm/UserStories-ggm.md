# Backlog de Producto - Sistema ATS LTI

## Índice
1. [Introducción](#introducción)
2. [Épicas](#épicas)
3. [User Stories](#user-stories)
4. [Tabla de Tickets de Trabajo](#tabla-de-tickets-de-trabajo)
5. [Riesgos y Suposiciones](#riesgos-y-suposiciones)

---

## Introducción

Este documento contiene el **Backlog de Producto** completo para el sistema ATS (Applicant Tracking System) LTI (Leading Talent Intelligence). El backlog está estructurado en épicas, user stories y tareas técnicas, siguiendo metodologías ágiles (Scrum) y técnicas de estimación con Planning Poker.

### Metodología de Estimación: Planning Poker y Puntos de Historia

#### ¿Qué es Planning Poker?

**Planning Poker** es una técnica de estimación ágil desarrollada por James Grenning y popularizada por Mike Cohn. Es un método de consenso para estimar el esfuerzo relativo de desarrollo de historias de usuario.

**Cómo funciona:**
1. Cada miembro del equipo recibe un mazo de cartas con números de la secuencia de Fibonacci modificada: 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, ∞ (infinito/desconocido)
2. El Product Owner presenta una user story
3. El equipo discute brevemente la historia
4. Cada miembro selecciona una carta que representa su estimación
5. Todos revelan sus cartas simultáneamente
6. Si hay consenso, se asigna esa estimación
7. Si hay discrepancias, los miembros con estimaciones extremas explican su razonamiento
8. Se repite hasta alcanzar consenso

**Ventajas:**
- Evita el "anchoring" (influencia de la primera estimación)
- Fomenta la discusión técnica
- Genera consenso en el equipo
- Es rápida y divertida

#### ¿Qué son los Puntos de Historia?

Los **Puntos de Historia** (Story Points) son una unidad de medida relativa que combina:
- **Complejidad**: ¿Qué tan difícil es técnicamente?
- **Esfuerzo**: ¿Cuánto trabajo requiere?
- **Incertidumbre**: ¿Qué tan claro está lo que hay que hacer?
- **Riesgo**: ¿Hay factores de riesgo que puedan complicar el trabajo?

**Escala de Fibonacci modificada:**
- **1 punto**: Tarea trivial, muy clara, menos de 1 día
- **2 puntos**: Tarea simple, bien entendida, 1-2 días
- **3 puntos**: Tarea estándar, 2-3 días
- **5 puntos**: Tarea moderada, alguna complejidad, 3-5 días
- **8 puntos**: Tarea compleja, requiere investigación, 1-2 semanas
- **13 puntos**: Tarea muy compleja, alta incertidumbre, 2-3 semanas
- **21 puntos**: Tarea extremadamente compleja, requiere descomposición
- **34+ puntos**: Demasiado grande, debe dividirse en historias más pequeñas

**Importante:** Los puntos NO representan horas directamente. Son relativos entre historias. Una historia de 8 puntos no es necesariamente el doble de una de 5 puntos, pero sí es más compleja.

---

## Épicas

### Épica 1: Autenticación y Gestión de Usuarios
**Descripción**: Sistema de autenticación seguro, gestión de usuarios, roles y permisos, y configuración multi-tenant.

**Objetivo**: Permitir que múltiples organizaciones gestionen sus usuarios de forma segura e independiente.

---

### Épica 2: Gestión de Vacantes
**Descripción**: Creación, edición, publicación y gestión de vacantes de trabajo en múltiples canales.

**Objetivo**: Facilitar a los reclutadores la creación y publicación eficiente de posiciones vacantes.

---

### Épica 3: Gestión de Candidatos
**Descripción**: Base de datos centralizada de candidatos, parsing de CVs, enriquecimiento de perfiles y búsqueda avanzada.

**Objetivo**: Mantener un repositorio completo y enriquecido de candidatos con capacidades de búsqueda potentes.

---

### Épica 4: Matching Inteligente con IA
**Descripción**: Sistema de matching semántico entre candidatos y vacantes usando inteligencia artificial.

**Objetivo**: Proporcionar recomendaciones inteligentes y explicables de candidatos para vacantes.

---

### Épica 5: Proceso de Selección y Pipeline
**Descripción**: Gestión de pipeline configurable, evaluaciones, entrevistas y seguimiento de candidatos.

**Objetivo**: Facilitar el proceso completo de selección desde la aplicación hasta la contratación.

---

### Épica 6: Colaboración y Comunicación
**Descripción**: Sistema de comentarios, notificaciones, chat y colaboración en tiempo real entre miembros del equipo.

**Objetivo**: Mejorar la colaboración entre reclutadores, managers y entrevistadores.

---

### Épica 7: Automatización
**Descripción**: Automatización de tareas repetitivas como envío de emails, programación de entrevistas y avance automático de candidatos.

**Objetivo**: Reducir la carga administrativa y acelerar el proceso de reclutamiento.

---

### Épica 8: Analytics y Reportes
**Descripción**: Dashboards, métricas, reportes personalizables y análisis predictivo del proceso de reclutamiento.

**Objetivo**: Proporcionar visibilidad y datos para la toma de decisiones estratégicas.

---

### Épica 9: Portal del Candidato
**Descripción**: Interfaz para candidatos donde pueden aplicar, seguir su estado y comunicarse con reclutadores.

**Objetivo**: Mejorar la experiencia del candidato y facilitar el proceso de aplicación.

---

### Épica 10: Infraestructura y DevOps
**Descripción**: Configuración de infraestructura, CI/CD, monitoreo, logging y despliegue.

**Objetivo**: Garantizar un sistema escalable, confiable y mantenible.

---

## User Stories

### US-001: Autenticación de Usuario con JWT

**User Story:**
*Como usuario del sistema, quiero autenticarme con email y contraseña, para acceder de forma segura a mi cuenta y proteger mis datos.*

**Descripción breve:**
Implementar un sistema de autenticación basado en JWT (JSON Web Tokens) que permita a los usuarios iniciar sesión con credenciales y obtener tokens de acceso y refresh para mantener sesiones seguras.

**Criterios de aceptación:**

**Given** que soy un usuario registrado en el sistema  
**When** ingreso mi email y contraseña correctos  
**Then** el sistema debe autenticarme y devolver un JWT token de acceso y un refresh token  
**And** el token de acceso debe tener una validez de 15 minutos  
**And** el refresh token debe tener una validez de 7 días  
**And** el sistema debe registrar mi último inicio de sesión  

**Given** que soy un usuario registrado  
**When** ingreso credenciales incorrectas  
**Then** el sistema debe devolver un error 401 (Unauthorized)  
**And** el sistema NO debe registrar el intento de inicio de sesión como exitoso  

**Given** que tengo un refresh token válido  
**When** solicito un nuevo token de acceso  
**Then** el sistema debe validar el refresh token  
**And** debe emitir un nuevo token de acceso  
**And** debe invalidar el refresh token anterior (rotación de tokens)  

**Given** que mi token de acceso ha expirado  
**When** intento acceder a un endpoint protegido  
**Then** el sistema debe devolver un error 401  
**And** debo poder usar mi refresh token para obtener un nuevo token de acceso  

**Dependencias:**
- Configuración inicial de base de datos (PostgreSQL)
- Entidad User creada en el modelo de datos
- Configuración de secrets/keys para JWT

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad (MoSCoW):**
- **Must Have**: Sin autenticación, ningún otro módulo puede funcionar. Es un requisito fundamental de seguridad y acceso al sistema.

**Estimación:** **8 puntos** (Planning Poker)

**Desglose técnico detallado:**

Esta user story requiere un análisis técnico profundo. En una reunión de planificación real, el equipo discutiría:

**Análisis técnico:**
1. **Arquitectura de autenticación:**
   - Implementar servicio de autenticación en ASP.NET Core
   - Usar Identity Framework o implementación custom
   - Configurar JWT en `appsettings.json` con secret keys

2. **Seguridad:**
   - Hash de contraseñas con BCrypt o Argon2
   - Validación de fortaleza de contraseñas
   - Rate limiting en endpoint de login (prevenir brute force)
   - HTTPS obligatorio

3. **Gestión de tokens:**
   - Generación de JWT con claims (userId, organizationId, role)
   - Almacenamiento de refresh tokens en BD o Redis
   - Middleware de autenticación JWT
   - Endpoint de refresh token

4. **Base de datos:**
   - Migración para tabla User con campos de autenticación
   - Índice en campo email para búsqueda rápida
   - Campo `last_login` para tracking

5. **Testing:**
   - Unit tests para servicio de autenticación
   - Integration tests para endpoints
   - Tests de seguridad (SQL injection, XSS)

**Tickets de trabajo desglosados:**

| ID | Ticket | Descripción | Estimación (Puntos) | Tipo |
|---|---|---|---|---|
| T-001-01 | Configurar proyecto ASP.NET Core | Crear estructura base del proyecto con dependencias (JWT, Entity Framework, etc.) | 2 | Setup |
| T-001-02 | Crear entidad User y migración | Definir modelo User con campos de autenticación y crear migración EF Core | 3 | Backend |
| T-001-03 | Implementar servicio de hash de contraseñas | Servicio para hashear y verificar contraseñas usando BCrypt | 2 | Backend |
| T-001-04 | Implementar servicio de generación de JWT | Servicio para generar tokens JWT con claims y configuración | 3 | Backend |
| T-001-05 | Crear endpoint POST /api/auth/login | Endpoint para autenticación que valida credenciales y devuelve tokens | 5 | Backend |
| T-001-06 | Crear endpoint POST /api/auth/refresh | Endpoint para renovar token de acceso usando refresh token | 3 | Backend |
| T-001-07 | Implementar middleware de autenticación JWT | Middleware para validar tokens en requests a endpoints protegidos | 5 | Backend |
| T-001-08 | Implementar rate limiting en login | Protección contra brute force attacks | 3 | Backend |
| T-001-09 | Crear DTOs de request/response | DTOs para LoginRequest, LoginResponse, RefreshTokenRequest | 2 | Backend |
| T-001-10 | Implementar validación con FluentValidation | Validar formato de email y fortaleza de contraseña | 2 | Backend |
| T-001-11 | Configurar CORS para frontend | Permitir requests desde origen del frontend | 1 | Backend |
| T-001-12 | Unit tests - Servicio de autenticación | Tests para lógica de autenticación y generación de tokens | 5 | Testing |
| T-001-13 | Integration tests - Endpoints de auth | Tests end-to-end de endpoints de autenticación | 5 | Testing |
| T-001-14 | Documentación Swagger/OpenAPI | Documentar endpoints de autenticación en Swagger | 2 | Documentación |
| **TOTAL** | | | **43 puntos** | |

**Nota:** La estimación de 8 puntos para la user story completa es una estimación de alto nivel. El desglose técnico muestra que el trabajo real suma 43 puntos, lo cual es normal ya que incluye tareas de infraestructura, testing y documentación que se realizan en paralelo.

---

### US-002: Crear Vacante de Trabajo

**User Story:**
*Como reclutador, quiero crear una nueva vacante de trabajo con todos sus detalles, para publicarla y atraer candidatos calificados.*

**Descripción breve:**
Permitir a los reclutadores crear vacantes completando un formulario con información del puesto, requisitos, competencias, ubicación, tipo de contrato y rango salarial.

**Criterios de aceptación:**

**Given** que soy un reclutador autenticado  
**When** accedo a "Crear Nueva Vacante"  
**Then** el sistema debe mostrarme un formulario con los campos: título, descripción, requisitos, competencias, ubicación, tipo de contrato, rango salarial, moneda  
**And** todos los campos marcados como requeridos deben tener validación  

**Given** que estoy creando una vacante  
**When** completo todos los campos requeridos y envío el formulario  
**Then** el sistema debe crear la vacante con estado "Draft"  
**And** debo ser redirigido a la página de detalle de la vacante creada  
**And** la vacante debe estar asociada a mi organización  

**Given** que estoy creando una vacante  
**When** dejo campos requeridos vacíos  
**Then** el sistema debe mostrar mensajes de error específicos para cada campo  
**And** NO debe crear la vacante  

**Given** que estoy creando una vacante  
**When** ingreso un rango salarial donde el mínimo es mayor que el máximo  
**Then** el sistema debe mostrar un error de validación  
**And** NO debe crear la vacante  

**Dependencias:**
- US-001 (Autenticación)
- Modelo de datos Job creado
- Permisos y roles implementados

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: Es la funcionalidad core del sistema. Sin la capacidad de crear vacantes, el sistema no tiene propósito.

**Estimación:** **5 puntos** (Planning Poker)

---

### US-003: Publicar Vacante en Múltiples Canales

**User Story:**
*Como reclutador, quiero publicar una vacante en múltiples canales (job boards, redes sociales, página web), para maximizar la visibilidad y atraer más candidatos.*

**Descripción breve:**
Permitir a los reclutadores seleccionar canales de publicación y publicar automáticamente la vacante en los canales seleccionados.

**Criterios de aceptación:**

**Given** que tengo una vacante en estado "Draft"  
**When** accedo a la opción "Publicar"  
**Then** el sistema debe mostrarme una lista de canales disponibles (LinkedIn Jobs, Indeed, página web corporativa, etc.)  
**And** debo poder seleccionar múltiples canales  

**Given** que he seleccionado canales de publicación  
**When** confirmo la publicación  
**Then** el sistema debe cambiar el estado de la vacante a "Published"  
**And** debe registrar los canales seleccionados en el campo `published_channels`  
**And** debe intentar publicar en cada canal seleccionado  
**And** debe mostrar el estado de publicación de cada canal (éxito/error)  

**Given** que estoy publicando una vacante  
**When** la publicación falla en uno o más canales  
**Then** el sistema debe registrar el error  
**And** debe mostrar qué canales se publicaron exitosamente y cuáles fallaron  
**And** la vacante debe quedar en estado "Published" si al menos un canal fue exitoso  

**Dependencias:**
- US-002 (Crear Vacante)
- Integraciones con APIs de job boards (LinkedIn, Indeed, etc.)
- Servicio de publicación asíncrono

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Importante para el valor del producto, pero el sistema puede funcionar inicialmente publicando solo en la página web propia.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-004: Parsear CV Automáticamente

**User Story:**
*Como sistema, quiero parsear automáticamente los CVs subidos en múltiples formatos (PDF, Word, texto), para extraer información estructurada y enriquecer el perfil del candidato sin intervención manual.*

**Descripción breve:**
Implementar un servicio que procese CVs en diferentes formatos, extraiga información como nombre, email, teléfono, experiencia laboral, educación y competencias, y almacene esta información en formato estructurado.

**Criterios de aceptación:**

**Given** que un candidato ha subido un CV en formato PDF  
**When** el sistema procesa el archivo  
**Then** debe extraer: nombre completo, email, teléfono, experiencia laboral (empresa, puesto, fechas, responsabilidades), educación (institución, título, año), competencias técnicas  
**And** debe almacenar los datos parseados en el campo `cv_parsed_data` (JSON)  
**And** debe extraer el texto plano para búsqueda full-text  

**Given** que un candidato ha subido un CV en formato Word (.docx)  
**When** el sistema procesa el archivo  
**Then** debe extraer la misma información que para PDF  
**And** debe manejar diferentes estructuras de documentos Word  

**Given** que un candidato ha subido un CV en formato texto plano  
**When** el sistema procesa el archivo  
**Then** debe extraer información usando análisis de texto y expresiones regulares  

**Given** que el sistema no puede parsear un CV  
**When** ocurre un error en el parsing  
**Then** debe marcar el CV para revisión manual  
**And** debe notificar al reclutador  
**And** debe almacenar el archivo original para revisión posterior  

**Given** que un CV ha sido parseado  
**When** el reclutador revisa el perfil del candidato  
**Then** debe poder ver los datos extraídos en formato estructurado  
**And** debe poder editar o corregir información incorrecta  

**Dependencias:**
- US-005 (Subir CV - Portal del Candidato) o funcionalidad de carga de documentos
- Servicio de procesamiento de documentos
- Integración con APIs de OCR/parsing (opcional: OpenAI, Azure Form Recognizer)

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: El parsing automático es una funcionalidad diferenciadora clave. Sin esto, los reclutadores tendrían que ingresar manualmente toda la información de cada CV.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-005: Enriquecer Perfil de Candidato con LinkedIn

**User Story:**
*Como sistema, quiero enriquecer automáticamente el perfil de un candidato con datos de LinkedIn cuando el candidato proporciona su URL de LinkedIn, para tener información más completa y actualizada.*

**Descripción breve:**
Cuando un candidato proporciona su URL de LinkedIn, el sistema debe consultar la API de LinkedIn (o usar web scraping con permisos) para obtener información adicional como foto de perfil, resumen profesional, recomendaciones y competencias validadas.

**Criterios de aceptación:**

**Given** que un candidato ha proporcionado su URL de LinkedIn  
**When** el sistema procesa el perfil  
**Then** debe intentar obtener información de LinkedIn  
**And** debe almacenar los datos enriquecidos en el campo `enrichment_data` (JSON)  
**And** debe actualizar campos del candidato si la información de LinkedIn es más reciente  

**Given** que el sistema está enriqueciendo un perfil  
**When** encuentra información adicional en LinkedIn  
**Then** debe priorizar información del CV sobre LinkedIn si hay conflictos  
**And** debe marcar qué información proviene de qué fuente  

**Given** que la URL de LinkedIn es inválida o el perfil es privado  
**When** el sistema intenta enriquecer  
**Then** debe registrar el error  
**And** NO debe fallar el proceso de creación del candidato  
**And** debe continuar solo con la información del CV  

**Given** que un perfil ha sido enriquecido  
**When** el reclutador revisa el perfil  
**Then** debe poder ver qué información proviene de LinkedIn  
**And** debe poder actualizar manualmente la información  

**Dependencias:**
- US-004 (Parsear CV)
- Integración con LinkedIn API
- Configuración de credenciales de LinkedIn API

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Mejora la calidad de los datos, pero no es crítico para el funcionamiento básico del sistema. Puede implementarse en una segunda iteración.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-006: Calcular Score de Matching con IA

**User Story:**
*Como reclutador, quiero que el sistema calcule automáticamente un score de matching (0-100) entre un candidato y una vacante usando IA, para identificar rápidamente los candidatos más adecuados.*

**Descripción breve:**
Implementar el servicio de matching con IA que analice semánticamente el CV del candidato vs. la descripción de la vacante, compare competencias, evalúe nivel de experiencia y calcule un score de compatibilidad.

**Criterios de aceptación:**

**Given** que existe una vacante publicada con descripción y requisitos  
**When** un candidato aplica a esa vacante  
**Then** el sistema debe calcular automáticamente un score de matching (0-100)  
**And** debe almacenar el score en el campo `matching_score` de la Application  
**And** el cálculo debe considerar: competencias técnicas (40%), nivel de experiencia (25%), similitud semántica (20%), fit cultural (10%), educación (5%)  

**Given** que el sistema está calculando un score  
**When** el candidato no tiene todas las competencias requeridas  
**Then** el score debe reflejar la falta de competencias  
**And** debe ser menor que si tuviera todas las competencias  

**Given** que el sistema ha calculado un score  
**When** el reclutador revisa la aplicación  
**Then** debe ver el score de matching destacado  
**And** debe poder ver un desglose de los componentes del score  

**Given** que hay múltiples candidatos para una vacante  
**When** el reclutador visualiza la lista de candidatos  
**Then** los candidatos deben estar ordenados por score de matching (mayor a menor) por defecto  
**And** el reclutador debe poder cambiar el criterio de ordenamiento  

**Dependencias:**
- US-004 (Parsear CV)
- US-002 (Crear Vacante)
- Servicio de Matching con IA (NLP, Embeddings)
- Integración con APIs de IA (OpenAI, Anthropic)

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: El matching con IA es una de las funcionalidades diferenciadoras principales del producto según el PRD. Es esencial para el valor del producto.

**Estimación:** **21 puntos** (Planning Poker)

**Nota:** Esta es una historia compleja que probablemente se dividirá en múltiples sprints. Incluye: extracción de features, generación de embeddings, cálculo de scores, integración con APIs de IA.

---

### US-007: Generar Explicación del Score de Matching

**User Story:**
*Como reclutador, quiero ver una explicación legible de por qué un candidato tiene un determinado score de matching, para entender las fortalezas y áreas de mejora del candidato.*

**Descripción breve:**
Usar IA para generar una explicación en lenguaje natural que explique las fortalezas del candidato, competencias que coinciden perfectamente y gaps menores.

**Criterios de aceptación:**

**Given** que un candidato tiene un score de matching calculado  
**When** el reclutador visualiza el perfil del candidato  
**Then** debe ver una sección "¿Por qué este candidato es adecuado?"  
**And** la explicación debe ser en lenguaje natural y fácil de entender  
**And** debe destacar las 3-5 fortalezas principales  

**Given** que el sistema genera una explicación  
**When** analiza el match  
**Then** debe identificar competencias que coinciden perfectamente  
**And** debe mencionar nivel de experiencia adecuado  
**And** debe señalar gaps menores (oportunidades de crecimiento)  

**Given** que un candidato tiene un score bajo (< 50)  
**When** el sistema genera la explicación  
**Then** debe explicar las razones principales del bajo score  
**And** debe ser constructiva y no desalentadora  

**Dependencias:**
- US-006 (Calcular Score de Matching)
- Integración con GPT-4 o similar para generación de texto

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Mejora significativamente la experiencia del usuario y la confianza en el sistema, pero el sistema puede funcionar sin explicaciones detalladas inicialmente.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-008: Configurar Pipeline de Selección

**User Story:**
*Como reclutador, quiero configurar las etapas del pipeline de selección para una vacante, para adaptar el proceso a las necesidades específicas de cada posición.*

**Descripción breve:**
Permitir a los reclutadores crear y personalizar las etapas del proceso de selección (ej: Screening, Entrevista Telefónica, Entrevista Técnica, Oferta, Rechazado).

**Criterios de aceptación:**

**Given** que estoy creando o editando una vacante  
**When** accedo a la sección "Pipeline de Selección"  
**Then** el sistema debe mostrarme un editor de etapas  
**And** debe tener etapas por defecto (Screening, Entrevista, Oferta, Rechazado)  
**And** debo poder agregar, eliminar y reordenar etapas  

**Given** que estoy configurando el pipeline  
**When** agrego una nueva etapa  
**Then** debo poder especificar: nombre de la etapa, orden en el pipeline, si es etapa final  
**And** debo poder configurar reglas de avance automático (opcional)  

**Given** que tengo un pipeline configurado  
**When** un candidato aplica a la vacante  
**Then** el candidato debe iniciar en la primera etapa del pipeline  
**And** el sistema debe permitir avanzar al candidato entre etapas  

**Given** que estoy reordenando etapas  
**When** cambio el orden de una etapa  
**Then** el sistema debe validar que no haya candidatos en etapas intermedias que se verían afectados  
**And** debe actualizar el orden de todas las etapas  

**Dependencias:**
- US-002 (Crear Vacante)
- Modelo de datos JobStage

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: El pipeline es fundamental para el proceso de selección. Sin esto, no se puede gestionar el flujo de candidatos.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-009: Avanzar Candidato en el Pipeline

**User Story:**
*Como reclutador, quiero poder avanzar un candidato de una etapa a la siguiente en el pipeline, para reflejar el progreso en el proceso de selección.*

**Descripción breve:**
Implementar la funcionalidad de drag-and-drop o botones para mover candidatos entre etapas del pipeline, actualizando su estado y disparando notificaciones automáticas.

**Criterios de aceptación:**

**Given** que tengo un candidato en la etapa "Screening"  
**When** arrastro el candidato a la etapa "Entrevista Telefónica"  
**Then** el sistema debe actualizar el `current_stage_id` de la Application  
**And** debe actualizar el `status` de la Application  
**And** debe registrar la acción en el ActivityLog  
**And** debe notificar al candidato del cambio de estado (si está configurado)  

**Given** que estoy avanzando un candidato  
**When** el candidato llega a una etapa final (Oferta o Rechazado)  
**Then** el sistema debe marcar la Application con el estado final correspondiente  
**And** debe registrar la fecha de contratación o rechazo  

**Given** que un candidato está en una etapa  
**When** intento moverlo a una etapa anterior  
**Then** el sistema debe permitir el movimiento (para casos de corrección)  
**And** debe registrar el cambio como una acción especial  

**Given** que hay reglas de avance automático configuradas  
**When** un candidato cumple las condiciones de una regla  
**Then** el sistema debe avanzar automáticamente al candidato  
**And** debe notificar al reclutador del avance automático  

**Dependencias:**
- US-008 (Configurar Pipeline)
- US-010 (Sistema de Notificaciones) - opcional para primera versión

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: Es la funcionalidad core del proceso de selección. Sin poder avanzar candidatos, el pipeline no tiene utilidad.

**Estimación:** **5 puntos** (Planning Poker)

---

### US-010: Programar Entrevista

**User Story:**
*Como reclutador, quiero programar entrevistas con candidatos y sincronizarlas con calendarios (Google Calendar, Outlook), para facilitar la coordinación y evitar conflictos de horarios.*

**Descripción breve:**
Permitir a los reclutadores crear entrevistas, seleccionar entrevistadores, elegir fecha/hora, y sincronizar automáticamente con calendarios externos.

**Criterios de aceptación:**

**Given** que tengo un candidato en etapa de entrevista  
**When** accedo a "Programar Entrevista"  
**Then** el sistema debe mostrarme un formulario con: tipo de entrevista (Phone, Video, On-site, Technical), entrevistador(es), fecha y hora, duración, ubicación o link de video  
**And** debo poder ver la disponibilidad del entrevistador si tiene calendario conectado  

**Given** que estoy programando una entrevista  
**When** selecciono un entrevistador con Google Calendar conectado  
**Then** el sistema debe verificar conflictos de horario  
**And** debe sugerir horarios disponibles  
**And** debe crear el evento en el calendario del entrevistador  

**Given** que he programado una entrevista  
**When** confirmo la creación  
**Then** el sistema debe crear el registro de Interview  
**And** debe enviar invitaciones de calendario al entrevistador y candidato  
**And** debe enviar un email de confirmación al candidato con detalles  

**Given** que una entrevista está programada  
**When** el entrevistador o candidato cancela desde su calendario  
**Then** el sistema debe actualizar el estado de la entrevista a "Cancelled"  
**And** debe notificar a la otra parte  

**Dependencias:**
- US-009 (Avanzar Candidato)
- Integración con Google Calendar API
- Integración con Microsoft Graph API (Outlook)
- US-011 (Sistema de Comunicaciones)

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: La programación de entrevistas es esencial para el proceso de selección. La sincronización con calendarios es un diferenciador importante.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-011: Completar Evaluación de Entrevista

**User Story:**
*Como entrevistador, quiero completar un formulario de evaluación estructurado después de una entrevista, para registrar feedback detallado y ayudar en la decisión de contratación.*

**Descripción breve:**
Proporcionar un formulario de evaluación con calificaciones numéricas (1-5) para diferentes aspectos y campos de texto para notas y recomendaciones.

**Criterios de aceptación:**

**Given** que he realizado una entrevista  
**When** accedo a completar la evaluación  
**Then** el sistema debe mostrarme un formulario con: calificación general (1-5), calificación habilidades técnicas (1-5), calificación habilidades blandas (1-5), calificación fit cultural (1-5), notas y comentarios, recomendación (Strong Yes, Yes, Maybe, No, Strong No)  

**Given** que estoy completando una evaluación  
**When** envío el formulario  
**Then** el sistema debe guardar la evaluación asociada a la Application y Stage  
**And** debe registrar quién realizó la evaluación y cuándo  
**And** debe actualizar el perfil del candidato con la evaluación  

**Given** que hay múltiples entrevistadores para un candidato  
**When** todos completan sus evaluaciones  
**Then** el sistema debe consolidar las evaluaciones  
**And** debe calcular un score promedio  
**And** debe mostrar todas las evaluaciones al manager para revisión  

**Given** que un manager revisa evaluaciones  
**When** hay desacuerdo significativo entre entrevistadores  
**Then** el sistema debe destacar las discrepancias  
**And** debe sugerir una entrevista adicional o escalar la decisión  

**Dependencias:**
- US-010 (Programar Entrevista)
- Modelo de datos Evaluation

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: Las evaluaciones son fundamentales para tomar decisiones informadas sobre candidatos.

**Estimación:** **5 puntos** (Planning Poker)

---

### US-012: Sistema de Comentarios y @Menciones

**User Story:**
*Como reclutador, quiero agregar comentarios y mencionar a otros miembros del equipo usando @menciones, para colaborar y compartir información sobre candidatos en tiempo real.*

**Descripción breve:**
Implementar un sistema de comentarios en aplicaciones y perfiles de candidatos, con soporte para @menciones que notifiquen a usuarios mencionados.

**Criterios de aceptación:**

**Given** que estoy viendo el perfil de un candidato o una aplicación  
**When** escribo un comentario en el campo de comentarios  
**Then** el sistema debe guardar el comentario asociado al candidato/aplicación  
**And** debe registrar el autor y la fecha  
**And** debo poder marcar el comentario como interno (no visible para el candidato)  

**Given** que estoy escribiendo un comentario  
**When** escribo "@" seguido del nombre de un usuario  
**Then** el sistema debe mostrar una lista de usuarios sugeridos para mencionar  
**And** cuando selecciono un usuario, debe agregarlo a la lista de menciones del comentario  

**Given** que he sido mencionado en un comentario  
**When** se publica el comentario  
**Then** debo recibir una notificación (push, email o in-app)  
**And** la notificación debe incluir un link al comentario  

**Given** que hay comentarios en un candidato  
**When** otro reclutador accede al perfil  
**Then** debe ver todos los comentarios en orden cronológico  
**And** debe poder responder a comentarios existentes  

**Dependencias:**
- US-001 (Autenticación)
- Sistema de notificaciones en tiempo real (WebSockets o SignalR)
- Modelo de datos Comment

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Mejora significativamente la colaboración, pero el sistema puede funcionar inicialmente con notas simples sin menciones.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-013: Envío Automático de Emails

**User Story:**
*Como sistema, quiero enviar automáticamente emails a candidatos cuando cambian de etapa en el pipeline, para mantenerlos informados del estado de su aplicación sin intervención manual.*

**Descripción breve:**
Implementar un sistema de templates de email y envío automático que se active cuando un candidato avanza en el pipeline o cuando ocurren eventos específicos.

**Criterios de aceptación:**

**Given** que un candidato avanza a una nueva etapa  
**When** el sistema detecta el cambio  
**Then** debe buscar el template de email correspondiente a esa etapa  
**And** debe personalizar el template con datos del candidato y vacante  
**And** debe enviar el email automáticamente  
**And** debe registrar la comunicación en el historial  

**Given** que estoy configurando templates de email  
**When** creo o edito un template  
**Then** debo poder usar variables como {{candidate_name}}, {{job_title}}, {{stage_name}}  
**And** debo poder previsualizar el email con datos de ejemplo  

**Given** que un email automático falla al enviarse  
**When** ocurre un error  
**Then** el sistema debe registrar el error  
**And** debe notificar al reclutador  
**And** debe permitir reenvío manual  

**Given** que un candidato recibe un email  
**When** abre el email  
**Then** el sistema debe registrar la apertura en el campo `opened_at`  
**And** debe actualizar el estado de la comunicación a "Opened"  

**Dependencias:**
- US-009 (Avanzar Candidato)
- Integración con servicio de email (SendGrid, AWS SES)
- Modelo de datos Template y Communication

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: La comunicación automática con candidatos es esencial para una buena experiencia y reduce significativamente la carga de trabajo manual.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-014: Dashboard Ejecutivo con KPIs

**User Story:**
*Como manager o ejecutivo, quiero ver un dashboard con KPIs principales del proceso de reclutamiento, para tener visibilidad del rendimiento y tomar decisiones informadas.*

**Descripción breve:**
Crear un dashboard que muestre métricas clave como tiempo promedio de contratación, tasa de conversión por etapa, número de vacantes abiertas, candidatos activos, y gráficos de tendencias.

**Criterios de aceptación:**

**Given** que soy un manager o ejecutivo  
**When** accedo al dashboard ejecutivo  
**Then** debo ver KPIs principales: tiempo promedio de contratación, número de vacantes abiertas, número de candidatos activos, tasa de conversión por etapa, costo por contratación  
**And** los datos deben actualizarse en tiempo real o con refresco automático  

**Given** que estoy viendo el dashboard  
**When** visualizo los KPIs  
**Then** debo poder filtrar por: rango de fechas, departamento, reclutador, tipo de vacante  
**And** debo poder exportar los datos a Excel o PDF  

**Given** que estoy viendo gráficos de tendencias  
**When** visualizo el tiempo de contratación  
**Then** debo ver un gráfico de línea que muestre la evolución en el tiempo  
**And** debo poder comparar con períodos anteriores  

**Given** que hay múltiples organizaciones en el sistema  
**When** accedo al dashboard  
**Then** solo debo ver datos de mi organización  
**And** los datos deben estar aislados por organización (multi-tenant)  

**Dependencias:**
- US-009 (Avanzar Candidato) - para calcular métricas
- US-002 (Crear Vacante)
- Sistema de analytics y agregación de datos

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Importante para la toma de decisiones, pero el sistema puede funcionar sin dashboards avanzados inicialmente. Se puede empezar con reportes básicos.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-015: Portal del Candidato - Aplicar a Vacante

**User Story:**
*Como candidato, quiero poder aplicar a una vacante a través de un portal online intuitivo, para postularme a posiciones de manera fácil y rápida.*

**Descripción breve:**
Crear una interfaz pública para candidatos donde puedan buscar vacantes, ver detalles y aplicar subiendo su CV y completando información básica.

**Criterios de aceptación:**

**Given** que soy un candidato visitando el portal  
**When** accedo a la página de vacantes  
**Then** debo ver una lista de vacantes publicadas  
**And** debo poder filtrar por: ubicación, tipo de contrato, departamento, palabras clave  
**And** debo poder ver detalles de cada vacante (descripción, requisitos, beneficios)  

**Given** que estoy viendo una vacante  
**When** hago clic en "Aplicar"  
**Then** el sistema debe mostrarme un formulario de aplicación  
**And** el formulario debe incluir: nombre, email, teléfono, CV (subida de archivo), carta de presentación (opcional)  
**And** todos los campos requeridos deben estar marcados  

**Given** que he completado el formulario de aplicación  
**When** envío la aplicación  
**Then** el sistema debe crear un registro de Candidate (si no existe)  
**And** debe crear un registro de Application asociado a la vacante  
**And** debe parsear automáticamente el CV  
**And** debe calcular el score de matching inicial  
**And** debe mostrar una confirmación al candidato  

**Given** que he aplicado a una vacante  
**When** accedo al portal con mi email  
**Then** debo poder ver el estado de mi aplicación  
**And** debo poder ver en qué etapa del proceso estoy  

**Dependencias:**
- US-002 (Crear Vacante)
- US-004 (Parsear CV)
- US-006 (Calcular Score de Matching)
- Frontend público separado del panel de administración

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: Sin un portal para candidatos, no hay forma de que los candidatos apliquen. Es fundamental para el funcionamiento del sistema.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-016: Búsqueda Avanzada de Candidatos

**User Story:**
*Como reclutador, quiero buscar candidatos usando criterios avanzados (competencias, experiencia, ubicación, etc.), para encontrar rápidamente candidatos que cumplan requisitos específicos.*

**Descripción breve:**
Implementar un motor de búsqueda que permita buscar candidatos por múltiples criterios, incluyendo búsqueda full-text en CVs, filtros por competencias, experiencia, ubicación, y búsqueda semántica.

**Criterios de aceptación:**

**Given** que soy un reclutador  
**When** accedo a la búsqueda de candidatos  
**Then** debo ver un campo de búsqueda de texto libre  
**And** debo ver filtros avanzados: competencias, años de experiencia, ubicación, nivel de educación, estado (activo, pasivo, rechazado)  

**Given** que estoy buscando candidatos  
**When** ingreso términos de búsqueda  
**Then** el sistema debe buscar en: nombre, email, contenido de CV, competencias, experiencia laboral  
**And** debe usar Elasticsearch para búsqueda full-text  
**And** debe mostrar resultados ordenados por relevancia  

**Given** que aplico múltiples filtros  
**When** combino búsqueda de texto con filtros  
**Then** el sistema debe aplicar todos los filtros simultáneamente  
**And** debe mostrar el número de resultados encontrados  
**And** debo poder guardar búsquedas frecuentes  

**Given** que estoy viendo resultados de búsqueda  
**When** visualizo un candidato  
**Then** debo ver un resumen con: nombre, foto, competencias principales, años de experiencia, score de matching si aplica a una vacante específica  
**And** debo poder hacer clic para ver el perfil completo  

**Dependencias:**
- US-004 (Parsear CV) - para indexar contenido
- Elasticsearch configurado e indexado
- Modelo de datos Candidate

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: La búsqueda de candidatos es una funcionalidad core. Sin esto, los reclutadores no pueden encontrar candidatos en una base de datos grande.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-017: Recomendaciones de Candidatos para Vacante

**User Story:**
*Como reclutador, quiero que el sistema me recomiende automáticamente candidatos de la base de datos que sean adecuados para una vacante nueva, para descubrir talento pasivo y acelerar el proceso de reclutamiento.*

**Descripción breve:**
Cuando se crea una nueva vacante, el sistema debe analizar automáticamente la base de datos de candidatos y recomendar los mejores matches, incluyendo candidatos pasivos que no han aplicado.

**Criterios de aceptación:**

**Given** que he creado una nueva vacante con descripción y requisitos  
**When** el sistema procesa la vacante  
**Then** debe ejecutar automáticamente el motor de matching  
**And** debe analizar todos los candidatos activos y pasivos en la base de datos  
**And** debe calcular scores de matching para cada candidato  
**And** debe generar una lista de recomendaciones ordenada por score  

**Given** que el sistema ha generado recomendaciones  
**When** accedo a la sección "Candidatos Recomendados" de la vacante  
**Then** debo ver una lista de candidatos con: score de matching, explicación del match, estado (activo/pasivo), última interacción  
**And** solo debo ver candidatos con score > 70 (o threshold configurable)  

**Given** que estoy viendo recomendaciones  
**When** un candidato es pasivo (no ha aplicado)  
**Then** debo poder invitar al candidato a aplicar  
**And** el sistema debe generar un mensaje personalizado usando IA  
**And** debo poder editar el mensaje antes de enviarlo  

**Given** que invito a un candidato pasivo  
**When** el candidato acepta la invitación  
**Then** el sistema debe agregar automáticamente al candidato al pipeline de la vacante  
**And** debe notificar al reclutador  

**Dependencias:**
- US-006 (Calcular Score de Matching)
- US-007 (Generar Explicación)
- US-011 (Sistema de Comunicaciones)
- US-016 (Búsqueda de Candidatos)

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: Las recomendaciones con IA son una funcionalidad diferenciadora clave según el PRD. Es esencial para el valor del producto.

**Estimación:** **8 puntos** (Planning Poker)

**Nota:** Esta historia depende de US-006 y US-007, por lo que se implementará después de esas.

---

### US-018: Auto-rechazo Basado en Criterios

**User Story:**
*Como reclutador, quiero configurar reglas automáticas de rechazo basadas en criterios (ej: falta de competencias requeridas, ubicación incompatible), para filtrar automáticamente candidatos que no cumplen requisitos mínimos.*

**Descripción breve:**
Permitir a los reclutadores definir reglas de auto-rechazo que se ejecuten automáticamente cuando un candidato aplica, rechazando candidatos que no cumplan criterios esenciales.

**Criterios de aceptación:**

**Given** que estoy configurando una vacante  
**When** accedo a "Reglas de Auto-rechazo"  
**Then** debo poder crear reglas como: "Rechazar si no tiene competencia X", "Rechazar si ubicación no es Y", "Rechazar si años de experiencia < Z"  
**And** debo poder activar/desactivar cada regla  

**Given** que he configurado reglas de auto-rechazo  
**When** un candidato aplica a la vacante  
**Then** el sistema debe evaluar todas las reglas activas  
**And** si el candidato no cumple una regla crítica, debe rechazarlo automáticamente  
**And** debe mover el candidato a la etapa "Rechazado"  
**And** debe enviar un email automático de rechazo (si está configurado)  

**Given** que un candidato ha sido auto-rechazado  
**When** el reclutador revisa el candidato  
**Then** debe ver la razón del rechazo automático  
**And** debe poder revertir el rechazo si considera que fue un error  

**Given** que estoy viendo estadísticas de una vacante  
**When** visualizo métricas de rechazo  
**Then** debo poder ver cuántos candidatos fueron rechazados automáticamente vs. manualmente  
**And** debo poder ver qué reglas se activaron más frecuentemente  

**Dependencias:**
- US-008 (Configurar Pipeline)
- US-015 (Portal del Candidato)
- US-013 (Envío Automático de Emails)

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Mejora la eficiencia, pero no es crítico. Los reclutadores pueden rechazar manualmente inicialmente.

**Estimación:** **8 puntos** (Planning Poker)

---

### US-019: Reportes Personalizables y Exportables

**User Story:**
*Como manager, quiero crear reportes personalizados con métricas específicas y exportarlos a Excel o PDF, para compartir información con stakeholders y realizar análisis detallados.*

**Descripción breve:**
Proporcionar un constructor de reportes donde los usuarios puedan seleccionar métricas, aplicar filtros, configurar visualizaciones y exportar los resultados.

**Criterios de aceptación:**

**Given** que soy un manager  
**When** accedo a "Crear Reporte"  
**Then** debo ver un constructor de reportes con: selección de métricas, filtros (fecha, departamento, vacante, etc.), tipo de visualización (tabla, gráfico, etc.)  
**And** debo poder previsualizar el reporte antes de guardarlo  

**Given** que he creado un reporte  
**When** lo guardo  
**Then** el sistema debe guardar la configuración del reporte  
**And** debo poder ejecutarlo en el futuro con un clic  
**And** debo poder compartirlo con otros usuarios de mi organización  

**Given** que estoy viendo un reporte  
**When** hago clic en "Exportar"  
**Then** debo poder elegir formato: Excel (.xlsx), PDF, CSV  
**And** el archivo exportado debe incluir todos los datos y visualizaciones configuradas  

**Given** que estoy creando un reporte  
**When** selecciono métricas  
**Then** debo poder elegir entre: tiempo de contratación, tasa de conversión, número de aplicaciones, costo por contratación, fuente de candidatos, etc.  
**And** debo poder agregar múltiples métricas en un solo reporte  

**Dependencias:**
- US-014 (Dashboard Ejecutivo)
- Sistema de generación de PDFs (iTextSharp, QuestPDF)
- Sistema de generación de Excel (EPPlus, ClosedXML)

**Prioridad sugerida:** **MEDIA** (MoSCoW: Should Have)

**Justificación de prioridad:**
- **Should Have**: Útil para análisis avanzados, pero no crítico para el funcionamiento básico. Se puede empezar con reportes predefinidos.

**Estimación:** **13 puntos** (Planning Poker)

---

### US-020: Configuración Multi-tenant

**User Story:**
*Como administrador del sistema, quiero que cada organización tenga sus datos completamente aislados, para garantizar privacidad y seguridad en un entorno multi-tenant.*

**Descripción breve:**
Implementar aislamiento de datos a nivel de organización, asegurando que cada organización solo pueda acceder a sus propios datos (usuarios, vacantes, candidatos, etc.).

**Criterios de aceptación:**

**Given** que soy un usuario de la Organización A  
**When** accedo a cualquier funcionalidad del sistema  
**Then** solo debo ver datos de la Organización A  
**And** NO debo poder acceder a datos de otras organizaciones  

**Given** que estoy creando una vacante  
**When** guardo la vacante  
**Then** el sistema debe asociar automáticamente la vacante a mi organización  
**And** la vacante debe tener el `organization_id` correcto  

**Given** que estoy buscando candidatos  
**When** ejecuto una búsqueda  
**Then** el sistema debe filtrar automáticamente por mi organización  
**And** NO debo ver candidatos de otras organizaciones  

**Given** que un usuario intenta acceder a datos de otra organización  
**When** se realiza la petición  
**Then** el sistema debe devolver un error 403 (Forbidden)  
**And** debe registrar el intento de acceso no autorizado en el ActivityLog  

**Dependencias:**
- US-001 (Autenticación)
- Modelo de datos con `organization_id` en todas las entidades relevantes
- Row-level security en PostgreSQL o filtrado a nivel de aplicación

**Prioridad sugerida:** **ALTA** (MoSCoW: Must Have)

**Justificación de prioridad:**
- **Must Have**: El sistema está diseñado como multi-tenant desde el inicio. Sin aislamiento de datos, hay riesgos graves de seguridad y privacidad.

**Estimación:** **13 puntos** (Planning Poker)

**Nota:** Esta es una historia de infraestructura que debe implementarse desde el inicio. Afecta a todas las demás historias.

---

## Tabla de Tickets de Trabajo

Esta tabla consolida todos los tickets de trabajo necesarios para completar el backlog, organizados por User Story y con estimaciones sugeridas.

| ID Ticket | User Story | Ticket | Descripción | Estimación (Puntos) | Prioridad | Tipo |
|---|---|---|---|---|---|---|
| **ÉPICA 1: Autenticación y Gestión de Usuarios** |
| T-001-01 | US-001 | Configurar proyecto ASP.NET Core | Crear estructura base del proyecto con dependencias | 2 | Alta | Setup |
| T-001-02 | US-001 | Crear entidad User y migración | Modelo User con campos de autenticación | 3 | Alta | Backend |
| T-001-03 | US-001 | Implementar servicio de hash | Hash de contraseñas con BCrypt | 2 | Alta | Backend |
| T-001-04 | US-001 | Servicio de generación de JWT | Generar tokens JWT con claims | 3 | Alta | Backend |
| T-001-05 | US-001 | Endpoint POST /api/auth/login | Autenticación y devolución de tokens | 5 | Alta | Backend |
| T-001-06 | US-001 | Endpoint POST /api/auth/refresh | Renovación de token de acceso | 3 | Alta | Backend |
| T-001-07 | US-001 | Middleware de autenticación JWT | Validar tokens en requests | 5 | Alta | Backend |
| T-001-08 | US-001 | Rate limiting en login | Protección contra brute force | 3 | Alta | Backend |
| T-001-09 | US-001 | Crear DTOs de request/response | DTOs para autenticación | 2 | Alta | Backend |
| T-001-10 | US-001 | Validación con FluentValidation | Validar email y contraseña | 2 | Alta | Backend |
| T-001-11 | US-001 | Configurar CORS | Permitir requests desde frontend | 1 | Alta | Backend |
| T-001-12 | US-001 | Unit tests - Servicio de auth | Tests de lógica de autenticación | 5 | Alta | Testing |
| T-001-13 | US-001 | Integration tests - Endpoints | Tests end-to-end de auth | 5 | Alta | Testing |
| T-001-14 | US-001 | Documentación Swagger | Documentar endpoints de auth | 2 | Media | Documentación |
| T-020-01 | US-020 | Implementar filtrado por organización | Aislamiento de datos multi-tenant | 8 | Alta | Backend |
| T-020-02 | US-020 | Row-level security en PostgreSQL | Configurar RLS para multi-tenancy | 5 | Alta | Backend |
| T-020-03 | US-020 | Middleware de organización | Inyectar organization_id en contexto | 3 | Alta | Backend |
| T-020-04 | US-020 | Tests de aislamiento multi-tenant | Verificar que no hay fuga de datos | 5 | Alta | Testing |
| **ÉPICA 2: Gestión de Vacantes** |
| T-002-01 | US-002 | Crear entidad Job y migración | Modelo de datos para vacantes | 3 | Alta | Backend |
| T-002-02 | US-002 | Crear entidad JobStage y migración | Modelo para etapas del pipeline | 2 | Alta | Backend |
| T-002-03 | US-002 | Endpoint POST /api/jobs | Crear nueva vacante | 5 | Alta | Backend |
| T-002-04 | US-002 | Endpoint GET /api/jobs/{id} | Obtener detalle de vacante | 2 | Alta | Backend |
| T-002-05 | US-002 | Endpoint PUT /api/jobs/{id} | Actualizar vacante | 3 | Alta | Backend |
| T-002-06 | US-002 | Validación de formulario de vacante | Validar campos requeridos | 3 | Alta | Backend |
| T-002-07 | US-002 | Componente React - Formulario de vacante | UI para crear/editar vacante | 8 | Alta | Frontend |
| T-002-08 | US-002 | Tests - Servicio de vacantes | Unit tests del servicio | 5 | Alta | Testing |
| T-003-01 | US-003 | Integración con LinkedIn Jobs API | Publicar en LinkedIn | 8 | Media | Integración |
| T-003-02 | US-003 | Integración con Indeed API | Publicar en Indeed | 8 | Media | Integración |
| T-003-03 | US-003 | Servicio de publicación asíncrono | Cola de trabajos para publicación | 5 | Media | Backend |
| T-003-04 | US-003 | Endpoint POST /api/jobs/{id}/publish | Publicar vacante en canales | 5 | Media | Backend |
| T-003-05 | US-003 | UI - Selección de canales | Componente para elegir canales | 3 | Media | Frontend |
| T-003-06 | US-003 | Manejo de errores de publicación | Registrar y notificar errores | 3 | Media | Backend |
| T-008-01 | US-008 | Endpoint POST /api/jobs/{id}/stages | Crear etapa de pipeline | 3 | Alta | Backend |
| T-008-02 | US-008 | Endpoint PUT /api/jobs/{id}/stages/{stageId} | Actualizar etapa | 2 | Alta | Backend |
| T-008-03 | US-008 | Endpoint DELETE /api/jobs/{id}/stages/{stageId} | Eliminar etapa | 2 | Alta | Backend |
| T-008-04 | US-008 | UI - Editor de pipeline | Componente drag-and-drop para etapas | 8 | Alta | Frontend |
| T-008-05 | US-008 | Validación de orden de etapas | Validar que no haya conflictos | 3 | Alta | Backend |
| **ÉPICA 3: Gestión de Candidatos** |
| T-004-01 | US-004 | Servicio de parsing de PDFs | Extraer texto de PDFs | 8 | Alta | Backend |
| T-004-02 | US-004 | Servicio de parsing de Word | Extraer texto de .docx | 5 | Alta | Backend |
| T-004-03 | US-004 | Extracción de información con NLP | Usar IA para extraer datos estructurados | 13 | Alta | Backend |
| T-004-04 | US-004 | Almacenar datos parseados en JSON | Guardar cv_parsed_data | 2 | Alta | Backend |
| T-004-05 | US-004 | Manejo de errores de parsing | Marcar CVs para revisión manual | 3 | Alta | Backend |
| T-004-06 | US-004 | UI - Visualizar datos parseados | Mostrar información extraída | 5 | Alta | Frontend |
| T-005-01 | US-005 | Integración con LinkedIn API | Obtener datos de perfil | 8 | Media | Integración |
| T-005-02 | US-005 | Servicio de enriquecimiento | Procesar y almacenar datos de LinkedIn | 5 | Media | Backend |
| T-005-03 | US-005 | Resolución de conflictos de datos | Priorizar CV sobre LinkedIn | 3 | Media | Backend |
| T-016-01 | US-016 | Configurar Elasticsearch | Setup e indexación inicial | 5 | Alta | Infraestructura |
| T-016-02 | US-016 | Indexar candidatos en Elasticsearch | Sincronizar datos con ES | 5 | Alta | Backend |
| T-016-03 | US-016 | Endpoint de búsqueda | POST /api/candidates/search | 8 | Alta | Backend |
| T-016-04 | US-016 | UI - Búsqueda avanzada | Componente de búsqueda con filtros | 8 | Alta | Frontend |
| T-016-05 | US-016 | Búsqueda semántica | Implementar búsqueda por similitud | 8 | Alta | Backend |
| **ÉPICA 4: Matching Inteligente con IA** |
| T-006-01 | US-006 | Servicio de extracción de features | Extraer features de candidatos y vacantes | 8 | Alta | Backend |
| T-006-02 | US-006 | Integración con OpenAI Embeddings | Generar embeddings vectoriales | 5 | Alta | Integración |
| T-006-03 | US-006 | Servicio de cálculo de score | Implementar algoritmo de matching | 13 | Alta | Backend |
| T-006-04 | US-006 | Caché de scores en Redis | Almacenar scores calculados | 3 | Alta | Backend |
| T-006-05 | US-006 | Endpoint GET /api/matching/job/{id}/scores | Obtener scores de candidatos | 3 | Alta | Backend |
| T-006-06 | US-006 | Procesamiento asíncrono | Cola para cálculo de scores | 5 | Alta | Backend |
| T-006-07 | US-006 | Tests - Algoritmo de matching | Unit tests del cálculo | 8 | Alta | Testing |
| T-007-01 | US-007 | Integración con GPT-4 | Generar explicaciones con IA | 5 | Media | Integración |
| T-007-02 | US-007 | Servicio de generación de explicaciones | Crear texto explicativo | 5 | Media | Backend |
| T-007-03 | US-007 | UI - Mostrar explicación | Componente para visualizar explicación | 3 | Media | Frontend |
| T-017-01 | US-017 | Endpoint GET /api/matching/job/{id}/recommendations | Obtener recomendaciones | 5 | Alta | Backend |
| T-017-02 | US-017 | Proceso automático de recomendaciones | Disparar al crear vacante | 5 | Alta | Backend |
| T-017-03 | US-017 | UI - Lista de recomendaciones | Mostrar candidatos recomendados | 5 | Alta | Frontend |
| T-017-04 | US-017 | Invitar candidato pasivo | Funcionalidad de invitación | 5 | Alta | Backend |
| **ÉPICA 5: Proceso de Selección y Pipeline** |
| T-009-01 | US-009 | Endpoint PUT /api/applications/{id}/stage | Avanzar candidato a nueva etapa | 3 | Alta | Backend |
| T-009-02 | US-009 | UI - Pipeline Kanban | Componente drag-and-drop | 13 | Alta | Frontend |
| T-009-03 | US-009 | Validación de transiciones | Validar que el avance es válido | 3 | Alta | Backend |
| T-009-04 | US-009 | Actualizar ActivityLog | Registrar cambios de etapa | 2 | Alta | Backend |
| T-010-01 | US-010 | Crear entidad Interview y migración | Modelo de datos para entrevistas | 3 | Alta | Backend |
| T-010-02 | US-010 | Integración con Google Calendar API | Sincronizar con Google Calendar | 8 | Alta | Integración |
| T-010-03 | US-010 | Integración con Microsoft Graph API | Sincronizar con Outlook | 8 | Alta | Integración |
| T-010-04 | US-010 | Endpoint POST /api/interviews | Crear entrevista | 5 | Alta | Backend |
| T-010-05 | US-010 | Verificación de disponibilidad | Consultar calendarios para conflictos | 5 | Alta | Backend |
| T-010-06 | US-010 | UI - Programador de entrevistas | Componente para crear entrevista | 8 | Alta | Frontend |
| T-010-07 | US-010 | Manejo de cancelaciones | Actualizar estado cuando se cancela | 3 | Alta | Backend |
| T-011-01 | US-011 | Crear entidad Evaluation y migración | Modelo de datos para evaluaciones | 3 | Alta | Backend |
| T-011-02 | US-011 | Endpoint POST /api/evaluations | Crear evaluación | 3 | Alta | Backend |
| T-011-03 | US-011 | Consolidación de evaluaciones | Calcular score promedio | 5 | Alta | Backend |
| T-011-04 | US-011 | UI - Formulario de evaluación | Componente para completar evaluación | 5 | Alta | Frontend |
| T-011-05 | US-011 | UI - Visualizar evaluaciones | Mostrar todas las evaluaciones | 3 | Alta | Frontend |
| **ÉPICA 6: Colaboración y Comunicación** |
| T-012-01 | US-012 | Crear entidad Comment y migración | Modelo de datos para comentarios | 2 | Media | Backend |
| T-012-02 | US-012 | Endpoint POST /api/comments | Crear comentario | 3 | Media | Backend |
| T-012-03 | US-012 | Detección de @menciones | Parsear y extraer menciones | 5 | Media | Backend |
| T-012-04 | US-012 | Sistema de notificaciones en tiempo real | WebSockets/SignalR | 8 | Media | Backend |
| T-012-05 | US-012 | UI - Componente de comentarios | Mostrar y agregar comentarios | 5 | Media | Frontend |
| T-012-06 | US-012 | UI - Autocompletado de @menciones | Sugerir usuarios al escribir @ | 3 | Media | Frontend |
| T-013-01 | US-013 | Crear entidad Template y migración | Modelo para plantillas de email | 3 | Alta | Backend |
| T-013-02 | US-013 | Crear entidad Communication y migración | Modelo para comunicaciones | 3 | Alta | Backend |
| T-013-03 | US-013 | Integración con SendGrid | Enviar emails transaccionales | 5 | Alta | Integración |
| T-013-04 | US-013 | Sistema de templates con variables | Sustituir {{variables}} en templates | 5 | Alta | Backend |
| T-013-05 | US-013 | Disparador automático de emails | Enviar al cambiar de etapa | 5 | Alta | Backend |
| T-013-06 | US-013 | Tracking de apertura de emails | Registrar cuando se abre un email | 3 | Alta | Backend |
| T-013-07 | US-013 | UI - Editor de templates | Crear y editar plantillas | 8 | Alta | Frontend |
| **ÉPICA 7: Automatización** |
| T-018-01 | US-018 | Sistema de reglas de auto-rechazo | Motor de reglas configurable | 8 | Media | Backend |
| T-018-02 | US-018 | UI - Configurar reglas | Componente para crear reglas | 5 | Media | Frontend |
| T-018-03 | US-018 | Evaluador de reglas | Ejecutar reglas al aplicar candidato | 5 | Media | Backend |
| T-018-04 | US-018 | Reversión de rechazo automático | Permitir revertir rechazo | 2 | Media | Backend |
| **ÉPICA 8: Analytics y Reportes** |
| T-014-01 | US-014 | Servicio de agregación de métricas | Calcular KPIs | 8 | Media | Backend |
| T-014-02 | US-014 | Endpoint GET /api/analytics/dashboard | Obtener datos del dashboard | 5 | Media | Backend |
| T-014-03 | US-014 | UI - Dashboard ejecutivo | Componente con gráficos y KPIs | 13 | Media | Frontend |
| T-014-04 | US-014 | Filtros del dashboard | Filtrar por fecha, departamento, etc. | 5 | Media | Frontend |
| T-019-01 | US-019 | Constructor de reportes | Sistema para crear reportes personalizados | 13 | Media | Backend |
| T-019-02 | US-019 | Generación de PDFs | Exportar reportes a PDF | 5 | Media | Backend |
| T-019-03 | US-019 | Generación de Excel | Exportar reportes a Excel | 5 | Media | Backend |
| T-019-04 | US-019 | UI - Constructor de reportes | Interfaz para crear reportes | 13 | Media | Frontend |
| **ÉPICA 9: Portal del Candidato** |
| T-015-01 | US-015 | Frontend público - Next.js | Aplicación separada para candidatos | 13 | Alta | Frontend |
| T-015-02 | US-015 | Página de listado de vacantes | Mostrar vacantes publicadas | 5 | Alta | Frontend |
| T-015-03 | US-015 | Página de detalle de vacante | Ver información completa | 3 | Alta | Frontend |
| T-015-04 | US-015 | Formulario de aplicación | Aplicar a vacante | 8 | Alta | Frontend |
| T-015-05 | US-015 | Endpoint POST /api/public/applications | Endpoint público para aplicar | 5 | Alta | Backend |
| T-015-06 | US-015 | Portal de seguimiento | Ver estado de aplicación | 5 | Alta | Frontend |
| T-015-07 | US-015 | Autenticación de candidatos | Login con email para ver estado | 3 | Alta | Backend |
| **ÉPICA 10: Infraestructura y DevOps** |
| T-INFRA-01 | - | Configurar Docker | Dockerizar aplicaciones | 5 | Alta | DevOps |
| T-INFRA-02 | - | Configurar Kubernetes | Orquestación y despliegue | 13 | Alta | DevOps |
| T-INFRA-03 | - | Pipeline CI/CD | GitHub Actions o GitLab CI | 8 | Alta | DevOps |
| T-INFRA-04 | - | Configurar PostgreSQL | Setup de base de datos | 3 | Alta | DevOps |
| T-INFRA-05 | - | Configurar Redis | Setup de caché | 2 | Alta | DevOps |
| T-INFRA-06 | - | Configurar Elasticsearch | Setup de motor de búsqueda | 5 | Alta | DevOps |
| T-INFRA-07 | - | Configurar S3/MinIO | Almacenamiento de archivos | 3 | Alta | DevOps |
| T-INFRA-08 | - | Monitoreo con Prometheus | Métricas del sistema | 5 | Media | DevOps |
| T-INFRA-09 | - | Logging con ELK Stack | Centralización de logs | 5 | Media | DevOps |
| T-INFRA-10 | - | Configurar CDN | Entrega de assets estáticos | 3 | Media | DevOps |

**TOTAL ESTIMADO:** ~650 puntos de historia

**Nota sobre estimaciones:** Las estimaciones son relativas y se basan en la complejidad, no en horas exactas. Un punto puede representar aproximadamente 4-8 horas de trabajo para un desarrollador promedio, dependiendo de la velocidad del equipo (velocity).

---

## Riesgos y Suposiciones

### Riesgos Identificados

#### 1. **Riesgo: Dependencia de APIs Externas de IA**
**Descripción:** El sistema depende críticamente de APIs externas (OpenAI, Anthropic) para funcionalidades core como matching y parsing de CVs.

**Impacto:** ALTO - Si las APIs fallan o cambian, funcionalidades clave se verían afectadas.

**Mitigación:**
- Implementar circuit breakers y retry policies
- Tener modelos de fallback (ML.NET local)
- Negociar SLAs con proveedores
- Caché agresivo para reducir dependencia
- Monitoreo proactivo de APIs externas

#### 2. **Riesgo: Costos de APIs de IA**
**Descripción:** El uso extensivo de APIs de IA (embeddings, GPT-4) puede generar costos significativos que crecen con el volumen.

**Impacto:** MEDIO - Puede afectar la rentabilidad del producto.

**Mitigación:**
- Optimizar uso de APIs (batching, caché)
- Usar modelos más económicos cuando sea posible
- Implementar límites de uso por plan de suscripción
- Monitorear costos en tiempo real
- Considerar modelos propios fine-tuned a largo plazo

#### 3. **Riesgo: Complejidad del Parsing de CVs**
**Descripción:** Los CVs tienen formatos muy diversos y el parsing puede tener baja precisión inicialmente.

**Impacto:** MEDIO - Afecta la calidad de los datos y la experiencia del usuario.

**Mitigación:**
- Empezar con formatos más comunes (PDF, Word)
- Permitir corrección manual de datos parseados
- Mejorar iterativamente el algoritmo de parsing
- Usar feedback de usuarios para entrenar el modelo
- Marcar CVs no parseables para revisión manual

#### 4. **Riesgo: Integraciones con Job Boards**
**Descripción:** Las APIs de job boards (LinkedIn, Indeed) pueden cambiar, tener límites de rate o requerir aprobaciones complejas.

**Impacto:** MEDIO - Afecta la funcionalidad de publicación multi-canal.

**Mitigación:**
- Implementar abstracción de integraciones (interfaces)
- Manejar errores gracefully
- Tener documentación actualizada de APIs
- Considerar integraciones con partners oficiales
- Implementar fallback a publicación manual

#### 5. **Riesgo: Escalabilidad del Matching con IA**
**Descripción:** Calcular scores de matching para muchos candidatos puede ser lento y costoso.

**Impacto:** ALTO - Afecta la experiencia del usuario y los costos.

**Mitigación:**
- Procesamiento asíncrono en colas
- Caché agresivo de scores y embeddings
- Procesamiento en batch
- Optimizar algoritmo de matching
- Considerar procesamiento incremental

#### 6. **Riesgo: Privacidad y Cumplimiento GDPR**
**Descripción:** El sistema maneja datos personales sensibles y debe cumplir con GDPR y normativas locales.

**Impacto:** ALTO - Riesgo legal y de reputación.

**Mitigación:**
- Implementar derecho al olvido desde el inicio
- Encriptación de datos sensibles
- Políticas de retención de datos
- Consentimiento explícito de candidatos
- Auditoría de acceso a datos
- Revisión legal de funcionalidades

#### 7. **Riesgo: Multi-tenancy y Aislamiento de Datos**
**Descripción:** Errores en el aislamiento de datos pueden causar fuga de información entre organizaciones.

**Impacto:** CRÍTICO - Riesgo de seguridad y privacidad.

**Mitigación:**
- Implementar row-level security en PostgreSQL
- Tests exhaustivos de aislamiento
- Auditoría de acceso a datos
- Revisión de código de seguridad
- Penetration testing

#### 8. **Riesgo: Complejidad Técnica del Stack**
**Descripción:** El stack tecnológico es complejo (React, .NET, PostgreSQL, Redis, Elasticsearch, Kubernetes) y requiere expertise en múltiples tecnologías.

**Impacto:** MEDIO - Puede ralentizar el desarrollo inicial.

**Mitigación:**
- Contratar o capacitar equipo con expertise necesario
- Documentación técnica detallada
- Code reviews rigurosos
- Arquitectura bien definida desde el inicio
- Considerar simplificar stack inicial si es necesario

### Suposiciones

1. **Suposición:** El equipo tiene acceso a credenciales y aprobaciones para APIs externas (LinkedIn, job boards, OpenAI).
   - **Validación:** Confirmar acceso antes de comenzar desarrollo de integraciones.

2. **Suposición:** Existe infraestructura cloud (AWS, Azure, GCP) disponible para despliegue.
   - **Validación:** Confirmar proveedor y configurar cuentas.

3. **Suposición:** Los usuarios finales tienen conocimientos básicos de sistemas ATS o se proporcionará capacitación.
   - **Validación:** Realizar investigación de usuarios y diseñar UI intuitiva.

4. **Suposición:** El volumen inicial de candidatos y vacantes será manejable con la arquitectura propuesta.
   - **Validación:** Definir límites y plan de escalabilidad.

5. **Suposición:** Las organizaciones cliente tienen procesos de reclutamiento similares a los modelados en el PRD.
   - **Validación:** Realizar entrevistas con clientes potenciales para validar workflows.

6. **Suposición:** El presupuesto permite el uso de APIs de IA con el volumen esperado.
   - **Validación:** Calcular costos estimados y validar con stakeholders.

7. **Suposición:** El equipo de desarrollo tiene experiencia con las tecnologías del stack.
   - **Validación:** Evaluar skills del equipo y planificar capacitación si es necesario.

### Lagunas en el PRD

1. **Laguna:** No se especifica el proceso de onboarding de nuevas organizaciones.
   - **Recomendación:** Crear user story para proceso de registro y configuración inicial de organización.

2. **Laguna:** No se detalla el sistema de facturación y suscripciones.
   - **Recomendación:** Definir modelo de facturación y crear épica separada si es necesario.

3. **Laguna:** No se especifica el proceso de migración de datos desde otros ATS.
   - **Recomendación:** Considerar funcionalidad de importación para facilitar adopción.

4. **Laguna:** No se detalla el sistema de permisos granulares mencionado.
   - **Recomendación:** Especificar matriz de permisos y crear user stories detalladas.

5. **Laguna:** No se especifica el proceso de backup y recuperación de datos.
   - **Recomendación:** Incluir en épica de infraestructura.

6. **Laguna:** No se detalla la estrategia de internacionalización (i18n).
   - **Recomendación:** Definir si el sistema será multi-idioma desde el inicio.

---

## Notas Finales

Este backlog es un documento vivo que debe actualizarse continuamente basándose en:
- Feedback de stakeholders
- Aprendizajes del desarrollo
- Cambios en prioridades de negocio
- Nuevos requisitos descubiertos

**Recomendación de Priorización Inicial (MVP):**

Para un MVP (Minimum Viable Product), se recomienda enfocarse en:

1. **Sprint 1-2:** Autenticación, Multi-tenancy, Crear Vacante básica
2. **Sprint 3-4:** Portal del Candidato, Aplicar a Vacante, Parsear CV básico
3. **Sprint 5-6:** Pipeline básico, Avanzar Candidatos, Búsqueda básica
4. **Sprint 7-8:** Matching con IA básico, Programar Entrevista
5. **Sprint 9-10:** Evaluaciones, Comunicaciones automáticas, Dashboard básico

Las funcionalidades avanzadas (reportes personalizables, integraciones complejas, analytics avanzados) pueden implementarse en iteraciones posteriores.

---

**Documento generado el:** [Fecha]  
**Versión:** 1.0  
**Mantenido por:** Product Owner / Equipo de Desarrollo

