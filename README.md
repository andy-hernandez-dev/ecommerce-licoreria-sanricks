# E-commerce Licorería Sanricks

Sistema de comercio electrónico desarrollado para **Licorería Sanricks**, con una arquitectura separada entre el backend y el sistema del cliente. El proyecto utiliza Django y Python para la lógica del servidor, MySQL para la gestión de datos e integra la API de Mercado Pago para el procesamiento de pagos.

## Descripción del proyecto

El objetivo del proyecto es implementar una plataforma de comercio electrónico que permita ofrecer productos de una licorería mediante una interfaz web para clientes, con un backend encargado de gestionar la lógica y la comunicación con los servicios necesarios para el funcionamiento de la tienda.

El desarrollo contempla dos componentes principales:

- **Backend:** aplicación desarrollada con Python y Django, conectada a una base de datos MySQL e integrada con la API de Mercado Pago.
- **Sistema del cliente:** interfaz web desarrollada con HTML, CSS, Bootstrap y AJAX.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje de programación del backend |
| Django | Framework de desarrollo web |
| MySQL | Sistema de gestión de bases de datos |
| HTML5 | Estructura de la interfaz web |
| CSS3 | Estilos y presentación |
| Bootstrap | Diseño y componentes de interfaz |
| JavaScript / AJAX | Interactividad y comunicación asíncrona |
| Mercado Pago API | Integración de pagos |

## Arquitectura del proyecto

El repositorio contiene los dos componentes que conforman el sistema:

```text
ecommerce-licoreria-sanricks/
│
├── backend/
│   └── Aplicación Django
│       ├── manage.py
│       ├── aplicaciones/
│       ├── configuración/
│       └── ...
│
├── cliente/
│   └── Sistema web del cliente
│       ├── HTML
│       ├── CSS
│       ├── JavaScript
│       └── recursos gráficos
│
├── .gitignore
└── README.md
```

*Nota: la estructura es representativa. Los nombres de las carpetas y archivos deben coincidir con los que finalmente tenga el repositorio.*

## Integración con Mercado Pago

El proyecto incorpora la API de Mercado Pago para integrar funcionalidades relacionadas con el procesamiento de pagos electrónicos.

Las credenciales y los tokens de acceso deben mantenerse protegidos y fuera del repositorio público.

## Instalación y ejecución

### Requisitos previos

- Python 3.
- pip.
- MySQL Server.
- Git.

### 1. Clonar el repositorio

```bash
git clone https://github.com/andy-hernandez-dev/ecommerce-licoreria-sanricks.git
```

### 2. Acceder al backend

```bash
cd ecommerce-licoreria-sanricks/backend
```

### 3. Crear un entorno virtual

```bash
python -m venv venv
```

Activarlo en Windows:

```bash
venv\Scripts\activate
```

### 4. Instalar dependencias

Si el backend incluye un archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 5. Configurar la base de datos

Crear la base de datos MySQL y configurar los parámetros de conexión correspondientes en los ajustes del proyecto Django.

También deben configurarse las credenciales necesarias para la integración con Mercado Pago.

**Importante:** no publicar contraseñas, claves privadas ni tokens de acceso.

### 6. Ejecutar migraciones

```bash
python manage.py migrate
```

### 7. Iniciar el servidor Django

```bash
python manage.py runserver
```

La ejecución del sistema del cliente dependerá de su estructura y de la configuración de comunicación con el backend.

## Autor

**Andy Hernández**

Ingeniero en Informática titulado de INACAP.

GitHub: [andy-hernandez-dev](https://github.com/andy-hernandez-dev)

---

Desarrollado como proyecto de comercio electrónico utilizando tecnologías de desarrollo web, bases de datos e integración de servicios de pago.
