# 🔗 Odoo-External-Connect: Migration & Data Synchronization Suite

[![Licencia](https://img.shields.io/badge/License-LGPL--3-blue.svg)](https://www.gnu.org/licenses/lgpl-3.0.en.html)
[![Versiones de Odoo Soportadas](https://img.shields.io/badge/Odoo_Versions-16.0%20%7C%2017.0%20%7C%2018.0%20%7C%2019.0-green.svg)]()
[![Mi Perfil de GitHub](https://img.shields.io/badge/Developer-xavilkveg-D62976.svg)](https://github.com/xavilkveg)

---

## 💡 Propósito

**Odoo-External-Connect** es una suite de módulos diseñada para simplificar y estandarizar tareas complejas de integración, migración y sincronización de datos entre Odoo y sistemas de terceros (API REST, bases de datos legadas, servicios ERP/CRM externos).

Este repositorio centraliza herramientas y metodologías robustas para asegurar la integridad de los datos durante la transición y el mantenimiento.

## ✨ Características Principales

* **Mapeo de Datos Dinámico:** Módulos que permiten definir y gestionar reglas de mapeo de campos complejos desde la interfaz de Odoo, sin necesidad de modificar código repetidamente.
* **Scripts de Pre y Post-Migración:** Colección de utilidades para la limpieza, validación y ajuste fino de los datos antes y después de una importación masiva.
* **API Client Abstraction:** Capa para la comunicación con APIs externas, manejando la autenticación, reintentos y *rate limiting* de forma eficiente.
* **Compatibilidad Multi-Versión:** Estructura modular para asegurar el correcto funcionamiento y migración de las herramientas entre las versiones 16.0 a 19.0 de Odoo.

## 📦 Versiones Soportadas

| Versión de Odoo | Rama de GitHub | Estado |
| :------------- | :------------- | :----- |
| Odoo 19.0 | `19.0` (Default) | Estable |
| Odoo 18.0 | `18.0` | Estable | Estable
| Odoo 17.0 | `17.0` | Estable | Estable
| Odoo 16.0 | `16.0` | Estable | Estable

## 🛠️ Instalación

1.  **Clonar el Repositorio:**
    ```bash
    git clone [https://github.com/xavilkveg/Odoo-External-Connect.git](https://github.com/xavilkveg/Odoo-External-Connect.git) /ruta/a/addons
    ```
    *(**Nota:** Si deseas clonar usando una clave SSH específica, recuerda el comando personalizado que tienes guardado: `git -c core.sshCommand="ssh -i ~/.ssh/gustavo_key" clone git@github.com:LGBurgos/egp.git`)*
2.  **Configurar Odoo:** Asegúrate de que la carpeta clonada esté en el `addons_path` de tu configuración de Odoo.
3.  **Instalar Módulos:** En Odoo, activa el modo desarrollador, actualiza la lista de módulos e instala los módulos con el prefijo `external_connect_...` que necesites.
