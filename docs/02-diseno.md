# 02 · Diseño de mi proyecto (RA2)

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Control de acceso por roles (RF-01, RNF-01) | Laravel organiza los permisos en Policies, una por cada modelo de recurso (Cliente, Publicación, Presupuesto), que comprueban que el recurso pertenece al usuario conectado; los permisos por rol (CM / Cliente) se pueden resolver con un Gate o con el método `before` de la Policy. | [Laravel · Authorization](https://laravel.com/docs/authorization) | 08-12-2026 | `leído` |
| Control de acceso por roles (RF-01, RNF-01) | El control de acceso solo sirve si se comprueba en el servidor, donde el usuario no puede manipularlo. En CMapp sería un fallo que alguien sin iniciar sesión entre a un panel, o que un cliente vea las publicaciones o presupuestos de otro cliente cambiando el número de la URL. | [OWASP Top 10 · A01 Pérdida de Control de Acceso](https://top10.owasp.org/2021/es/A01_2021-Broken_Access_Control/) | 08-12-2026 | `leído` |
| Diseño adaptable (RNF-03) | Tailwind trabaja «mobile first»: las clases sin prefijo son las del móvil y los prefijos añaden cambios a partir de cada ancho (`sm` 640 px, `md` 768 px, `lg` 1024 px, `xl` 1280 px). Para cubrir de 375 px a 1280 px diseño primero para móvil y ajusto con `md`, `lg` y `xl`. | [Tailwind CSS · Responsive design](https://tailwindcss.com/docs/responsive-design) | 08-12-2026 | `leído` |
| Diseño adaptable (RNF-03) | El diseño adaptable busca que la aplicación se vea bien y sea fácil de usar en cualquier tamaño de pantalla: columnas, imágenes y texto se ajustan en proporción y no con un tamaño fijo, usando media queries (`@media`) y la etiqueta `<meta name="viewport">` para que el móvil no muestre la versión de escritorio en pequeño. | [MDN · Diseño adaptable](https://developer.mozilla.org/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) | 08-12-2026 | `leído` |
| Calendario de contenido (RF-03, opcional) | FullCalendar ofrece varias vistas (mes, semana, lista) entre las que puedo probar y elegir; la vista mensual (`dayGridMonth`) sirve para el calendario de CMapp, y las publicaciones se le pasan como eventos (`events`) desde una lista o una URL que devuelve JSON. | [FullCalendar · Docs](https://fullcalendar.io/docs) | 08-12-2026 | `leído` |
| Calendario de contenido (RF-03, opcional) | TOAST UI Calendar también trae vistas mensual, semanal y diaria; además permite mover o alargar una publicación arrastrándola y tiene ventanas ya hechas para crear y ver el detalle de un evento. | [TOAST UI Calendar](https://ui.toast.com/tui-calendar) | 08-12-2026 | `leído` |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: Laravel + MySQL + Blade/Tailwind | Alternativa B: PHP sin framework + MySQL |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Laravel: no lo he usado; lo conocí investigando para este proyecto. PHP se ve en el módulo 0613 Desarrollo web en entorno servidor. | PHP se ve en el módulo 0613 Desarrollo web en entorno servidor. |
| Coste | 0 € (software libre) | 0 € (software libre) |
| ¿Cubre mis requisitos? | Sí: trae autenticación, Policies para RNF-01 y migraciones/seeders para REST-03 | Sí, pero hay que programar a mano login, roles y control de acceso |
| Principal riesgo | Curva de aprendizaje del framework | Más código propio, más errores de seguridad y más tiempo |

**Decisión y motivo:** elijo Laravel porque es una buena oportunidad para aprenderlo y tener una herramienta más al presentar mi proyecto, y es un valor extra a la hora de buscar trabajo: aunque no me convierta en experta, tener conocimientos me sirve. Además, la idea es desarrollar esta app con IA y con las herramientas que nos hagan más efectivos como desarrolladores, para ahorrar tiempo y dedicarlo a las decisiones de negocio. **Qué pierdo:** al principio dedico tiempo a aprender el framework desde cero, y dependo de su forma de organizar el código: si algo falla, tengo que entender cómo funciona Laravel por dentro.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Acceso y roles | Alta del cliente por el CM, inicio de sesión, cambio de contraseña en el primer acceso, rol CM / Cliente y control de acceso | RF-01, RNF-01 |
| Clientes y cuentas | Alta, edición y listado de clientes con su ficha (temática, manual de marca, zona horaria y redes que se gestionan) | RF-02 |
| Calendario y publicaciones | Publicaciones de distintos tipos (imagen, vídeo por enlace, carrusel, reel, short) para una o varias redes, con copy, fecha y hora y sus estados; vista de calendario mensual donde se pueden mover las publicaciones arrastrándolas para reorganizarlas | RF-03, RF-06 (ampliación) |
| Aprobaciones | Aprobación completa o por partes, cambios con comentario y 1 ronda incluida; envío de la tanda a revisión con aviso y recordatorio al cliente, avisos al CM y cancelación automática si no se aprueba a tiempo | RF-04, RF-08, RF-09, RF-10 |
| Presupuestos | Paquete mensual de N publicaciones por red con precio final; el cliente acepta, rechaza o pide cambios; las publicaciones se descuentan al programarlas y no se pueden enviar más de las contratadas; el cliente ve contratadas y pendientes de aprobar | RF-05 |
| Panel de estadísticas | Totales y evolución mensual por cuenta | RF-07 (ampliación) |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Separar el entorno de trabajo del CM y el portal del cliente con acceso por roles. | Cada rol entra solo a su panel y el 100 % de los intentos de un cliente de abrir recursos de otro cliente se rechazan (403 o redirección). |
| OBJ-02 Planificar en un único sitio el contenido de todos los clientes, sin calendarios externos ni PDFs. | El CM da de alta 3 clientes de prueba y planifica un mes de cada uno (10 publicaciones) sin salir de la app. |
| OBJ-03 Formalizar con el cliente las aprobaciones y los presupuestos, dejando registro. | El 100 % de los cambios de estado de publicaciones y presupuestos quedan guardados con fecha y usuario. |
| OBJ-04 Ofrecer al cliente una aplicación ágil que funcione desde cualquier dispositivo. | Las rutas principales responden en menos de 2 s y la maquetación es correcta de 375 px a 1280 px. |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| RF-01 a RF-05, RF-08 a RF-10 y RNF-01 a RNF-03 (versión mínima). Si el tiempo aprieta, RF-09 es lo primero que se recorta | Publicación automática en las redes mediante sus APIs: requiere permisos de cada red y no cabe en el plazo (REST-02); queda para una versión futura, después del FP |
| Datos de ejemplo o ficticios | RF-06 (copys con IA) y RF-07 (panel de estadísticas): son ampliaciones; solo se harán si sobra tiempo tras la versión mínima |
| — | Pagos en línea y facturas: el presupuesto va a precio final y por ahora no se factura desde la app |
| — | Varias personas por cliente (por ejemplo, un asistente) y colaboradores del CM: ampliaciones |
| — | Horario laborable configurable por el CM y límite mensual de cambios: ampliaciones; en la versión mínima, días laborables de lunes a viernes y 1 ronda por publicación |
| — | Subir vídeos a la app: en la versión mínima se indica un enlace (por ejemplo, de Drive) |
| — | Otros idiomas: la primera versión es solo en español |
| — | Datos personales reales (REST-03): solo datos de ejemplo |
| — | App móvil nativa: el diseño adaptable (RNF-03) cubre el móvil |

## 5. Recursos (CE 2e)

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| Desarrolladora (alumna) | personal | 105 h (4 h por semana, de nov-2026 a may-2027) | Todas |
| Tutor del proyecto | personal | 1 revisión por semana | Todas (seguimiento) |
| Cliente de confianza que prueba la app (con datos ficticios, REST-03) | personal | 2 h (fase de pruebas) | Aprobaciones, Presupuestos |
| Ordenador personal | material | 1 | Todas |
| Conexión a internet | material | 1 línea | Todas |
| VS Code | material | 1 | Todas |
| Laragon (PHP, MySQL, Composer y Node.js en local) | material | 1 | Todas |
| Laravel | material | 1 | Todas |
| Tailwind CSS | material | 1 | Todas (interfaz) |
| FullCalendar | material | 1 | Calendario y publicaciones |
| Git y GitHub | material | 1 repositorio | Todas |
| Asistentes de IA (OpenCode y Claude, planes gratuitos) | material | 2 | Todas (documentación y código) |
| Servicio de correo de pruebas | material | 1 cuenta | Aprobaciones (RF-08, RF-10) |
| Alojamiento web | material | 1 (por decidir, fase 6) | Todas (despliegue en H3) |

## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Desarrolladora (alumna) | 105 h | 10,30 €/h | 1.081,50 € | [XIX Convenio de consultoría y TIC](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-7766), anexo I, tablas de 2026, área 3 (Programación), grupo D, nivel 3: 18.542,34 € al año ÷ 1.800 h de jornada anual (art. 20). 17-12-2026, `sin leer` |
| Tutor del proyecto | 1 revisión por semana | 0 € | 0 € | Lo pone el centro dentro del ciclo; no tiene coste para el proyecto |
| Cliente de confianza que prueba la app | 2 h | 0 € | 0 € | Colabora sin coste |
| Ordenador personal | 1 | 0 € | 0 € | Ya lo tengo; no se compra para el proyecto |
| Conexión a internet | 1 línea | 0 € | 0 € | Ya la tengo; no tiene coste aparte para el proyecto |
| VS Code | 1 | 0 € | 0 € | Gratuito |
| Laragon | 1 | 0 € | 0 € | Gratuito para uso no comercial ([política de Laragon](https://laragon.org/free-license-policy)) |
| Laravel | 1 | 0 € | 0 € | Software libre |
| Tailwind CSS | 1 | 0 € | 0 € | Software libre |
| FullCalendar | 1 | 0 € | 0 € | Versión estándar, software libre |
| Git y GitHub | 1 repositorio | 0 € | 0 € | Git es libre y el plan gratuito de GitHub incluye repositorios públicos |
| Asistentes de IA (OpenCode y Claude) | 2 | 0 € | 0 € | Uso sus planes gratuitos para el proyecto |
| Servicio de correo de pruebas | 1 cuenta | 0 € | 0 € | Plan gratuito |
| Alojamiento web | 1 | 0 € | 0 € | Por ahora la app se presenta en local; se decide en la fase 6 |
| **Total** | | | **1.081,50 €** | |

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** 0 €. El único coste del presupuesto son mis horas (1.081,50 €), que aporto con mi trabajo y no se pagan en dinero; el resto de recursos son gratuitos o ya los tengo.

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| Recursos propios: mis horas de trabajo | 1.081,50 € (105 h) | Se aportan en tiempo, no en dinero; no hay que devolverlas |
| Recursos propios: ordenador e internet | 0 € | Ya los tengo |
| Si en la fase 6 hace falta alojamiento | Lo que cueste el plan elegido | Lo pagaría con ahorros propios; si se presenta en local, no hace falta |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    CM["Community Manager"] -->|"gestiona clientes, publicaciones y presupuestos"| S["CMapp"]
    C["Cliente"] -->|"aprueba publicaciones y acepta presupuestos"| S
    S -->|"avisa y recuerda publicaciones por aprobar (RF-08)"| M["Servicio de correo"]
    M -->|"correo de aviso con enlace a CMapp"| C
```

**Cómo leerlo:** el Community Manager carga en CMapp todo el contenido del cliente y, al terminar el paquete contratado, CMapp envía un aviso por correo al cliente. El cliente entra en CMapp para aceptar, pedir cambios o rechazar las publicaciones; el correo solo avisa y recuerda, todo se decide dentro de la aplicación.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    CM["Community Manager"] --> W["Parte web: vistas Blade + Tailwind CSS + FullCalendar (JavaScript)"]
    C["Cliente"] --> W
    W -->|"formularios y peticiones HTTP"| S["Servidor: Laravel (PHP), con controladores, Policies y tarea programada (RF-09)"]
    S -->|"consultas Eloquent"| B[("Base de datos: MySQL")]
    S -->|"avisos RF-08 y RF-10"| M["Servicio de correo de pruebas"]
```

**Cómo leerlo:** el CM y el cliente usan CMapp desde el navegador, con pantallas hechas en Blade y Tailwind y el calendario de FullCalendar. Cada acción llega al servidor Laravel, que comprueba con las Policies que el usuario puede hacerla, guarda los datos en MySQL y envía los avisos por correo; una tarea programada cancela cada día las publicaciones que no se aprobaron a tiempo (RF-09).

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o| CLIENTE : "es"
    CLIENTE ||--o{ RED_CLIENTE : "gestiona"
    CLIENTE ||--o{ PUBLICACION : "tiene"
    PUBLICACION }o--|{ RED_CLIENTE : "se publica en"
    PUBLICACION ||--o{ REVISION : "recibe"
    USUARIO ||--o{ REVISION : "hace"
    CLIENTE ||--o{ PRESUPUESTO : "recibe"
    PRESUPUESTO ||--|{ LINEA_PRESUPUESTO : "incluye"
    USUARIO {
        int id
        string nombre
        string email
        string rol
        boolean debe_cambiar_password
    }
    CLIENTE {
        int id
        string sector
        string manual_marca
        string zona_horaria
    }
    RED_CLIENTE {
        int id
        string red
    }
    PUBLICACION {
        int id
        string tipo
        text copy
        datetime fecha_hora
        string estado
        string enlace_video
    }
    REVISION {
        int id
        string parte
        string decision
        text comentario
        datetime fecha
        boolean ronda_extra
    }
    PRESUPUESTO {
        int id
        date mes
        decimal precio_final
        string estado
    }
    LINEA_PRESUPUESTO {
        int id
        string red
        int num_publicaciones
    }
```

**Cómo leerlo:** cada cliente tiene su usuario para entrar (el CM también es un USUARIO, con rol CM), sus redes, sus publicaciones y sus presupuestos. Una publicación se programa en una o varias redes del cliente, y cada aprobación, petición de cambios o rechazo queda guardado en REVISION con la fecha y el usuario (OBJ-03). Un presupuesto tiene una línea por red con el número de publicaciones contratadas. La tanda que se envía a revisión (RF-08) no tiene tabla propia: son las publicaciones que pasan a «pendiente» a la vez.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Inicio de sesión | CM y cliente | Correo y contraseña; cada rol entra a su panel | RF-01, RNF-01 |
| Cambiar contraseña | Cliente | Obligatoria en el primer acceso | RF-01 |
| Lista de clientes | CM | Clientes con su sector; dar de alta y editar | RF-02 |
| Ficha del cliente | CM | Sector, manual de marca, zona horaria y redes que se gestionan | RF-02 |
| Calendario del cliente | CM | Mes con las publicaciones y su estado; arrastrarlas para moverlas; botón «Enviar a revisión» | RF-03, RF-08, RF-09 |
| Formulario de publicación | CM | Tipo, redes, copy, imagen o enlace del vídeo, fecha y hora | RF-03 |
| Presupuestos | CM y cliente | El CM crea el paquete mensual por red; el cliente lo acepta, lo rechaza o pide cambios | RF-05 |
| Panel del cliente | Cliente | «Contratadas / para aprobar» y lista de publicaciones pendientes | RF-04, RF-05 |
| Revisar publicación | Cliente | Aprobar todo o por partes, pedir cambios con comentario o rechazar | RF-04 |

```mermaid
flowchart LR
    L["Inicio de sesión"] -->|"entra como CM"| LC["Lista de clientes"]
    LC -->|"abrir cliente"| F["Ficha del cliente"]
    F -->|"ver calendario"| CAL["Calendario del cliente"]
    CAL -->|"nueva o editar publicación"| FP["Formulario de publicación"]
    F -->|"presupuestos"| PR["Presupuestos"]
    L -->|"primer acceso del cliente"| CC["Cambiar contraseña"]
    CC -->|"guardar"| PC["Panel del cliente"]
    L -->|"entra como cliente"| PC
    PC -->|"abrir publicación pendiente"| RP["Revisar publicación"]
    PC -->|"ver presupuesto"| PR
```

**Cómo leerlo:** el CM entra a la lista de clientes, abre la ficha de uno y desde ahí va a su calendario, donde crea o edita publicaciones, o a sus presupuestos. El cliente, la primera vez, cambia la contraseña; después entra a su panel, desde el que revisa las publicaciones pendientes o responde a un presupuesto.

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | Puntuación de 90 o más en las pantallas principales | Lighthouse (Chrome), apartado Accesibilidad |
| Rendimiento | Menos de 2 s en las rutas principales (RNF-02) | Pestaña Red de las herramientas del navegador y Lighthouse |
| Seguridad | El 100 % de los intentos de abrir datos de otro cliente se rechazan y no hay claves en el repositorio (RNF-01) | Prueba P-02 con URL forzada; revisar `.env` y `.gitignore` antes de cada Pull Request |
| Diseño adaptable | Sin scroll horizontal ni elementos cortados de 375 px a 1280 px (RNF-03) | Modo dispositivo de las herramientas del navegador, en 375, 768 y 1280 px |
