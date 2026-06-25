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
    ![Internet](https://picsum.photos/200)


## 3. Acceso desde el Admin


  ![alt text](<img 2.png>)


# 4. Reflexión final

### ¿Cuál de estas aplicaciones crees que es más importante para el desarrollo de una aplicación real y por qué?

Aunque todas son piezas interconectadas, **`django.contrib.auth`** (junto con `django.contrib.sessions`) es probablemente la más crucial para una aplicación del mundo real.

* **¿Por qué?** Prácticamente cualquier aplicación web moderna requiere distinguir entre usuarios, proteger la información y gestionar permisos (quién puede ver, editar o borrar qué). Desarrollar un sistema de autenticación desde cero que sea verdaderamente seguro (con cifrado de contraseñas, protección contra ataques de fuerza bruta y gestión de sesiones) es sumamente complejo y propenso a fallos de seguridad. Que Django lo resuelva de forma nativa y robusta ahorra cientos de horas de trabajo y previene vulnerabilidades críticas.

---

### ¿Qué te llamó la atención al explorar el sistema de administración de Django?

Lo que más suele llamar la atención del administrador de Django (`django.contrib.admin`) es **lo rápido que se pasa de tener solo código a tener una interfaz web completamente funcional**.

Es sorprendente que con solo registrar un modelo de base de datos en el archivo `admin.py` (literalmente una línea de código), Django construya automáticamente un panel de control profesional con:

* **Formularios dinámicos:** Permite crear, leer, actualizar y borrar (CRUD) registros con validaciones automáticas.
* **Buscadores y filtros:** Facilita la navegación y gestión de grandes volúmenes de datos de manera intuitiva.
* **Sistema de bitácora (historial):** Registra detalladamente qué usuario hizo qué cambio y en qué momento preciso.

Para proyectos reales, esto significa que el equipo de desarrollo puede entregarle un panel de gestión de contenidos al cliente o al equipo de operaciones desde el primer día, sin haber invertido tiempo extra en diseñar vistas o formularios personalizados para el backend.