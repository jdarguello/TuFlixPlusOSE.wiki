El módulo de _Usuarios_ contiene la lógica que permite la autenticación de usurios de cualquier índole, bien sea de tipo administrador o cliente.

```
└─── Usuarios
|       |    __init__.py
|       |    admin.py
|       |    apps.py
|       |    models.py
|       |    permissions.py
|       |    serializers.py
|       |    tests.py
|       |    urls.py
|       |    views.py
```

## 1. Configuración inicial

Al crearse una nueva aplicación, lo primero que debes hacer es registrarla en `settings.py`, en la sección `INSTALLED_APPS`. Para este caso sería:

```
INSTALLED_APPS = [
    ...,
    'Usuarios'
]
```

Como trabajaremos con API's, si no tenemos registrado `rest_framework` en esta sección, también deberíamos hacerlo:

```
INSTALLED_APPS = [
    ...,
    'rest_framework',
    'rest_framework.authtoken'
]
```

## 2. models.py

Existen dos formas de trabajar con un módulo de usuarios: creando usuarios _personalizados_ o mediante el módulo de usuarios por defecto de django.

### 2.1. Usuario personalizado

#### 2.1.1. Clases de usuario

Puedes crear usuarios personalizados a tu gusto, en donde se especifique diferente tipo de información de interés. Para ello, es necesario utilizar las clases `AbstractBaseUser` y `PermissionsMixin`, provenientes de `django.contrib.auth.models`. Un ejemplo del modelo de usuario personalizado se muestra a continuación:

```
from django.db import models
from django.contrib.auth.models import AbstractBaseUser
from django.contrib.auth.models import PermissionsMixin

class PerfilUsuario(AbstractBaseUser, PermissionsMixin):
    #Genera tabla SQL de los usuarios en el sistema
    email = models.EmailField(max_length=255, unique=True)
    name = models.CharField(max_length=255)
    is_active=models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

    objects = ManagerUsuario()

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["name"]

    def getNombre(self):
        return self.name

    def __str__(self):
        return self.email
```

Para controlar las acciones que los objetos de tipo usuario, es necesario crear un _manager_ de usuarios. Un ejemplo de clase `ManagerUsuario` se puede apreciar a continuación:

```
from django.contrib.auth.models import BaseUserManager

class ManagerUsuario(BaseUserManager):
    """
        Manager de perfiles de usuario -> Permite manipular, a través de funciones, los objetos creados
                                          con la clase 'PerfilUsuario'
    """
    def create_user(self, email, name, password=None):
        #Creación de nuevos usuarios
        if not email:
            raise ValueError("Debes especificar un email")
        email = self.normalize_email(email)
        user = self.model(email=email, name=name)

        user.set_password(password)
        user.save(using=self._db)

        return user
    
    def create_superuser(self, email, name, password):
        user = self.create_user(email, name, password)

        user.is_superuser = True
        user.is_staff = True
        user.save(using=self._db)

        return user
```

Estas dos clases deben estar contenidas en `models.py`.

#### 2.1.2. Configuración `settings.py`

Para hacer efectiva la nueva metodología de usuario personalizado, debes escribir la siguiente línea de código dentro de `settings.py`:

```
AUTH_USER_MODEL = 'Usuarios.PerfilUsuario'
```

#### 2.1.3. Migraciones

Para efectuar los cambios en base de datos, es necesario crear las migraciones a través de los comandos: `python manage.py makemigrations` y `python manage.py migrate`.

### 2.2. Usuario django por defecto

Django cuenta, por defecto, con un módulo de registro de usuarios, a través de la librería `django.contrib.auth`, mediante la clase `get_user_model` con la que es posible guardar y registrar nuevos usuarios; bien sea de tipo administrador o cliente. Por esta razón, el módulo de usuarios __no requiere__ de emplear el archivo _models.py_. La clase `get_user_model` es la clave para acceder a la información de todos los usuarios de la aplicación web, además de permitir el registro.

En los subcapítulos posteriores, puedes utilizar el `shell` de django para realizar pruebas con el modelo de usuario base. Recuerda que para acceder al `shell`, sólo debes escribir en consola, en la dirección del proyecto Django:


>    `$python manage.py shell`


En la primera línea, debes importar la librería de la siguiente forma:


>    `[1] from django.contrib.auth import get_user_model`

>    `[2] user = get_user_model()`

#### 2.2.1. Obtener usuario específico

Supongamos que tienes dos usuarios registrados: __juand__ y __yesik__. Para obtener la información de un usuario particular, puedes utilizar el siguiente comando:

>    `[3] yesik = user.objects.get(username="yesik")`

En este punto, tendrás el objeto de usuario `yesik` a la que podrás utilizar y emplear los diferentes métodos y atributos existentes de la clase `User`. Toda la documentación pertinente la encontrarás en el [siguiente enlace](https://docs.djangoproject.com/en/3.2/ref/contrib/auth/).

Entre las acciones más relevantes que puedes aplicar, se destacan: cambiar la contraseña de un usuario, a través del método `set_password(nueva_contra)`; chequear si la contraseña escrita es correcta, a través de `check_password(contra)`; definir, o conocer, si el usuario se encuentra autenticado, a través del atributo `is_authenticated`; o, finalmente, si el usuario es de tipo administrador o cliente, mediante `is_superuser`.

Si, por ejemplo, deseas cambiar la contraseña de un usuario, para este caso de ejemplo, de __yesik__, puedes emplear el comando:

>    `[4] yesik.set_password("nuevaContra123")`

Y guardas los cambios con: 

>    `[5] yesik.save()`

#### 2.2.2. Crear un nuevo usuario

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


## 3. serializers.py

Para el desarrollo de la conexión mediante API's, en este archivo facilitaremos la conversión de diccionarios Python a archivos JSON y viceversa. Para ello, emplearemos la clase `ModelSerializer`, de la librería `rest_framework.serializers`. El serializador que construiremos depende de si se usará el modelo usuario de django _por defecto_ o si se trata de un modelo _personalizado_.

Independientemente del que se haya escogido, importamos la clase de la siguiente forma:

```
from rest_framework.serializers import ModelSerializer
```

### 3.1. Modelo usuario _por defecto_

Si empleamos el modelo usuario por defecto de django, entonces el serializador podría tomar la siguiente forma:

```
from django.contrib.auth import get_user_model

PerfilUsuario = get_user_model()

class SerializerPerfilUsuario(ModelSerializer):
    class Meta:
        model = PerfilUsuario
        fields = "__all__"
        extra_kwargs = {
            'password': {
                'write_only': True, 
                'style': {'input_type': 'password'}
            }
        }

    def create(self, validated_data):
        #Crea y retorna nuevo usuario
        user = PerfilUsuario.objects.create_user(
            email=validated_data["email"],
            name = validated_data["name"],
            password = validated_data["password"]
        )

    def update(self, instance, validated_data):
        #Actualiza cuenta de usuario
        if 'password' in validated_data:
            #Actualiza contraseña
            instance.set_password(validated_data.pop("password"))
        return super().update(instance, validated_data)

```

### 3.2. Modelo de usuario _personalizado_

Si se creó una clase de usuario personalizado en `models.py`, entonces el serializador se podría crear de la siguiente forma:

```
from Usuarios.models import PerfilUsuario

class SerializerPerfilUsuario(ModelSerializer):
    class Meta:
        model = PerfilUsuario
        fields = "__all__"
        extra_kwargs = {
            'password': {
                'write_only': True, 
                'style': {'input_type': 'password'}
            }
        }

    def create(self, validated_data):
        #Crea y retorna nuevo usuario
        user = PerfilUsuario.objects.create_user(
            email=validated_data["email"],
            name = validated_data["name"],
            password = validated_data["password"]
        )

    def update(self, instance, validated_data):
        #Actualiza cuenta de usuario
        if 'password' in validated_data:
            #Actualiza contraseña
            instance.set_password(validated_data.pop("password"))
        return super().update(instance, validated_data)
```


## 4. views.py

Para la comunicación con frontend usaremos `rest_framework` para la creación de las API's. Para ello, se usarán las clases `APIView` y `Response` de `rest_framework.viewsets` y `rest_framework.response`, respectivamente. `ModelViewSet` permite un mayor control de la lógica a través de métodos GET y POST, principalmente.

```
from django.http.response import HttpResponse
from rest_framework.viewsets import ModelViewSet
from rest_framework.response import Response
from rest_framework import authentication, permissions

from Usuarios.serializers import SerializerPerfilUsuario
from Usuarios.models import PerfilUsuario
from Usuarios.permissions import ActualizarPerfil


class Usuarios(ModelViewSet):
    serializer_class = SerializerPerfilUsuario
    authentication_classes = [authentication.TokenAuthentication]
    #permission_classes = [permissions.IsAdminUser]
    permission_classes = [ActualizarPerfil]
    queryset = PerfilUsuario.objects.all()
```

## 5. urls.py

Finalmente, para observar la funcionalidad de los usuarios, modificaremos los `urls.py` de la siguiente forma:

```
from django.urls import path, include
from Usuarios.views import *

#routers
from rest_framework.routers import DefaultRouter
router = DefaultRouter()
router.register('lista', Usuarios)



urlpatterns = [
    path('', include(router.urls))
]
```