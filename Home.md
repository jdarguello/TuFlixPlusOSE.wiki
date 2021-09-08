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

Se trata del CRUD del proyecto Django. Desarrolla la comunicación con la base de datos a través de la librería base `django.db`, a través de la clase `models`. Sopota los principales sistemas de gestión de bases de datos relacionales, entre ellos: PostgreSQL, MySQL, MariaDB y SQLite. La información detallada de cómo funciona la podrás encontrar en [este enlace](https://docs.djangoproject.com/en/3.2/topics/db/models/).

## 2. views.py

Contiene la lógica