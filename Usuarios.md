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

Existen dos formas de trabajar con un módulo de usuarios: usuarios _personalizados_ o mediante el módulo de usuarios por defecto de django.

### 1.2. Usuario django por defecto

Django cuenta, por defecto, con un módulo de registro de usuarios, a través de la librería `django.contrib.auth`, mediante la clase `get_user_model` con la que es posible guardar y registrar nuevos usuarios; bien sea de tipo administrador o cliente. Por esta razón, el módulo de usuarios __no requiere__ de emplear el archivo _models.py_. La clase `get_user_model` es la clave para acceder a la información de todos los usuarios de la aplicación web, además de permitir el registro.

En los subcapítulos posteriores, puedes utilizar el `shell` de django para realizar pruebas con el modelo de usuario base. Recuerda que para acceder al `shell`, sólo debes escribir en consola, en la dirección del proyecto Django:


>    `$python manage.py shell`


En la primera línea, debes importar la librería de la siguiente forma:


>    `[1] from django.contrib.auth import get_user_model`

>    `[2] user = get_user_model()`

#### 1.2.1. Obtener usuario específico

Supongamos que tienes dos usuarios registrados: __juand__ y __yesik__. Para obtener la información de un usuario particular, puedes utilizar el siguiente comando:

>    `[3] yesik = user.objects.get(username="yesik")`

En este punto, tendrás el objeto de usuario `yesik` a la que podrás utilizar y emplear los diferentes métodos y atributos existentes de la clase `User`. Toda la documentación pertinente la encontrarás en el [siguiente enlace](https://docs.djangoproject.com/en/3.2/ref/contrib/auth/).

Entre las acciones más relevantes que puedes aplicar, se destacan: cambiar la contraseña de un usuario, a través del método `set_password(nueva_contra)`; chequear si la contraseña escrita es correcta, a través de `check_password(contra)`; definir, o conocer, si el usuario se encuentra autenticado, a través del atributo `is_authenticated`; o, finalmente, si el usuario es de tipo administrador o cliente, mediante `is_superuser`.

Si, por ejemplo, deseas cambiar la contraseña de un usuario, para este caso de ejemplo, de __yesik__, puedes emplear el comando:

>    `[4] yesik.set_password("nuevaContra123")`

Y guardas los cambios con: 

>    `[5] yesik.save()`

#### 1.2.2. Crear un nuevo usuario

Para crear un nuevo usuario, puedes emplear el siguiente comando especificando: nombre de usuario, contraseña y correo electrónico. Por ejemplo, supongamos que quieres crear un usuario con la siguiente información:

* Usuario: yess
* Contraseña: 123
* Email: yess@hotmail.com

>    `[6] user.objects.create_user(username="yess", password="123", email="yess@hotmail.com")`

Por defecto, el usuario creado será del tipo _Cliente_, es decir: no tiene permisos de administrador para hacer registros en base de datos. Si deseas que el usuario creado sea de tipo __Administrador__, deberás emplear los siguientes pasos:

>    `[7] yess = user.objects.get(username="yess")`

>    `[8] yess.is_staff = True`

>    `[9] yess.is_superuser = True`

>    `[10] yess.save()`

