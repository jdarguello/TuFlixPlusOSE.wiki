El módulo de _Usuarios_ contiene la lógica que permite la autenticación de usurios de cualquier índole, bien sea de tipo administrador o cliente.

```
└─── Usuarios
|       |    __init__.py
|       |    admin.py
|       |    apps.py
|       |    models.py
|       |    tests.py
|       |    urls.py
|       |    views.py
```

## 1. User model

Django cuenta, por defecto, con un módulo de registro de usuarios, a través de la librería `django.contrib.auth`, mediante la clase `get_user_model` con la que es posible guardar y registrar nuevos usuarios; bien sea de tipo administrador o cliente. Por esta razón, el módulo de usuarios  La clase `get_user_model` es la clave para acceder a la información de todos los usuarios de la aplicación web, además de permitir el registro.

En los subcapítulos posteriores, puedes utilizar el `shell` de django para realizar pruebas con el modelo de usuario base. Recuerda que para acceder al `shell`, sólo debes escribir en consola, en la dirección del proyecto Django:


>    `$python manage.py shell`


En la primera línea, debes importar la librería de la siguiente forma:


>    `[1] from django.contrib.auth import get_user_model`

>    `[2] user = get_user_model()`

### 1.1. Obtener usuario específico

Supongamos que tienes dos usuarios registrados: __juand__ y __yesik__. Para obtener la información de un usuario particular, puedes utilizar el siguiente comando:

>    `[3] yesik = user.objects.get(username="yesik")`

En este punto, tendrás el objeto de usuario `yesik`, a la c