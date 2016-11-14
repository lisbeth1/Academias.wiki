
***
# **Ejemlo de Proyecto en Django para modelado de base de datos en Postgres con Ubuntu**
## **Requerimientos:**
* Django
* Postgres 
* Y algunas librerías como son: psycopg2,virtualenv
* Base de Datos a modelar de ser el caso.

## **Desarrollo:**
> #### Nota: Se debe tomar en cuenta que debe ser creado dentro de un entorno virtual .Una vez creado el proyecto los comandos deben  ejecutarse dentro  del mismo.La base de datos debe ser creada previamente o si ya la tiene  verificar ninguna relación anterior

>Instalaciones previas:

 * Instalar postgres
 
   `sudo apt-get install postgresql`

   `sudo apt-get install postgresql-server-dev-9.x` 

  *Instalar python

   `sudo apt-get install python-dev`

   `sudo apt-get install python-setuptools`
   
 * Instalar el entorno virtual para correr un proyecto en Django:

  `sudo easy install pip`

  `sudo pip install virtualenv`
 
 * Dentro del Entorno instalar django:

 `pip install django==1.8` .En este caso vamos a instalar  la versión  1.8

> Para crear la base de datos o consultar:

* Ingresar a Postgres 

 `sudo -i -u postgres`

* Migrar de un repositorio a otro:

`psql -U nombreusuario -W -h nombrebasededatos < base_migrar.sql;`
 
Si se quiere revisar lo se encuentra dentro de la base:

* Ingresar a una base de datos:

 `psql -U nombreusuario -W -h nombrebasededatos;`

Luego de ello salimos del psql `\q` despues para salir de postgres `exit`

### 1.- Ingresar a entorno virtual y activar en este caso entorno 1:

 `source  /home/lis/misEntornos/entorno1/bin/activate`
![](https://github.com/lisbeth1/Academias/blob/master/entorno1.png)

### 2. Vamos a crear el proyecto en Django con el siguiente comando dentro del entorno virtual:
`django-admin.py startproject miproyecto`   
![](https://github.com/lisbeth1/Academias/blob/master/django3.png)

### 3.Nos dirigimos a la carpeta donde se encuentra la aplicación  a configurar toda la base,de acuerdo a la base a datos creada anteriormente, llenaremos en el settings.py del proyecto creado en la parte de:
> DATABASES = 

>  'default': {

>        'ENGINE': 'django.db.backends.postgresql_psycopg2',  // linea  para postgres

>        'NAME': 'transito_ec', / nombre base

>	'USER':'lis',           / nombre usuario base

>	'PASSWORD':'lkleiva',   /contraseña  base

>	'HOST':'127.0.0.1',   

>	'PORT':'5432',

>    }  


### 4.- Guardamos y regresamos a consola ahi vamos a generar, el modelo de la base de datos agregada para ello utilizamos el siguiente comando:
`python manage.py inspectdb > mimodelo.py`
![](https://github.com/JessicaMinga/Academia-3.1/blob/master/inspect.png)

### 5. Aplicamos la migración de los modelos:
 `python manage.py migrate`
Si sale todo bien aparecerá lo siguiente:
![](https://github.com/lisbeth1/Academias/blob/master/captura%205%20migracion.png)

### 6.Vamos a crear la aplicación para ello utilizamos el comando:
 `python manage.py startapp nombreaplicacion`

![](https://github.com/lisbeth1/Academias/blob/master/captura%206.png)

### 7. Dentro de la nueva aplicación vamos a pasar lo de mimodelo.py a models.py de la aplicación sin los from lineas.Con el fin de tener nuestro modelado para correrlo luego dentro de la aplicación

![](https://github.com/JessicaMinga/Academia-3.1/blob/master/mimodelo.PNG)

### 8. Agregar la app en el settings.py  del proyecto en la parte de:

> INSTALLED_APPS = ( 'autos' // ponemos nombre de nuestra aplicacion 
 
![](https://github.com/lisbeth1/Academias/blob/master/captura%208.png)

### 9.- Para crear las nuevas migraciones con los cambios realizados ejecutmos el comando:
 `python manage.py makemigrations nombreaplicacion` 
Si todo esta correcto saldrá lo siguiente:

![](https://github.com/lisbeth1/Academias/blob/master/captura%209.png)

### 10. Y volvemos a aplicar,para que se realicen los cambios:
 `python manage.py migrate`

### 11. Al realizar ya todo esto vamos a crear un usario y contraseña a nuestro aplicacion para su ingreso por ello ponemos:
`python manage.py createsuperuser` .
![](https://github.com/lisbeth1/Academias/blob/master/captura%2010.png)

### 11. Corremos la aplicacion con:
 `python manage.py runserver` 
Despues en el navegador abrimos el  enlace asi como este : http://127.0.0.1:8000/admin 
![](https://github.com/lisbeth1/Academias/blob/master/captura%2011.png)

Si nos dirigimos al enlace aun no aparecen las clases de las base de datos para esto tenemos que:

### 12.Agregamos las clases en el admin. Vamos dentro de la carpeta de la aplicación vamos a admin.py  y copiamos los modelos de la  siguiente forma:

> from autos.models import *

> admin.site.register(Clasevehiculo)
> admin.site.register(Combustibles)
> admin.site.register(Provincias)
> admin.site.register(Tipovehiculo)
> admin.site.register(Vehiculos)

![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15057990_1180392128706839_1708689045_n.png)
Guardamos y  volvemos a correr la aplicación:
Para salir solamente  hacemos control-c

## **Resultado**:
![](https://github.com/lisbeth1/Academias/blob/master/captura%2012.png)

Ahora bien si queremos que dentro de cada base de datos aparezcan los valores ingresados solamente debemos realizar la función def y los datos que quieren que aparezcan por ejemplo:

> def __unicode__ (self):

> 	return "%s - %s - %s"% (self.placa, self.modelo, self.idtipov.nombretipov)

Y aparecerá esto:

![](https://github.com/lisbeth1/Academias/blob/master/captura%207.png)
![](https://github.com/lisbeth1/Academias/blob/master/caputura%2013.png)