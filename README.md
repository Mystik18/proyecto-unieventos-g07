# UniEventos G07 — Sistema de Gestión y Asistencia a Eventos Universitarios

Plataforma web institucional desarrollada por el Grupo G07 para centralizar, organizar, difundir, auditar y reportar los eventos académicos, culturales, tecnológicos y deportivos dentro de la comunidad universitaria.


## Descripción General

**UniEventos G07** resuelve la dispersión de convocatorias universitarias, el control de aforos en auditorios y la trazabilidad de asistencia estudiantil. Esta entrega corresponde al prototipo funcional del **Primer Parcial** (arquitectura Frontend multi-página responsiva preparada para su integración con PHP y bases de datos relacionales en el Segundo Parcial).

---

##  Módulos del Sistema y Sus Funciones

El sistema está estructurado en **6 módulos funcionales integrados**:

### 1. Portal Público e Inicio (Visitante)
* **Archivo:** `index.html` | **Actor:** Visitante (Público general)
* Presentación institucional mediante una *Landing Page* limpia y responsiva.
* Visualización de cartelera pública con eventos destacados (fecha, hora, lugar y categoría).
* Consulta de estadísticas generales de participación universitaria.
* Redirección guiada hacia el registro de estudiantes o inicio de sesión (bloqueando inscripciones directas sin cuenta).

### 2. Autenticación y Gestión de Cuentas
* **Archivos:** `pages/auth/login.html`, `pages/auth/registro-usuario.html`, `pages/admin/usuarios-admin.html`
* **Inicio de sesión unificado (`login.html`):** Selector de rol activo (*Estudiante*, *Profesor*, *Administrador*) que almacena la sesión simulada en `localStorage`.
* **Registro estudiantil (`registro-usuario.html`):** Formulario exclusivo para estudiantes con captura de matrícula, carrera y correo institucional.
* **Gestión de personal (`usuarios-admin.html`):** Módulo exclusivo del **Administrador** para crear, editar, activar/desactivar o eliminar cuentas de Profesores.

### 3. Panel de Control Ejecutivo (Dashboard)
* **Archivo:** `pages/admin/dashboard.html` | **Actores:** Profesor y Administrador
* Visualización de indicadores KPI (eventos activos, estudiantes inscritos, porcentaje de asistencia y avisos publicados).
* Accesos rápidos a las tareas operativas frecuentes (crear evento, pasar asistencia, consultar reportes, publicar comunicado).
* Adaptación dinámica de la barra de navegación según el rol activo (oculta el módulo *Usuarios* cuando ingresa un Profesor).

### 4. Gestión de Eventos (CRUD Completo)
* **Archivos:** `pages/eventos/eventos-lista.html`, `evento-crear.html`, `evento-editar.html`, `evento-detalle.html`
* **Crear Evento:** Registro de título, categoría (*Académico*, *Cultural*, *Deportivo*, *Tecnológico*), descripción, fecha, horarios, auditorio y cupo máximo.
* **Listar y Filtrar:** Búsqueda por título/lugar y filtrado por categoría, diferenciando visualmente entre *"Organizado por ti"* y *"Otro Profesor"*.
* **Editar Evento:** Actualización de horarios, ubicación, capacidad o estado (*Activo*, *Cupos llenos*, *Finalizado*). El Profesor solo edita los suyos.
* **Detalle del Evento:** Ficha técnica con métricas de ocupación estudiantil y acceso directo al listado de inscritos.

### 5. Inscripciones y Portal del Estudiante
* **Archivos:** `pages/inscripciones/portal-estudiante.html`, `inscripcion-form.html`, `mis-inscripciones.html`, `participantes-admin.html`
* **Cartelera Estudiantil:** Exploración exclusiva para estudiantes de eventos con cupos disponibles.
* **Formulario de Inscripción:** Validación de cédula/matrícula, semestre, carrera, observaciones y aceptación de normas universitarias.
* **Mis Inscripciones:** Historial personal de eventos inscritos con opción para cancelar el cupo y liberar espacio.
* **Participantes (Vista Admin/Profesor):** Listado tabular para auditar los estudiantes registrados en cada evento.

### 6. Control de Asistencia, Reportes y Difusión de Avisos
* **Archivos:** `pages/asistencia/asistencia-registro.html`, `pages/asistencia/asistencia-reporte.html`, `pages/admin/difusion-avisos.html`, `pages/inscripciones/avisos-estudiante.html`
* **Registro de Asistencia en Sala (`asistencia-registro.html`):** Selección de evento y marcación individual de estado (*Presente* / *Ausente*) de los estudiantes inscritos.
* **Reporte de Asistencia (`asistencia-reporte.html`):** Consolidado estadístico por evento con métricas de total de inscritos, asistentes confirmados, inasistencias, porcentaje de efectividad y opciones de exportación/impresión.
* **Boletín y Difusión (`difusion-avisos.html`):** Creación, edición, lectura y eliminación de comunicados oficiales, convocatorias y alertas urgentes (restringido por autoría para Profesores).
* **Comunicados Estudiantiles (`avisos-estudiante.html`):** Vista de solo lectura para que los estudiantes reciban notificaciones de cambios de horario o ampliación de cupos.

---

## 👥 Matriz de Permisos por Rol

| Funcionalidad / Módulo | Visitante | Estudiante | Profesor (Organizador) | Administrador |
| :--- | :---: | :---: | :---: | :---: |
| **Ver cartelera pública (`index.html`)** | ✅ Solo lectura | ✅ | ✅ | ✅ |
| **Registrarse como estudiante** | ✅ | — | — | — |
| **Inscribirse y cancelar inscripción** | ❌ | ✅ Exclusivo | ❌ | ❌ |
| **Crear nuevos eventos** | ❌ | ❌ | ✅ | ✅ |
| **Editar / Eliminar eventos** | ❌ | ❌ | ⚠️ Solo propios | ✅ Todos |
| **Tomar asistencia y ver reportes** | ❌ | ❌ | ⚠️ Solo propios | ✅ Todos |
| **Publicar / Editar / Eliminar avisos** | ❌ | 👁️ Solo lectura | ⚠️ Solo propios | ✅ Todos |
| **Gestionar cuentas de Profesores** | ❌ | ❌ | ❌ | ✅ Exclusivo |

---

## Estructura del Proyecto

```text
proyecto-unieventos-g07/
├── index.html                                  # Landing page pública (Visitante)
├── README.md                                   # Documentación del repositorio
├── assets/
│   └── css/
│       └── styles.css                      #Estilos institucionales y reglas de visibilidad por rol
└── pages/
    ├── auth/
    │   ├── login.html                          # Inicio de sesión con selector de rol simulado
    │   └── registro-usuario.html               # Registro exclusivo para estudiantes
    ├── admin/
    │   ├── dashboard.html                      # Panel principal con KPIs (Profesor / Admin)
    │   ├── difusion-avisos.html                # CRUD de boletines y comunicados oficiales
    │   └── usuarios-admin.html                 # Gestión y creación de profesores (Solo Admin)
    ├── eventos/
    │   ├── eventos-lista.html                  # Catálogo administrativo y filtros de eventos
    │   ├── evento-crear.html                   # Formulario de creación de eventos
    │   ├── evento-editar.html                  # Formulario de edición de eventos
    │   └── evento-detalle.html                 # Ficha técnica y ocupación del evento
    ├── inscripciones/
    │   ├── portal-estudiante.html              # Cartelera interactiva del estudiante
    │   ├── inscripcion-form.html               # Formulario de inscripción estudiantil
    │   ├── mis-inscripciones.html              # Historial y cancelación de inscripciones
    │   ├── avisos-estudiante.html              # Lectura de comunicados para estudiantes
    │   └── participantes-admin.html            # Listado administrativo de inscritos por evento
    └── asistencia/
        ├── asistencia-registro.html            # Control de asistencia (Presente / Ausente)
        └── asistencia-reporte.html             # Reportes estadísticos de asistencia por evento
