### Práctica de Campo SEM03 - Restricciones Realistas y Compromiso Ético

En esta sección se evalúan las propuestas tecnológicas **CanchaYA** (elegida para el desarrollo principal), **QhatuFy** y **SamayGo** bajo el cumplimiento de restricciones técnicas de ingeniería y la adopción de prácticas éticas frente al marketing irresponsable.

---

### 1. Matriz de Restricciones Realistas por Proyecto

| Restricción | CanchaYA (Reserva Deportiva) | QhatuFy (Gestión Inmobiliaria) | SamayGo (Reserva de Hospedajes) |
| :--- | :--- | :--- | :--- |
| **Conectividad** | Almacenamiento en caché de la grilla interactiva y sincronización diferida de comprobantes de adelanto. | Caché local de galerías de fotos y datos de locales comerciales para acelerar la carga. | Consulta rápida de tarifas/habitaciones sin depender de conexiones permanentes a internet. |
| **Seguridad** | Cierre de sesión automático por inactividad y autenticación de administradores (`RF02`, `RF04`). | Control de accesos por roles (Propietario e Inquilino) mediante Guards (`Guards`). | Cierre automático de sesión en el panel de recepción para proteger datos de ocupación. |
| **Privacidad** | Captura de datos mínimos de contacto y enmascaramiento en comprobantes de pago. | Escaneo de documentos (OCR) y manejo seguro de datos personales del inquilino. | Registro opcional de huésped y resguardo estricto del DNI/pasaporte. |
| **Accesibilidad** | Grilla interactiva con alto contraste para diferenciar bloques "Disponible" u "Ocupado" (`RF06`). | Buscador jerárquico y mapa interactivo adaptado para navegación intuitiva. | Soporte nativo para Modo Oscuro/Claro y visor de imágenes expandible a pantalla completa. |
| **Rendimiento** | Renderizado ligero de la grilla de horarios en tiempo real para evitar cierres en la app. | Optimización del motor de IA (Qhatu-Advice) para predicciones de zona sin congelar la UI. | Bloqueo automático e instantáneo de overbooking sin latencia en la actualización. |
| **Recursos** | Compresión de imágenes de comprobantes (Yape/Plin) para ahorrar datos móviles. | Carga diferida de imágenes pesadas almacenadas en la base de datos (Supabase). | Consultas ligeras de disponibilidad que reducen el consumo de batería en el móvil. |

---

### 2. Diagnóstico de Marketing Irresponsable vs. Propuestas Éticas

#### Diagnóstico de Prácticas Irresponsables en el Mercado
1. **Precios Ocultos (*Hidden Fees*)**: Estrategia de atraer usuarios con tarifas bajas para luego agregar comisiones inesperadas en la pantalla final de pago.
2. **Falsa Escasez y Presión (*Dark Patterns*)**: Uso de contadores o alertas manipuladas para forzar la toma de decisiones precipitadas por parte del usuario.
3. **Publicidad Engañosa**: Mostrar fotografías retocadas o prometer servicios y comodidades que no existen en la instalación real.

#### Propuestas Éticas de Solución en los Proyectos

* **CanchaYA (Proyecto Principal)**:
  * **Transparencia de Tarifas (`RF16`)**: Desglose claro y visible del costo total en Soles (S/) desde la selección del turno, especificando si aplica tarifa diurna o nocturna con luz sin cargos sorpresa al pagar por Yape/Plin.
  * **Disponibilidad Verídica (`RF06`)**: Actualización transparente de los bloques de tiempo libres u ocupados en tiempo real, sin generar falsa urgencia.
  * **Flexibilidad Operativa (`RF20`)**: Políticas claras y visibles para la reorganización o cancelación de turnos con un margen de anticipación configurado de forma justa por el local.

* **QhatuFy**:
  * **Recomendación Ética por IA (Qhatu-Advice)**: Algoritmos transparentes para predecir la idoneidad de la zona basándose en datos reales del rubro del negocio, sin inflar expectativas.
  * **Contratos Transparentes**: Resumen y vista previa del acuerdo de alquiler antes de confirmar cualquier compromiso económico.

* **SamyGo**:
  * **Políticas Anti-Overbooking**: Actualización inmediata para evitar dobles reservas y cobros indebidos a los viajeros.
  * **Información Realista de Instalaciones**: Galería de imágenes en alta definición y especificación exacta de servicios incluidos (Wi-Fi, agua caliente, TV) sin falsas promesas.

---