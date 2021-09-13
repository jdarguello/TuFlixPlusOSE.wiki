Para la aplicación de _Servicios_, se aplicará la siguiente lógica:

* Todos los usuarios pueden ver todos los servicios pero NO acceder a ellos a menos que los haya comprado. Excepto aquellos que sean denominados gratuitos por los usuarios de tipo administrador y que estén destinados a tener publicidad en su contenido.
* Estarán listados en diferentes categorías.
* Habrá contenido restringido a menores de edad.

_Estructura:_

```
└─── Servicios
|       |    __init__.py
|       |    admin.py
|       |    apps.py
|       |    models.py
|       |    serializers.py
|       |    tests.py
|       |    urls.py
|       |    views.py
```

## 1. Configuración inicial

Para el correcto funcionamiento de la aplicación de servicios, se debe agregar a la zona de `INSTALLED_APPS` en `settings.py` de la siguiente forma:

```
INSTALLED_APPS = [
    ...,
    'Servicios'
]
```

La configuración básica de `REST_FRAMEWORK` es la siguiente; si todavía no la tienes añadida en `settings.py`, deberás hacerlo:

```
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.AllowAny',
    ],
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_jwt.authentication.JSONWebTokenAuthentication',
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.BasicAuthentication',
    ),
    'DEFAULT_PARSER_CLASSES': [
        'rest_framework.parsers.JSONParser',
    ]
}
```

## 2. models.py

En esta etapa se define la forma en cómo se almacenará la información de los servicios en base de datos. Para ello, se inicia con la categoría principal del contenido: adultos y niños.

```
from django.db import models

class Categoria(models.Model):
    nombre = models.CharField(max_length=50)

    def __str__(self):
        return self.nombre
```

En este punto, el único atributo estipulado, por ahora (puede cambiar en el futuro), será el nombre de la categoría. Si el contenido es de adultos o de niños, se subdividen las series y películas mediante géneros: comedia, suspenso, aventuras, etc.

```
class Genero(models.Model):
    categoria = models.ForeignKey(Categoria, on_delete=models.CASCADE)
    nombre = models.CharField(max_length=200)
    numVistas = models.IntegerField(default=0)
    numLikes = models.IntegerField(default=0)

    class Meta:
        ordering = ['nombre']

    def __str__(self):
        return self.nombre
    
    def like(self):
        self.numLikes += 1
        self.save()
    
    def dislike(self):
        self.numLikes -= 1
        self.save()
    
    def nuevaVista(self):
        self.numVistas += 1
        self.save()
```

La clase `Genero` presenta diversa información de interés. Además de establecer una relación con la clase `Categoria`, tiene estipulado un número de vistas y likes, con sus respectivos métodos de actualización de vistas y likes. Esta información estadística es de vital importancia para la gerencia de TúFlix debido a que permite acotar a su público objetivo. De este modo, se puede saber qué tipo de inversiones hacer, si invertir en películas o series de acción o de drama; saber a qué contenido orientar su publicidad en redes sociales, etc. 

La clase `Meta` se trata de una metaclase que permite realizar una configuración específica de la clase `Genero`. Para este caso particular, cumple el objetivo de ordenar los géneros en orden alfabético, dependiendo de su nombre.

Las series y películas tienen muchas características en común, entre ellas se destacan: tienen un nombre, pueden tener múltiples géneros, tienen datos de seguimiento como número de likes y de vistas. La diferencia principal radica en que la Serie está compuesta por capítulos. Es debido a ello que tomaremos la clase `Serie` como "molde" para la creación de la clase `Pelicula` mediante relación de herencia.

```
class Serie (models.Model):
    nombre = models.CharField(max_length=200)
    genero = models.ManyToManyField(Genero)
    numVistas = models.IntegerField(default=0)
    numLikes = models.IntegerField(default=0)

    class Meta:
        ordering = ['nombre']

    def __str__(self):
        return self.nombre
    
    def like(self):
        generos = self.genero.all() #Obtiene todos los géneros
        for genero in generos:
            genero.like()
        self.numLikes += 1
        self.save()

    def dislike(self):
        generos = self.genero.all() 
        for genero in generos:
            genero.dislike()
        self.numLikes -= 1
        self.save()
    
    def nuevaVista(self):
        generos = self.genero.all() 
        for genero in generos:
            genero.nuevaVista()
        self.numVistas += 1
        self.save()
``` 

Al igual que la clase `Genero`, la `Serie` también tiene métodos de like, dislike y nueva vista. Como una serie puede pertenecer a diferentes géneros se empleó la relación `ManyToManyField`. 

```
class Pelicula (Serie):
    duracion = models.TimeField()
    video = models.FileField()
```
Ahora, como se mencionó anteriormente, la clase `Pelicula` hereda todos los métodos y atributos de la clase `Serie`, adicionando, a su vez, dos atributos como la duración de la película y el archivo de vídeo que permitirá verla.

Sabemos que las series están compuestas por _capítulos_ que, a su vez, están contenidas en _temporadas_. Es por ello que creamos la clase `Temporada`.

```
class Temporada(models.Model):
    nombre = models.CharField(max_length=200)
    serie = models.ForeignKey(Serie, on_delete=models.CASCADE)
    numVistas = models.IntegerField(default=0)
    numLikes = models.IntegerField(default=0)

    class Meta:
        ordering = ['serie']

    def __str__(self):
        return self.serie.nombre + " - " + self.nombre

    @property
    def numEpisodios(self):
        episodios = self.episodios_set.all()
        return len(episodios)
    
    def like(self):
        self.serie.like()
        self.numLikes += 1
        self.save()

    def dislike(self):
        self.serie.dislike()
        self.numLikes -= 1
        self.save()
    
    def nuevaVista(self):
        self.serie.nuevaVista()
        self.numVistas += 1
        self.save()
```

En cuanto al contenido de la clase `Temporada`, podemos observar que el método `numEpisodios` es distinto a lo observado anteriormente debido al decorador `@property`. Este decorador se emplea para _"convertir"_ un método en un atributo. Es decir, la forma en cómo se utiliza este método será como si fuese un atributo; por ejemplo: `temp.numEpisodios` dará la información del número de episodios de la temporada `temp`.

```
class Episodio(models.Model):
    nombre = models.CharField(max_length=200)
    temporada = models.ForeignKey(Temporada, on_delete=models.CASCADE)
    duracion = models.TimeField()
    video = models.FileField()
    numVistas = models.IntegerField(default=0)
    numLikes = models.IntegerField(default=0)

    class Meta:
        ordering = ['temporada']

    def __str__(self):
        return self.temporada.serie.nombre + " - " + self.temporada.nombre + " - " + self.nombre
    
    def like(self):
        self.temporada.like()
        self.numLikes += 1
        self.save()

    def dislike(self):
        self.temporada.dislike()
        self.numLikes -= 1
        self.save()
    
    def nuevaVista(self):
        self.temporada.nuevaVista()
        self.numVistas += 1
        self.save()
```

Ahora, al igual que la película, la clase `Episodio` contiene entre sus atributos la duración del vídeo y el archivo de vídeo del capítulo de la serie.

Algo que también caracteriza una serie o película, y que brinda parte de su éxito, es el elenco del cual dispone. Con la clase `Actor`, podremos definir el elenco de una serie o película.

```
class Actor (models.Model):
    nombre = models.CharField(max_length=100)
    edad = models.IntegerField(null=True, blank=True)
    episodios = models.ManyToManyField(Episodio, blank=True)
    peliculas = models.ManyToManyField(Pelicula, blank=True)

    class Meta:
        ordering = ['nombre']

    def __str__(self):
        return self.nombre

    @property
    def numLikes(self):
        likes = 0
        for episodio in self.episodios.all():
            likes += episodio.numLikes
        for pelicula in self.peliculas.all():
            likes += pelicula.numLikes
        return likes
    
    @property
    def numVistas(self):
        numVistas = 0
        for episodio in self.episodios.all():
            numVistas += episodio.numVistas
        for pelicula in self.peliculas.all():
            numVistas += pelicula.numVistas
        return numVistas
```

Es claro que existen actores que han trabajado tanto en series como películas; es por ello que utilizamos la relación `ManyToManyField` para los atributos `series` y `peliculas` de cada actor individual. A su vez, un dato estadístico que podría ser de interés, para conocer la popularidad que da un actor a una serie o película, es el número de _likes_ y _vistas_ que aporta.

## 3. urls.py

Se incluyen las urls _locales_ de nuestra aplicación `Servicios` de la siguiente forma:

```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('servicios/api/', include('Servicios.urls'))
]

```

La dirección 'servicios/api' será la dirección global de las urls locales que se trabajarán en la aplicación `Servicios`.

## 4. Categoría

Hace explícita la subdivisión del contenido de TúFlix+. Para este caso: adultos y niños.

### 4.1. serializers.py

El serializador desarrollado se muestra a continuación:

```
from rest_framework.serializers import ModelSerializer
from Servicios.models import *

class CategoriaSerial(ModelSerializer):
    class Meta:
        model = Categoria
        fields = '__all__'
```

El `ModelSerializer` se emplea por su facilidad de serializar los modelos de la base de datos. La clase `Meta` se emplea para brindar una configuración personalizada a nuestra clase. Para este caso particular, para especificar el modelo de base de datos (`Categoria`) y los campos específicos que se desean serializar; para este caso particular, todos los campos: `'__all__'`.

### 4.2. views.py

En esta sección, se especifica la lógica de la serialización de los datos. La categoría sólo se utilizará en un contexto informativo por parte de nuestros clientes, por lo que emplearemos `authentication_classes` y `permission_classes`. En cuanto a la autenticación, se empleará el método `TokenAuthentication` para especificar que la autenticación será a través de _tokens_ (valores de texto genéricos, largos y difíciles de predecir por parte de hackers). En la sección de permisos (`permission_classes`), sólo permitirá editar las categorías si, y sólo si, el usuario está autenticado mediante token; de lo contrario, sólo podrá leer el contenido.

```
class CategoriaView(ModelViewSet):
    serializer_class = CategoriaSerial
    authentication_classes = (authentication.TokenAuthentication,)
    permission_classes = (permissions.IsAuthenticatedOrReadOnly,)
    queryset = Categoria.objects.all()
```

### 4.3. urls.py

Para poder acceder al contenido de las categorías, se especifica la ruta de la siguiente forma:

```
from django.urls import path, include
from rest_framework.routers import DefaultRouter

from Servicios.views import *

router = DefaultRouter()
router.register('categoria', CategoriaView)

urlpatterns = [
    path('basics/', include(router.urls)),
]
```

Se utilizará la clase `DefualtRouter` para la creación del objeto `router`. Este objeto cumple la función de identificar los métodos recibidos por parte de los usuarios. Es ampliamente usado en `rest_framework` a través de objetos de tipo `viewsets`. Para acceder a las categorías, la ruta global sería: `localhost:8000/servicios/api/basics/categoria`.

## 5. Género

Especifica el género del contenido de series o películas; por ejemplo: acción, comedia, tragedia, horror, etc.

### 5.1. serializers.py

En el caso de los géneros, existen atributos que se desean manejar en un contexto _privado_ debido a que se tratan de datos estadísticos internos. Por ello, se especificarán los campos del serializador que se compartirán con el frontend; para este caso: id, categoría y nombre del género.

```
from rest_framework.serializers import HyperlinkedModelSerializer

class GeneroSerial(HyperlinkedModelSerializer):
    class Meta:
        model = Genero
        fiels = ['id', 'categoria', 'nombre']
```

Se utiliza el `HyperlinkedModelSerializer` debido a la relación de tipo `ForeignKey` entre la clase `Categoria` y `Genero`, explícita en `models.py`. 

### 5.2. views.py

Se emplea el `ModelViewSet` para simplificar el proceso de obtención de datos.

```
class GeneroView(ModelViewSet):
    serializer_class = GeneroSerial
    authentication_classes = (authentication.TokenAuthentication,)
    permission_classes = (permissions.IsAuthenticatedOrReadOnly,)
    queryset = Genero.objects.all()
``` 

### 5.3. urls.py

Al igual que la categoría, se emplea el `router` para añadir la ruta de géneros de la siguiente forma:

```
router.register('genero', GeneroView)
```

