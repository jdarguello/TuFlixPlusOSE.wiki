<div align="center">
    <h1>Módulos de TúFlix+</h1>
</div>

En el presente wiki encontrarás información de resumen de la forma en cómo funcionan los módulos de este proyecto. Recuerda que el directorio del proyecto, en donde se localizan los diferentes módulos, los puedes apreciar a continuación:

```
TuFlixPlusOSE
│   README.md
│   LICENSE    
│
└───TuFlix
│   |    manage.py
|   └─── TuFlix
|   |       |    __init__.py
|   |       |    asgi.py
|   |       |    settings.py
|   |       |    urls.py
|   |       |    wsgi.py
|   └─── Usuarios
|   |       |    __init__.py
|   |       |    admin.py
|   |       |    apps.py
|   |       |    models.py
|   |       |    tests.py
|   |       |    urls.py
|   |       |    views.py
```

Cada módulo contiene, como mínimo, una serie de archivos Python por defecto, entre ellos se destacan: `models.py`, `views.py`, `urls.py`, `admin.py`, `apps.py` y `tests.py`. En la presente sección, se brindará una descripción general sobre cada archivo.

## 1. models.py

Se trata del CRUD del proyecto Django. Desarrolla la comunicación con la base de datos mediante la librería base `django.db`, a través de la clase `models`. Sopota los principales sistemas de gestión de bases de datos relacionales, entre ellos: PostgreSQL, MySQL, MariaDB y SQLite. La información detallada de cómo funciona la podrás encontrar en [este enlace](https://docs.djangoproject.com/en/3.2/topics/db/models/).

Para entender la forma en cómo funciona, se realizará la explicación con base en un ejemplo _musical_:

```
from django.db import models

class Musico(models.Model):
    nombre = models.CharField(max_length=100)
    apellido = models.CharField(max_length=100)
    nombreArtistico = models.CharField(max_length=100)

    def __str__(self):
        #Permite identificar el objeto 'Musico' mediante el nombre artistico
        return self.nombreArtistico
```

La clase `Musico` permite crear objetos que contengan la información básica de artistas mediante diversos atributos: `nombre`, `apellido` y `nombreArtistico`. Conceptos generales de la clase:

* `models.Model` es la clase padre que permite crear tablas SQL de manera automática a través de los comandos `python manage.py makemigrations` y `python manage.py migrate`.

* `models.CharField()` método que permite almacenar valores de texto.

* `__str__` se trata de un método personalizado que permite identificar objetos a través de una _palabra clave_.


## 2. views.py

Contiene la lógica