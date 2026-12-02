# E-commerce Licorería Sanricks

Sistema de comercio electrónico desarrollado para **Licorería Sanricks**, utilizando Python y Django para la gestión de la tienda, los productos, el inventario y el proceso de compra. Incorpora una interfaz web dinámica y una integración con la API de Mercado Pago para gestionar el flujo de pagos electrónicos.

## Descripción del proyecto

El proyecto consiste en una plataforma de comercio electrónico que permite a los clientes explorar un catálogo de productos, consultar sus características, gestionar un carrito de compras y realizar el proceso de compra mediante una integración con Mercado Pago.

El sistema cuenta con un panel de administración desarrollado con Django, desde donde se pueden gestionar productos, categorías y marcas, facilitando la administración del catálogo de la tienda.

## Consideraciones para la puesta en marcha

- **Migración de datos:** Para trasladar el proyecto a un entorno de producción, será necesario ejecutar los scripts incluidos que permitan migrar los datos existentes, incluyendo productos, categorías, marcas, imágenes, precios, stock y demás información asociada.
- **Migración de imágenes:** Se deberánejecutar los scripts o procesos incluidos para trasladar las imágenes de los productos y actualizar correctamente sus respectivas rutas o referencias en la base de datos.
- **Mercado Pago:** La integración y las credenciales de la API de Mercado Pago que este proyecto contenga no son funcionales para realizar pagos reales o de prueba. El usuario deberá configurar sus propias credenciales y probar la integración utilizando una cuenta de prueba de Mercado Pago antes de cualquier implementación.
- **Validación:** Se recomienda verificar el funcionamiento de las operaciones principales, especialmente el catálogo, la gestión de inventario y el proceso de pagos, antes de desplegar el sistema en producción.

## Funcionalidades principales

- **Catálogo de productos:** visualización de productos con fotografías, precios y descripciones.
- **Filtrado de productos:** búsqueda y filtrado por categorías y marcas.
- **Detalle de productos:** información individual y visualización de productos relacionados.
- **Carrito de compras:** incorporación, eliminación y actualización de cantidades de productos.
- **Gestión de inventario:** control de existencias y disponibilidad de productos.
- **Proceso de compra:** registro de información de entrega y confirmación.
- **Integración de pagos:** generación de preferencias de pago y redirección a Mercado Pago.
- **Panel administrativo:** gestión de productos, categorías, marcas y contenido de la tienda.
- **Gestión de imágenes:** almacenamiento y visualización de fotografías de productos.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje de programación del backend |
| Django | Framework de desarrollo web |
| SQLite | Gestión de base de datos |
| HTML5 | Estructura de las páginas web |
| CSS3 | Diseño y presentación de la interfaz |
| Bootstrap | Componentes y diseño adaptable |
| JavaScript | Interactividad del sistema |
| AJAX | Comunicación asíncrona con el servidor |
| Mercado Pago API | Integración del flujo de pagos |

## Arquitectura del proyecto

El sistema utiliza una arquitectura web basada en Django, integrando la lógica del servidor, la gestión de datos y las interfaces del cliente mediante plantillas HTML.

\`\`\`text
ecommerce-licoreria-sanricks/
│
├── sanricks/
│   │
│   ├── app_sanricks/
│   │   ├── migrations/
│   │   ├── templates/
│   │   │   └── app_sanricks/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── forms.py
│   │   └── admin.py
│   │
│   ├── sanricks/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │   └── asgi.py
│   │
│   ├── media/
│   │   └── productos/
│   │
│   ├── static/
│   │   └── img/
│   │
│   ├── manage.py
│   └── hola_mundo.sqlite3
│
└── README.md
\`\`\`

*Nota: la base de datos SQLite se genera localmente al ejecutar las migraciones y no es necesario incluirla en el repositorio.*

## Base de datos

El proyecto utiliza **SQLite** como sistema de gestión de base de datos en el entorno de desarrollo.

La base de datos almacena la información relacionada con los productos, categorías, marcas, carritos de compra y entregas.

SQLite permite ejecutar el proyecto sin instalar ni configurar un servidor de base de datos independiente.

## Integración con Mercado Pago

El sistema incorpora la API de Mercado Pago para implementar el flujo de pagos electrónicos.

La integración contempla:

- Generación de preferencias de pago a partir de los productos del carrito.
- Configuración de información del comprador.
- Redirección hacia Mercado Pago.
- URLs de retorno para los estados de pago exitoso, fallido y pendiente.

Las credenciales y los tokens de acceso deben configurarse mediante variables de entorno y mantenerse fuera del repositorio.

## Instalación y ejecución

### Requisitos previos

- Python 3.12.
- pip.
- Git.
- Credenciales de Mercado Pago para habilitar la integración de pagos.

### 1. Clonar el repositorio

\`\`\`bash
git clone https://github.com/andy-hernandez-dev/ecommerce-licoreria-sanricks.git
\`\`\`

### 2. Acceder al proyecto Django

\`\`\`bash
cd ecommerce-licoreria-sanricks/sanricks
\`\`\`

### 3. Crear un entorno virtual

\`\`\`bash
python -m venv venv
\`\`\`

Activar el entorno virtual en Windows:

\`\`\`powershell
.\venv\Scripts\Activate.ps1
\`\`\`

### 4. Instalar las dependencias

\`\`\`bash
python -m pip install Django==5.1.1 mercadopago Pillow
\`\`\`

### 5. Configurar las variables de entorno

En PowerShell, configurar las credenciales necesarias:

\`\`\`powershell
$env:DJANGO_SECRET_KEY="tu_clave_secreta"
$env:MERCADOPAGO_ACCESS_TOKEN="tu_access_token"
$env:EMAIL_HOST_PASSWORD="tu_contraseña_de_aplicacion"
\`\`\`

La configuración de correo electrónico es necesaria para las funcionalidades que utilizan el servicio SMTP.

### 6. Crear las tablas de la base de datos

\`\`\`bash
python manage.py migrate
\`\`\`

### 7. Crear un usuario administrador

\`\`\`bash
python manage.py createsuperuser
\`\`\`

### 8. Iniciar el servidor

\`\`\`bash
python manage.py runserver
\`\`\`

El sistema estará disponible en:

http://127.0.0.1:8000/

### Panel de administración

El panel administrativo de Django se encuentra disponible en:

http://127.0.0.1:8000/admin/

Desde allí se pueden administrar los productos, categorías y marcas de la tienda.

## Autor

**Andy Hernández**

Ingeniero en Informática titulado de INACAP.

GitHub: [andy-hernandez-dev](https://github.com/andy-hernandez-dev)

---

Desarrollado como proyecto de comercio electrónico, aplicando tecnologías de desarrollo web, gestión de bases de datos e integración de servicios externos de pago.
