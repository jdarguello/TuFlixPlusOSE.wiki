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

Django cuenta, por defecto, con un módulo de registro de usuarios, a través de la librería `django.contrib.auth`, mediante la clase `get_user_model` con la que es posible guardar y registrar nuevos usuarios; bien sea de tipo administrador o cliente. La clase `get_user_model` es la clave para acceder a la información de todos los usuarios de la aplicación web, además de permitir el registro.

En los subcapítulos posteriores, puedes utilizar el `shell` de django para realizar pruebas con el modelo de usuario base.

### 1.1. Obtener información de un usuario específico

Para