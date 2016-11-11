
***

# Proyecto en Django con Modelado para Postgres
## Requerimientos:
* Django
* Postgres 
* Y algunas librerias como son psycopf2,virtualenv
* Base de Datos a modelar de ser el caso.

## Desarrollo:
####Nota: Se debe tomanr en cuenta que debe ser creado dentro de un entorno virtual .Una vez creado el proyecto los comandos deben  ejecutarse dentro  del mismo
La base de datos debe ser creada previamente o si ya la tiene  verificar ninguna relación anterior



### 1. Vamos a crear el proyecto en Django con el siguiente comando:
django-admin.py startproject miproyecto   (creamos proyecto en DJango) 

![](https://github.com/lisbeth1/Academias/blob/master/captura%202%20proyecto%20django.png)

Vamos a ir dentro del proyecto

### 2. Ahora vamos configurar toda la base,de acuerdo a la base a datos creada anteriorme, vamos a llenar en el settings.py del proyecto creado en la parte de:
DATABASES = 
  'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  // linea  para postgres
        'NAME': 'transito_ec', / nombre base
	'USER':'lis',           / nombre usuario base
	'PASSWORD':'lkleiva',   /contraseña  base
	'HOST':'127.0.0.1',   
	'PORT':'5432',
    }  
Con ello vamos a genererar el modelo de la base de datos agregada para ello utilizamos el siguiente comando
python manage.py inspectdb > mimodelo.py
mimodelo.py sera el nombre que nosotros pongamos 

![](https://github.com/lisbeth1/Academias/blob/master/integracion%20modelo%20captura4.png)

### 3. python manage.py migrate  /migramos 
si sale todo bien saldrá lo siguiente:
![](https://github.com/lisbeth1/Academias/blob/master/captura%205%20migracion.png)

###4. python manage.py startapp colegio Vamos a crear la aplicacion:
![](https://github.com/lisbeth1/Academias/blob/master/captura%206.png)

###5. Crear el modelado de la nueva aplicación vamos a pasar lo de mimodelo.py a models.py de la aplicación sin los from lineas
![](https://github.com/lisbeth1/Academias/blob/master/captura%207.png)

### 6. Agregar la app en el settings.py  del proyecto en la parte de INSTALLED_APPS = ( ponemos nombre de nuestra aplicacion 'autos' 
![](https://github.com/lisbeth1/Academias/blob/master/captura%208.png)

### 7. python manage.py makemigrations nombreaplicacion ,vamos a crear los modelos para la aplicacion autos,si todo esta correcto saldrá lo siguiente
![](https://github.com/lisbeth1/Academias/blob/master/captura%209.png)
### 8. python manage.py migrate 
### 9. python manage.py shell (se puede hacer ya las pruebas en el shell) (opcional)

### 10. python manage.py createsuperuser,vamos a crear el usuario y contraeña para ingresar a la aplicación que hemos hecho con modelado
![](https://github.com/lisbeth1/Academias/blob/master/captura%2010.png)

### 11. python manage.py runserver   (en el navegador http://127.0.0.1:8000/admin) corremos la aplicacion y vamos a abrir el enlace
![](https://github.com/lisbeth1/Academias/blob/master/captura%2011.png)
### 12. Agregamos las clases en el admin

Vamos dentro de la aplicacion vamos a admin y copiamos los modelos:asi
from autos.models import *
admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)

Y volvemos a correr la aplicación
Para salir solamente  hacems cntrol-c

## Resultado:
![](https://github.com/lisbeth1/Academias/blob/master/captura%2012.png)

Ahora si queremos que dentro de cada base de datos aparezcan los valores ingresados solamente dbeemos realizar la función def y los datos que quieren que aprezacan:

def __unicode__ (self):
	return "%s - %s - %s"% (self.placa, self.modelo, self.idtipov.nombretipov)

![](https://github.com/lisbeth1/Academias/blob/master/caputura%2013.png)
