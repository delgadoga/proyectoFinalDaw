# 01 · Análisis y documentación inicial (RA1)

## 1. Sector y empresas (CE 1a, 1b)

|Empresa| Tamaño | Forma | Ámbito | Servicio | Fuente y fecha | Estado |
|---|---|---|---|---|---|---|
| [Metricool](https://metricool.com/es/que-es-metricool/) | +100 empleados | Scale-up tecnológica de origen español en rápido crecimiento. Estructura dinámica orientada a producto (Product-Led Growth) | Origen español; expansión internacional | Plataforma todo-en-uno de analítica, planificación, gestión de campañas de anuncios y generación automática de informes para agencias y freelancers. | [ir](https://es.wikipedia.org/wiki/Metricool) — 2026-11-18 | `leído` |
| [Agorapulse](https://www.agorapulse.com/es/) | Empresa mediana (aprox 200 empleados) | De capital privado. Organización híbrida con fuerte enfoque en soporte al cliente y éxito del usuario | Distribución internacional | Herramienta centrada en la gestión de comunidades, CRM social y colaboración directa con clientes. | [ir](https://dealroom.co/companies/agorapulse/) — 2026-11-18 | `leído` |
| [Sendible](https://www.sendible.com) | Pyme con un equipo reducido (11-50 empleados) | Pyme tecnológica (fundada en 2009). Pertenece al grupo Traject desde su adquisición en 2021 y funciona con un modelo *remote-first* | Británica | Plataforma de gestión de redes sociales para agencias y marcas con muchas cuentas: programación, bandeja de entrada, informes | [ir](https://www.linkedin.com/company/sendible/about/) — 2026-11-18 | `leído` |
| [Sprout Social](https://sproutsocial.com/es/) | +1.300 empleados (Enterprise) | Corporación pública. Estructura jerárquica funcional con fuertes divisiones de ventas B2B (Enterprise Sales) e ingeniería de datos | Estados Unidos, Polonia e Irlanda | Plataforma integral de nivel empresarial con foco en inteligencia de negocio, social listening avanzado y gestión de grandes equipos. | [ir](https://www.linkedin.com/company/sprout-social-inc-/about/) — 2026-11-18 | `leído` |
| [Hootsuite](https://www.hootsuite.com/lp/hootsuite) | Empresa de gran escala (aprox 1.000 empleados) | Organización matricial orientada a cuentas corporativas y alianzas estratégicas | Presencia global | Suite todo-en-uno para programación multicanal, publicidad social (Social Ads). | [ir](https://www.reveliolabs.com/companies/hootsuite/employees/) — 2026-11-18 | `leído` |
| [Planable](https://planable.io) | Aprox 60 empleados | Startup ágil (fundada en 2016) con estructura horizontal y ciclos rápidos de desarrollo de software | Estados Unidos | Software especializado en la colaboración visual, vista previa de feeds y flujos de aprobación de contenido entre agencias y clientes. | [ir](https://start-up.ro/rd36869) — 2026-11-18 | `leído` |
| [Later](https://later.com) | Unos 300 empleados antes de su última adquisición | Adquirida en 2022 por Mavrck y unificada bajo la marca Later en 2024 | Origen canadiense (fundada en 2014 como Latergramme); equipo remoto con centros en Boston, Toronto y Vancouver | Planificación visual y programación de contenidos (Later Social), marketing de influencers (Later Influence) con foco en Instagram y TikTok para marcas y creadores. | [ir](https://techcouver.com/2022/04/27/later-acquired-by-mavrck/) — 2026-11-18 | `leído` |
| [Buffer](https://buffer.com) | Empresa pequeña (aprox 70 empleados) | Pionera en trabajo 100 % remoto y cultura transparente. Estructura plana, ágil y con equipos autónomos reducidos (squads) | Global Team | Herramienta minimalista enfocada en la publicación sencilla, analítica básica y gestión ágil para creadores y pequeñas empresas. | [ir](https://www.linkedin.com/company/bufferapp/about/) — 2026-11-18| `leído` |
| [Publer](https://publer.io) | Equipo pequeño de unas pocas decenas de personas | Pyme autofinanciada (bootstrapped) (fundada entre 2015 y 2017), estructura plana orientada a producto | De origen albanés | Programación y analítica multired a bajo coste: calendario visual, publicación masiva, reciclado de publicaciones, asistente de IA y colaboración en equipo, orientada a freelancers y pequeñas agencias. | [ir](https://www.gartner.com/reviews/product/publer/) — 2026-11-18 | `leído` |



**Empresa tipo: scale-up SaaS de gestión de redes sociales.** Es un modelo representativo construido a partir de las empresas anteriores (Metricool, Sendible, Buffer, Publer): una compañía de software como servicio (SaaS) de entre 50 y 150 personas, organizada por funciones con equipos de producto pequeños y trabajo híbrido o remoto.

```mermaid
flowchart TD
    CEO["Dirección General"]
    CEO --> PROD["Producto y Diseño"]
    CEO --> ING["Ingeniería y Datos"]
    CEO --> MKT["Marketing y Crecimiento"]
    CEO --> VEN["Ventas"]
    CEO --> CS["Cliente y Soporte"]
    CEO --> ADM["Administración, Finanzas y Legal"]
    CEO --> RRHH["Recursos Humanos"]
    PROD --> PM["Product Management"]
    PROD --> UX["Diseño UX/UI"]
    ING --> FE["Frontend"]
    ING --> BE["Backend e integraciones con APIs de redes"]
    ING --> DATA["Datos e IA"]
    ING --> QA["QA y DevOps"]
    MKT --> CONT["Contenidos y SEO"]
    MKT --> GROW["Growth y captación"]
    VEN --> SDR["Ventas B2B y agencias"]
    VEN --> PART["Alianzas y partners"]
    CS --> SUP["Soporte"]
    CS --> ONB["Onboarding y formación"]
```

| Departamento | Funciones principales |
|---|---|
| Dirección General | Define la estrategia y la visión del producto, fija objetivos y gestiona la relación con inversores o socios. |
| Producto y Diseño | Decide qué se construye y en qué orden (hoja de ruta), recoge necesidades de los usuarios y diseña la experiencia y la interfaz. |
| Ingeniería y Datos | Desarrolla y mantiene la plataforma (frontend, backend), integra las APIs de las redes sociales, entrena o integra funciones de IA, prueba el software y gestiona el despliegue y la disponibilidad. |
| Marketing y Crecimiento | Atrae usuarios mediante contenidos, SEO, campañas y pruebas de crecimiento; mide la conversión del registro a cliente de pago. |
| Ventas y Alianzas | Vende los planes a agencias y empresas, negocia acuerdos con partners e integraciones y gestiona las cuentas de mayor tamaño. |
| Cliente y Soporte | Resuelve incidencias, forma a los nuevos clientes (onboarding), reduce la baja de clientes (*churn*) y traslada sus peticiones a Producto. |
| Administración, Finanzas y Legal | Controla facturación, cobros, presupuestos y contabilidad; se ocupa de contratos, protección de datos y normativa. |
| Recursos Humanos | Selecciona, forma y retiene al equipo; gestiona contratos, nóminas y prevención de riesgos laborales. |


## 2. Necesidades y oportunidades (CE 1c, 1d)


1. **Automatización y escalado de la creación de contenido mediante IA generativa**
Es la necesidad con mayor impacto directo en la reducción de costes operativos por cliente. Permite multiplicar el volumen de publicaciones sin incrementar proporcionalmente las horas de trabajo.
2. **Flujos de aprobación de clientes centralizados y sin fricción (Client Approval Workflows)** Crítico para la retención de cuentas. Los retrasos en la validación por parte del cliente son la causa número uno de cuellos de botella e ineficiencia en las agencias.
3. **Bandeja de entrada unificada de atención al cliente y comunidad (Social Inbox multicanal)** Alto impacto en la reputación de marca. Los consumidores exigen respuestas casi instantáneas (el 73% abandona o cambia de marca si no recibe respuesta rápida en redes).
4. **Generación automática de informes de ROI y analíticas personalizables (White-label)** Necesidad administrativa recurrente. Demostrar el retorno de inversión mes a mes es el factor determinante para evitar la cancelación (churn) de los clientes de una agencia.

**Criterio de priorización.** Las necesidades se ordenan por su impacto económico para un community manager o una agencia pequeña: reducción de costes por cliente, retención de cuentas y protección de la reputación. A igual impacto, se prioriza la que resulta abordable en un proyecto de unos 2 a 4 meses.

**Oportunidades de negocio.** El mercado del software de gestión de redes sociales crece de forma sostenida: Mordor Intelligence lo valora en **19.840 millones de USD en 2025** y prevé **42.760 millones en 2031**, con un crecimiento anual compuesto (CAGR) del **14,2 %**; además, la modalidad en la nube ya supone el 61,23 % del mercado. Otras consultoras publican previsiones más altas (hasta un 25,35 % de CAGR según 360iResearch), por lo que se toma la cifra más conservadora como referencia. Dentro de este mercado, la oportunidad de CMapp está en el nicho de freelancers y pequeñas agencias de habla hispana que hoy combinan hojas de cálculo, Notion o Trello con herramientas generalistas, y que necesitan unir en un mismo sitio la planificación, la aprobación del cliente y los presupuestos.

_Fuentes:_
- [Hootsuite - Social Trends](https://www.hootsuite.com/es/research/social-trends)
- [Sprout Social: The state of social media 2026](https://sproutsocial.com/insights/the-state-of-social-media/)
- [Hubspot - Marketing Statistics](https://www.hubspot.com/marketing-statistics)
- [Capterra - Sales and Marketinh Software Trends](https://www.capterra.com/resources/sales-and-marketing-software-trends/)
- [SproutSocial - Social Media Customer Statistics](https://sproutsocial.com/insights/social-media-customer-service-statistics/)
- [Mordor Intelligence - Social Media Management Software Market (2026-2031)](https://www.giiresearch.com/report/moi2118208-social-media-management-software-market-share.html)
- [360iResearch - Social Media Management Market (2026-2032)](https://www.marketresearch.com/360iResearch-v4164/Social-Media-Management-Solution-Type-43429023)



## 3. Tipo de proyecto elegido (CE 1e)

**Mi proyecto: CMapp**

Aplicación web de gestión profesional y flujos de trabajo, orientada específicamente a community managers autónomos y pequeñas agencias. El sistema centraliza la gestión de cuentas de múltiples clientes, la planificación de contenidos en calendario, el circuito formal de aprobación de publicaciones y el control de presupuestos/contratos.

Mi objetivo es transformar la gestión de redes sociales en un servicio transparente y orientado a resultados, dotando al cliente de un panel de control interactivo en tiempo real que visibilice el impacto de las publicaciones, justifique el retorno de la inversión (ROI) y consolide la relación de confianza a largo plazo.

**Alternativas consideradas.** Seguir con Notion o Trello sirve al community manager, pero obliga a preparar para cada cliente una presentación en PDF con el resumen de las publicaciones (doble trabajo) y no deja un registro claro de lo aprobado. Las herramientas comerciales (Metricool, Planable, Buffer, Publer y otras, comparadas en [`01b-sota.md`](01b-sota.md)) cobran por marca, canal o espacio de trabajo y, en las páginas consultadas, no integran presupuestos con aceptación del cliente.

## 4. Requisitos y restricciones (CE 1f)

| ID | Requisito | Tipo (funcional / no funcional / restricción) | Cómo se verifica |
|---|---|---|---|
| **RF-01** | El CM debe poder crear la cuenta de cada cliente (correo y contraseña temporal); el cliente inicia sesión y debe cambiar la contraseña en su primer acceso. El sistema diferencia el rol de Community Manager y el de Cliente. | funcional | Crear un cliente como CM, entrar con la contraseña temporal y comprobar que obliga a cambiarla; con credenciales válidas e inválidas, comprobar que cada rol accede solo a su panel. |
| **RF-02** | El CM debe poder dar de alta, editar y listar clientes con su ficha: temática o sector, manual de marca (archivo o enlace), zona horaria y redes que se gestionan (Instagram, Facebook, TikTok, YouTube…). | funcional | Dar de alta un cliente con todos los datos de la ficha, editarlo y comprobar que aparece correctamente en el listado y en la base de datos MySQL. |
| **RF-03** | El sistema debe proporcionar un calendario de contenido donde el CM registra publicaciones con su tipo (imagen, vídeo, carrusel, reel o short), una o varias redes del cliente, copy, y fecha y hora en la zona horaria del cliente. Las imágenes se suben y los vídeos se indican con un enlace. Estados: borrador, pendiente, aprobada, cambios pedidos, rechazada, cancelada y publicada (esta última la marca el CM). | funcional | Crear una publicación de cada tipo y comprobar que se guarda y se ve en el calendario a la hora local del cliente, y que el CM puede marcarla como publicada. |
| **RF-04** | El cliente debe poder aprobar cada publicación completa o por partes (contenido, copy, fecha y hora), pedir cambios con un comentario obligatorio (qué cambiar, por qué y qué sugiere) o rechazarla. Cada publicación incluye 1 ronda de cambios; si el cliente pide otra, se marca como «ronda extra» y el CM decide si la acepta. | funcional | Como cliente, aprobar una parte, intentar pedir cambios sin comentario (no debe dejar) y con comentario, y comprobar que el estado se registra con fecha y usuario; pedir una segunda ronda y comprobar que aparece como «ronda extra». |
| **RF-05** | El CM debe poder crear presupuestos como paquete mensual de N publicaciones por red, con precio final; el cliente puede aceptarlo, rechazarlo o pedir cambios. Cada publicación se descuenta del paquete al programarla, aunque después se cancele. El cliente ve en su panel cuántas publicaciones contrató y cuántas tiene para aprobar, y el CM no puede enviar a revisión más publicaciones de las que quedan en el paquete (las extra se ofrecen con un presupuesto nuevo). | funcional | Crear un presupuesto de 10 publicaciones y comprobar como cliente las tres respuestas; programar 3 publicaciones y comprobar que quedan 7, también después de cancelar una; comprobar que el cliente ve «10 contratadas / 3 para aprobar» y que la app no deja enviar una publicación número 11. |
| **RF-06** | Ampliación (no imprescindible): el Community Manager debe poder generar propuestas de copy para una publicación mediante una API de inteligencia artificial y editarlas antes de guardarlas; el sistema no enviará a la API datos personales de clientes. | funcional | Desde el formulario de una publicación, solicitar un copy indicando tema y tono y comprobar que se muestra una propuesta editable que solo se guarda al confirmarla; con la API desconectada, comprobar que aparece un mensaje de error y que el copy se puede escribir a mano. |
| **RF-07** | Ampliación (no imprescindible): el sistema debe mostrar en un panel (*dashboard*) estadísticas por cuenta (publicaciones por estado y por mes, y métricas de resultados) y permitir al CM enviar cada mes al cliente una propuesta de ideas para el mes siguiente, que el cliente revisa con el flujo de RF-04. | funcional | Registrar datos de ejemplo de tres cuentas y comprobar que el panel muestra los totales y la evolución mensual de cada una y que cada cliente solo ve las suyas; crear una propuesta mensual de ideas como CM y comprobar que el cliente puede aprobarla o rechazarla. |
| **RF-08** | El CM debe poder enviar a revisión con un botón una tanda de publicaciones (mensual o quincenal); el sistema enviará al cliente un único correo de aviso con un enlace a la aplicación y un recordatorio 24 horas antes de que venza el plazo de RF-09 si queda algo pendiente. La aprobación se hace siempre dentro de la aplicación (RF-04). | funcional | Con el correo configurado en modo de pruebas (sin enviar a direcciones reales), enviar a revisión una tanda de varias publicaciones y comprobar que se genera un solo correo para el cliente con el enlace; dejar una pendiente y comprobar que se genera el recordatorio 24 horas antes del plazo. |
| **RF-09** | El sistema debe cancelar automáticamente una publicación que no esté aprobada 3 días laborables (de lunes a viernes, en la zona horaria del cliente) antes de su fecha de publicación; el CM la reprograma a mano y la publicación sigue contando en el paquete (RF-05). Si el tiempo aprieta, es el primer requisito que se recorta. | funcional | Crear una publicación pendiente con fecha dentro de los próximos 3 días laborables, ejecutar la tarea programada y comprobar que pasa a «cancelada», que el CM puede reprogramarla y que el paquete no cambia. |
| **RF-10** | El sistema debe enviar un correo al CM solo cuando un cliente pide cambios o rechaza una publicación o un presupuesto, o cuando se cancela una publicación; las aprobaciones no generan aviso. | funcional | Con el correo en modo de pruebas, provocar cada uno de esos casos y comprobar que generan un correo al CM, y que aprobar no lo genera. |
| **RNF-01** | Seguridad y control de acceso: los clientes solo pueden visualizar los datos, contratos y contenidos estrictamente asignados a su cuenta. | no funcional | Intentar acceder mediante una URL forzada a los recursos de otro cliente y verificar que el sistema deniega el acceso (Error 403 o redirección). |
| **RNF-02** | Rendimiento: las páginas y solicitudes principales de la aplicación deben cargar y responder en menos de 2 segundos bajo condiciones normales. | no funcional | Medir el tiempo de carga y respuesta de las rutas principales utilizando la pestaña de Red (*Network*) de las herramientas de desarrollo del navegador o Lighthouse. |
| **RNF-03** | Usabilidad y adaptabilidad (*responsive design*): la interfaz debe ajustarse correctamente a dispositivos móviles, tablets y escritorios mediante Tailwind CSS / CSS. | no funcional | Comprobar visualmente la interfaz simulando diferentes resoluciones de pantalla (desde 375px hasta 1280px) sin que se rompa la maquetación. |
| **REST-01** | Tecnología: el proyecto debe desarrollarse empleando PHP, el framework Laravel, base de datos MySQL y JavaScript para la interactividad. | restricción | Inspeccionar el repositorio de código fuente y el archivo de dependencias (`composer.json`) para certificar el uso de la pila tecnológica exigida. |
| **REST-02** | Plazo de desarrollo limitado al calendario académico del ciclo formativo de DAW (curso 2026-27), entregando el proyecto por hitos temporales. | restricción | Cumplimiento de las fechas de entrega establecidas en las convocatorias de seguimiento del proyecto final. |
| **REST-03** | Política de datos: la aplicación no utilizará datos personales reales, empleando exclusivamente información de ejemplo o ficticia. | restricción | Revisar la base de datos y los registros de prueba (*seeders*) para confirmar que no contienen datos sensibles reales. |

### Matriz de trazabilidad

| Objetivo | Requisito | Caso de uso | Pantalla o endpoint | Prueba o indicador |
|---|---|---|---|---|
| **OBJ-01** Separar el entorno de trabajo del CM y el portal del cliente con acceso por roles. *Se mide:* cada rol entra solo a su panel y el 100 % de los intentos de un cliente de abrir recursos de otro cliente se rechazan (403 o redirección). | **RF-01** | CU-01 | POST /login, PUT /password | P-01 |
| **OBJ-01** | **RNF-01** | — | Middleware / Policies (Laravel) | P-02 |
| **OBJ-02** Planificar en un único sitio el contenido de todos los clientes, sin calendarios externos ni PDFs. *Se mide:* el CM da de alta 3 clientes de prueba y planifica un mes de cada uno (10 publicaciones) sin salir de la app. | **RF-02** | CU-02 | POST /clientes, GET /clientes | P-03 |
| **OBJ-02** | **RF-03** | CU-03 | POST /publicaciones, PUT /publicaciones/{id} | P-04 |
| **OBJ-02** | **RF-06** (ampliación, no condiciona el objetivo) | pendiente | pendiente | pendiente |
| **OBJ-03** Formalizar con el cliente las aprobaciones y los presupuestos, dejando registro. *Se mide:* el 100 % de los cambios de estado de publicaciones y presupuestos quedan guardados con fecha y usuario. | **RF-04** | CU-04 | PATCH /publicaciones/{id}/estado | P-05 |
| **OBJ-03** | **RF-05** | CU-05 | POST /presupuestos, PATCH /presupuestos/{id}/aceptar | P-06 |
| **OBJ-03** | **RF-08** | pendiente | Aviso por correo al cliente | pendiente |
| **OBJ-03** | **RF-09** | pendiente | Tarea programada de cancelación | pendiente |
| **OBJ-03** | **RF-10** | pendiente | Aviso por correo al CM | pendiente |
| **OBJ-04** Ofrecer al cliente una aplicación ágil que funcione desde cualquier dispositivo. *Se mide:* las rutas principales responden en menos de 2 s y la maquetación es correcta de 375 px a 1280 px. | **RF-07** (ampliación, no condiciona el objetivo) | pendiente | pendiente | pendiente |
| **OBJ-04** | **RNF-02** | — | Consultas Eloquent / Caché | P-07 |
| **OBJ-04** | **RNF-03** | — | Vistas Blade / Tailwind CSS | P-08 |

## 5. Obligaciones fiscales, laborales y de prevención (CE 1g)

Estas obligaciones se aplican a la **explotación real** de CMapp por parte de una persona autónoma (la forma jurídica más sencilla para empezar). Durante el proyecto académico solo aplican las que afectan a datos (REST-03: datos ficticios).

| Obligación | Por qué le toca | Norma | Estado |
|---|---|---|---|
| **Fiscal.** Declaración censal de inicio de actividad (modelos 036 o 037) y elección de epígrafe del IAE. | Porque la actividad de community manager como autónoma debe declararse antes de empezar a facturar. El IAE se declara, pero las personas físicas están exentas de pagarlo. | [Ley 58/2003 General Tributaria](https://www.boe.es/eli/es/l/2003/12/17/58); [RD 1065/2007](https://www.boe.es/eli/es/rd/2007/07/27/1065). | `leído` |
| **Fiscal.** IVA: facturar con IVA (tipo general del 21 %) y presentar el modelo 303 cada trimestre. | Porque presta servicios de gestión de redes sociales a clientes en España. Si el cliente es una empresa de otro país de la UE, se aplica la inversión del sujeto pasivo y se presenta además el modelo 349. | [Ley 37/1992 del IVA](https://www.boe.es/eli/es/l/1992/12/28/37); [RD 1619/2012](https://www.boe.es/eli/es/rd/2012/11/30/1619) (facturación). | `leído` |
| **Fiscal.** IRPF: tributar por la actividad económica (estimación directa simplificada) y presentar el modelo 130 cada trimestre; retención en las facturas a empresas y profesionales. | Porque los ingresos de la actividad tributan como actividad económica. La retención es del 15 %, reducida al 7 % durante el año de inicio y los dos siguientes; el modelo 130 no se presenta si al menos el 70 % de los ingresos llevan retención. | [Ley 35/2006 del IRPF](https://www.boe.es/eli/es/l/2006/11/28/35); [RD 439/2007](https://www.boe.es/eli/es/rd/2007/03/30/439). | `leído` |
| **Fiscal.** Facturación con software verificable (Verifactu). | Porque emite facturas con programas informáticos: los autónomos deben usar un sistema adaptado antes del **1 de julio de 2027**. CMapp solo gestiona presupuestos, que no son facturas; si se ampliara a facturación, el propio software tendría que cumplir el reglamento (obligación vigente para los fabricantes desde el 29 de julio de 2025). | [RD 1007/2023](https://www.boe.es/eli/es/rd/2023/12/05/1007); RDL 15/2025 (aplazamiento). | `leído` |
| **Laboral / Seguridad Social.** Alta en el Régimen Especial de Trabajadores Autónomos (RETA) y cotización mensual por ingresos reales. | Porque la actividad es habitual y con ánimo de lucro; se tramita antes de iniciar la actividad. Existe una cuota reducida para nuevas altas (ver apartado 6). | [Ley 20/2007 del Estatuto del Trabajo Autónomo](https://www.boe.es/eli/es/l/2007/07/11/20); [Real Decreto Legislativo 8/2015 (LGSS)](https://www.boe.es/eli/es/rdlg/2015/10/30/8). | `leído` |
| **Laboral / Seguridad Social.** Pluriactividad. | Solo si compagina la actividad con un empleo por cuenta ajena: se cotiza en ambos regímenes, con posible devolución del exceso de cotizaciones, y conviene revisar que el contrato del empleo no tenga pacto de exclusividad. | [LGSS](https://www.boe.es/eli/es/rdlg/2015/10/30/8) y normativa anual de cotización. | `leído` |
| **Laboral / Seguridad Social.** Trabajador autónomo económicamente dependiente (TRADE). | Porque, con pocos clientes (el caso de partida son 3), uno solo podría concentrar más del 75 % de los ingresos; en ese caso hay que formalizar y registrar un contrato específico con ese cliente. | [Ley 20/2007](https://www.boe.es/eli/es/l/2007/07/11/20), arts. 11 y 12. | `leído` |
| **Laboral.** Contratación de personal. | No aplica en la fase inicial (proyecto individual). Si se contrata: alta como empleador en la Seguridad Social, contrato, nóminas y cotizaciones. | [Estatuto de los Trabajadores (RDL 2/2015)](https://www.boe.es/eli/es/rdlg/2015/10/23/2). | `leído` |
| **Prevención de riesgos.** Cumplir las normas de prevención y recibir formación; cuidar el puesto de trabajo con pantallas (ergonomía). | Porque trabaja de forma habitual con pantallas. Sin trabajadores a cargo, no se exige plan ni servicio de prevención, pero sí aplicar las medidas básicas (postura, iluminación, pausas). Si se contrata personal: evaluación de riesgos, plan de prevención y vigilancia de la salud. | [Ley 31/1995 de Prevención de Riesgos Laborales](https://www.boe.es/eli/es/l/1995/11/08/31); [Ley 20/2007](https://www.boe.es/eli/es/l/2007/07/11/20) (arts. 8 y 16); [RD 488/1997](https://www.boe.es/eli/es/rd/1997/04/14/488) (pantallas de visualización). | `leído` |
| **Protección de datos.** Tratar datos personales de CMs y clientes con base legal, informar al usuario, aplicar medidas de seguridad (contraseñas cifradas, control de acceso) y llevar un registro de actividades de tratamiento. | Porque CMapp guardará datos personales de CMs y clientes en cuanto haya datos reales. Si el CM usa la app con datos de sus clientes, CMapp actúa como encargado del tratamiento y requiere un contrato de encargo. En el proyecto académico se usan solo datos ficticios (REST-03). | [Reglamento (UE) 2016/679 (RGPD)](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [Ley Orgánica 3/2018 (LOPDGDD)](https://www.boe.es/eli/es/lo/2018/12/05/3/con). | `leído` |
| **Servicios digitales.** Aviso legal con los datos del titular, política de privacidad y política de cookies. | Porque la web pública de la aplicación debe informar al usuario una vez que ofrezca un servicio con actividad económica. | [Ley 34/2002 (LSSI-CE)](https://www.boe.es/eli/es/l/2002/07/11/34), art. 22.2 para cookies. | `leído` |
| **Inteligencia artificial.** Transparencia al generar textos o contenidos con IA. | Porque RF-06 usa una API de IA para generar copys. Hay que verificar el calendario de aplicación vigente cuando se desarrolle esa función. | [Reglamento (UE) 2024/1689 (Ley de IA)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), art. 50. | `leído` |


## 6. Ayudas y subvenciones (CE 1h)

| Ayuda | Organismo | Requisitos | Plazo | Fuente |
|---|---|---|---|---|
| Cuota reducida de inicio de actividad (tarifa plana): 80 € al mes durante los primeros 12 meses. | Seguridad Social (RETA). | Alta como autónomo por primera vez o tras un periodo previo sin estar de alta. Se puede prorrogar 12 meses más si los rendimientos netos son inferiores al salario mínimo (a verificar al darse de alta). | Se solicita al tramitar el alta; no depende de una convocatoria. | [Seguridad Social](https://www.seg-social.es) y [ejemplo de aplicación en 2026](https://asest.es/story/parque-centro-oviedo-mafalda-edificio-ayudas-emprendedores/) |
| Ayuda al Fomento del Empleo Autónomo (Principado de Asturias): entre 3.400 y 4.600 € según el concejo del domicilio fiscal. | Consejería de Ciencia, Industria y Empleo (Servicio de Emprendedores y Economía Social). | Alta en el RETA en el periodo que fije cada convocatoria, domicilio fiscal en Asturias y mantener la actividad en Asturias al menos 2 años. | La convocatoria de 2026 (altas de 2025) estuvo abierta del 20-05-2026 al 19-06-2026 y está cerrada; las altas de 2026 dependerán de la siguiente convocatoria (a confirmar en el BOPA). | [Billeo - Alta de autónomo en Asturias](https://www.billeo.es/alta-autonomo/asturias) |
| Ayudas para el impulso empresarial de autónomos, microempresas, pequeñas y medianas empresas (Principado de Asturias). | Consejería de Ciencia, Industria y Empleo. | Autónomo, microempresa o pyme con establecimiento permanente en Asturias; las condiciones concretas fijan las bases reguladoras de cada convocatoria. | Convocatoria 2026: 10 días hábiles desde el día siguiente a su publicación en el BOPA (1-jun-2026); cerrada. | [BOPA nº 103, 1-jun-2026](https://www.asturias.es/bopa/2026/06/01/2026-03264.pdf) |

## 7. Guion de trabajo (CE 1i)


| Fase | Fechas | Tareas principales | Responsable | Hito |
|---|---|---|---|---|
| 1 Análisis | 6-nov a 26-nov-2026 | Documento de inicio y propuesta de proyecto; `01-analisis.md` (empresas, necesidades, requisitos, obligaciones y ayudas); `01b-sota.md` (estado del arte). | Alumna; aprueba la propuesta: tutor. | **H1** 26-nov-2026 |
| 2 Diseño | 26-nov a 10-dic-2026 | `02-diseno.md`: información recopilada, viabilidad técnica, partes del proyecto y alcance (apartados 1 a 4); recursos, presupuesto y financiación (5 a 7); documentación de diseño y calidad (8 y 9). | Alumna; revisa: tutor. | — |
| 3 Planificación | 10-dic-2026 a 21-ene-2027 | Arquitectura de la aplicación en Laravel; tablero de GitHub Projects con las tareas; plan de pruebas (P-01 a P-08). | Alumna; revisa: tutor. | **H2** 21-ene-2027 |
| 4 Implementación | 21-ene a 31-mar-2027 | Autenticación y roles (RF-01), clientes y cuentas (RF-02) y calendario (RF-03); flujo de aprobación con avisos por correo y cancelación automática (RF-04, RF-08, RF-09, RF-10) y presupuestos (RF-05); ampliaciones opcionales (copys con IA, RF-06; panel de estadísticas, RF-07) si hay tiempo. | Alumna. | — |
| 5 Pruebas | 1-abr a 23-abr-2027 | Pruebas P-01 a P-08; rendimiento y diseño adaptable (RNF-02, RNF-03); corrección de errores. | Alumna. | — |
| 6 Despliegue | 26-abr a 7-may-2027 | Despliegue de la aplicación en un servidor (opción pendiente de decidir); memoria final y matriz de trazabilidad completa. | Alumna; evalúa: tutor. | **H3** 7-may-2027 |
| 7 Seguimiento, control y cierre | 11-feb a 18-jun-2027 (en paralelo a las fases 4, 5 y 6) | Registro de tutorías en `registro-tutoria.md`; bitácora de uso de IA; cierre del proyecto. | Alumna; seguimiento: tutor. | — |

## 8. Glosario

*Una cosa, un nombre: define los términos del dominio y de tu proyecto, y anota los sinónimos que **no** vas a usar en ningún documento. Con **5 términos** basta; crece con el proyecto.*

| Término | Definición | Sinónimos que NO uso |
|---|---|---|
| Community Manager (CM) | Profesional, autónomo o de agencia, que gestiona las redes sociales de uno o varios clientes. Es un rol de usuario en CMapp. | Social media manager, gestor de redes, administrador |
| Cliente | Persona o empresa que contrata al CM y accede a la aplicación para revisar y aprobar publicaciones y aceptar presupuestos. Es un rol de usuario en CMapp. | Usuario final, contratante, marca |
| Cuenta | Perfil de una red social (por ejemplo, un perfil de Instagram) que pertenece a un cliente y se gestiona desde CMapp. | Perfil, canal |
| Publicación | Unidad de contenido planificable: imágenes, copy, fecha y hora de publicación. | Post, entrada |
| Calendario de contenido | Agenda visual compartida entre el CM y el cliente donde se ven las publicaciones planificadas. | Parrilla, planner, cronograma |
| Aprobación | Decisión formal del cliente sobre una publicación: aprobar (por partes o completa), pedir cambios o rechazar. Queda registrada. | Visto bueno, conformidad |
| Presupuesto | Propuesta económica que crea el CM para un cliente y que este puede aceptar desde la aplicación. | Oferta, propuesta económica |
| Rol | Tipo de usuario con permisos propios en CMapp (CM o cliente). | Perfil de usuario, tipo de cuenta |
| Tanda | Conjunto de publicaciones de un mes o una quincena que el CM envía a revisión del cliente de una sola vez. | Lote, batch |
| Paquete | Número de publicaciones mensuales por red incluidas en un presupuesto; se descuentan al programarlas. | Plan, bono |
| Ronda de cambios | Cada vez que el cliente pide cambios en una publicación; la primera está incluida y las siguientes son «ronda extra». | Revisión, corrección |

---

## Criterios de evaluación de este documento (RA1, texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1b)** Se han caracterizado las empresas tipo indicando la estructura organizativa y las funciones de cada departamento.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **1g)** Se han determinado las obligaciones fiscales, laborales y de prevención de riesgos y sus condiciones de aplicación.
- **1h)** Se han identificado posibles ayudas o subvenciones para la incorporación de nuevas tecnologías de producción o de servicio que se proponen.
- **1i)** Se ha elaborado el guión de trabajo que se va a seguir para la elaboración del proyecto.
