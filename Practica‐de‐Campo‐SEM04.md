### Práctica de Campo SEM04 - Product Backlog, Reglas de Negocio y Prototipos

---

### 1. Product Backlog Completo (CanchaYA)

El Product Backlog consta de 22 ítems registrados y categorizados por módulos de experiencia:

#### A. Módulo Público / Cliente
* **`[US-03]` Consulta Pública de Disponibilidad**: Exploración libre de complejos deportivos y horarios sin requerir registro previo.
* **`[US-04]` Registro Opcional de Jugador**: Creación de cuenta rápida (email/Google) para guardar historial de reservas y complejos favoritos.
* **`[US-05]` Filtros Específicos**: Búsqueda por tipo de césped (sintético/natural), infraestructura (techado/al aire libre) e iluminación nocturna.
* **`[US-06]` Grilla Interactiva de Horarios**: Visualización en tiempo real de bloques de hora marcados como "Disponible" u "Ocupado".
* **`[US-07]` Galería de Fotos y Servicios**: Consulta de imágenes del campo, vestuarios, estacionamiento y servicios adicionales del local.
* **`[US-08]` Captura de Datos Mínimos**: Formulario express (nombre completo y teléfono) para apartar un turno.
* **`[US-09]` Carga de Comprobante de Adelanto**: Checkout con QR de Yape/Plin y subida de captura de pago para validar la reserva.
* **`[US-10]` Alquiler de Indumentaria**: Adición de adicionales al turno (petos/chalecos, balones o raquetas).
* **`[US-11]` Confirmación por WhatsApp/Email**: Envío automático del resumen del turno al WhatsApp de la recepción o correo del cliente.
* **`[US-12]` Botón de Contacto Directo**: Botón flotante para iniciar un chat directo de WhatsApp con la recepción del complejo.
* **`[US-18]` Ubicación y Enlace a GPS**: Visualización de la dirección con acceso directo a rutas en Google Maps o Waze.
* **`[US-19]` Módulo de Torneos y Copas**: Consulta de torneos activos, premios (1er lugar), bases y formulario de inscripción de equipos.
* **`[US-20]` Marcado de Favoritos**: Guardado de canchas e instalaciones preferidas para acceso rápido.
* **`[US-21]` Calificación y Comentarios**: Valoración del césped, iluminación y atención tras completar una pichanga.

#### B. Módulo de Gestión / Recepción (Administrador)
* **`[US-01]` Autenticación del Administrador**: Login mediante credenciales seguras para acceder al panel operativo.
* **`[US-02]` Cierre de Sesión Automático**: Cierre por inactividad para resguardar la información financiera y operativa del negocio.
* **`[US-13]` Cuadro Diario de Recepción**: Panel para validar o rechazar comprobantes de pago entrantes y monitorear la ocupación.
* **`[US-14]` Registro Manual Presencial**: Bloqueo de turnos agendados en persona o por llamada telefónica.
* **`[US-15]` Bloqueo por Mantenimiento o Lluvia**: Deshabilitación rápida de canchas por condiciones climáticas o trabajos técnicos.
* **`[US-16]` Ajuste de Tarifas por Horario**: Configuración de precios diferenciados según la hora (tarifa diurna vs. nocturna con luz).
* **`[US-17]` Reporte Simplificado de Ingresos**: Resumen diario de pagos recibidos en efectivo, Yape/Plin y saldos pendientes.

#### C. Flujos y Arquitectura
* **Flujo de Navegación del Usuario (User Flow)**: Mapeo interactivo del recorrido del cliente y administrador.

---

### 2. Reglas de Negocio (RN) y Alineación ODS 12

* **RN-01 (Emisión Digital / ODS 12)**: Toda reserva confirmada genera un comprobante digital enviado vía WhatsApp o correo. Se prohíbe la impresión de tickets o fichas en papel.
* **RN-02 (Uso Eficiente del Espacio / ODS 12)**: Las pre-reservas sin comprobante cargado dentro de un límite de 10 minutos se liberan automáticamente para optimizar la tasa de ocupación.
* **RN-03 (Seguridad de Administración)**: El acceso al panel operativo requiere credenciales válidas y autenticación mediante roles protegidos.
* **RN-04 (Ahorro Energético / ODS 12)**: Configuración de tarifas diferenciadas (diurna/nocturna) para promover la planificación y el apagado de reflectores en horas sin reservas.

---

### 3. Prototipo e Interfaces Iniciales

* **Módulo Cliente**: Vistas maquetadas para exploración de canchas, grilla interactiva, checkout con código QR y visualización de torneos.
* **Módulo Administración**: Modal de login seguro, cuadro diario para aprobación de vouchers y panel de control de disponibilidad.