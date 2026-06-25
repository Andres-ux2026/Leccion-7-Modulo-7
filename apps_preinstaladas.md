# Actividad: Aplicaciones Preinstaladas en Django

## 1. ¿Qué son las aplicaciones preinstaladas?

*  Una aplicación "preinstalada" en Django es un módulo o paquete de software que viene integrado por defecto con el framework al momento de crear un nuevo proyecto. Estas aplicaciones proporcionan funcionalidades comunes y esenciales (como autenticación, administración y manejo de sesiones) para que no tengas que programarlas desde cero.


* **¿Dónde se declaran y activan?:** Se declaran y activan en el archivo de configuración principal del proyecto, específicamente en **`settings.py`**, dentro de la lista llamada `INSTALLED_APPS`.

---

  Bloque `INSTALLED_APPS` y explicación

A continuación se detalla el bloque estándar de aplicaciones preinstaladas y la función que cumple cada una de ellas en el ecosistema de Django:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

* **`django.contrib.admin`** Es el famoso "panel de administración" automático de Django. Proporciona una interfaz web visual lista para usar que permite a los superusuarios y administradores crear, leer, actualizar y borrar registros de la base de datos sin necesidad de programar vistas adicionales.

* **`django.contrib.auth`** Es el sistema central de autenticación de Django. Se encarga de gestionar los usuarios, los grupos de usuarios, los permisos de acceso y el manejo de contraseñas de forma segura.

* **`django.contrib.contenttypes`** Es un framework genérico de alto nivel que permite a Django interactuar de forma genérica con los modelos de tu aplicación. Sirve para rastrear todos los modelos instalados en tu proyecto y permite crear relaciones polimórficas (unir un modelo con cualquier otro modelo del sistema).

* **`django.contrib.sessions`** Habilita el soporte para sesiones basadas en el servidor. Permite almacenar datos específicos de un usuario de forma persistente mientras navega por el sitio web (por ejemplo, mantener al usuario conectado o recordar los artículos de un carrito de compras).

* **`django.contrib.messages`** Es el framework de mensajería de Django. Permite almacenar mensajes temporales (notificaciones) en una cookie o sesión y mostrárselos al usuario en la siguiente página que cargue (por ejemplo, mensajes de éxito como "Registro guardado correctamente" o alertas de error).

* **`django.contrib.staticfiles`** Es la herramienta encargada de gestionar y recolectar los archivos estáticos del proyecto, tales como archivos CSS, JavaScript e imágenes de diseño. Facilita su organización tanto en el entorno de desarrollo como en el despliegue a producción.

## 2. Interacción con modelos preinstalados

    .Desde el shell de Django (python manage.py shell),    importa y explora algunos modelos de las
    aplicaciones preinstaladas:

    Crea un usuario con User.objects.create_user()
    • Asigna el usuario a un grupo
    • Consulta las sesiones activas con Session.objects.all()!

    ![alt text](img.png)

