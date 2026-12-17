# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

> **Guía.** Los temas que necesitas saber antes de diseñar. Cada tema, con **dos fuentes independientes** como mínimo.

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Control de acceso por roles (RF-01, RNF-01) | Laravel organiza los permisos en Policies, una por cada modelo de recurso (Cliente, Publicación, Presupuesto), que comprueban que el recurso pertenece al usuario conectado; los permisos por rol (CM / Cliente) se pueden resolver con un Gate o con el método `before` de la Policy. | [Laravel · Authorization](https://laravel.com/docs/authorization) | 08-12-2026 | `leído` |
| Control de acceso por roles (RF-01, RNF-01) | El control de acceso solo sirve si se comprueba en el servidor, donde el usuario no puede manipularlo. En CMapp sería un fallo que alguien sin iniciar sesión entre a un panel, o que un cliente vea las publicaciones o presupuestos de otro cliente cambiando el número de la URL. | [OWASP Top 10 · A01 Pérdida de Control de Acceso](https://top10.owasp.org/2021/es/A01_2021-Broken_Access_Control/) | 08-12-2026 | `leído` |
| Diseño adaptable (RNF-03) | Tailwind trabaja «mobile first»: las clases sin prefijo son las del móvil y los prefijos añaden cambios a partir de cada ancho (`sm` 640 px, `md` 768 px, `lg` 1024 px, `xl` 1280 px). Para cubrir de 375 px a 1280 px diseño primero para móvil y ajusto con `md`, `lg` y `xl`. | [Tailwind CSS · Responsive design](https://tailwindcss.com/docs/responsive-design) | 08-12-2026 | `leído` |
| Diseño adaptable (RNF-03) | El diseño adaptable busca que la aplicación se vea bien y sea fácil de usar en cualquier tamaño de pantalla: columnas, imágenes y texto se ajustan en proporción y no con un tamaño fijo, usando media queries (`@media`) y la etiqueta `<meta name="viewport">` para que el móvil no muestre la versión de escritorio en pequeño. | [MDN · Diseño adaptable](https://developer.mozilla.org/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) | 08-12-2026 | `leído` |
| Calendario de contenido (RF-03, opcional) | FullCalendar ofrece varias vistas (mes, semana, lista) entre las que puedo probar y elegir; la vista mensual (`dayGridMonth`) sirve para el calendario de CMapp, y las publicaciones se le pasan como eventos (`events`) desde una lista o una URL que devuelve JSON. | [FullCalendar · Docs](https://fullcalendar.io/docs) | 08-12-2026 | `leído` |
| Calendario de contenido (RF-03, opcional) | TOAST UI Calendar también trae vistas mensual, semanal y diaria; además permite mover o alargar una publicación arrastrándola y tiene ventanas ya hechas para crear y ver el detalle de un evento. | [TOAST UI Calendar](https://ui.toast.com/tui-calendar) | 08-12-2026 | `leído` |

## 2. Viabilidad técnica (CE 2b)

> **Guía.** Compara **dos alternativas o más** y decide.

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
| Asistentes de IA (OpenCode, Claude y Gemini) | material | 3 | Todas (documentación y código) |
| Servicio de correo de pruebas | material | 1 cuenta | Aprobaciones (RF-08, RF-10) |
| Alojamiento web | material | 1 (por decidir, fase 6) | Todas (despliegue en H3) |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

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
    U["[Persona que lo usa]"] --> W["[Parte web: tecnología]"]
    W --> S["[Servidor: tecnología]"]
    S --> B[("[Base de datos]")]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |
