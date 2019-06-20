# Instalación
## Requisitos
* Para hacerlo facil podria tener instalado antes Xampp
* Arranque el `composer update`
* Cree una base de datos "inventario3"
* Copie el archivo de configuracion:
 `cp .env.example .env`
* Realizar la inicializacion de la clave
`$ php artisan key:generate`
* Ejecutar dos veces el comando migrate
`$ php artisan migrate`
* Ejecutar los Seeders
`$ php artisan db:seed --class=ContactosTableSeeder`
o
`$ php artisan db:seed`

* El usuario de administracion y su clave es:
  * > admin@admin.com
  * > password
* En la dirección C:\Windows\System32\drivers\etc buscar y editar como administrador el archivo "host" y aumentar "127.0.0.1			localhost" 
* En la dirección que suele por defecto el Xampp crear "C:\xampp\apache\conf\extra" buscar el archivo "httpd-vhosts.conf" y aumente: 
```xml
<VirtualHost *:80>
    ServerAdmin wcadena@outlook.com
    DocumentRoot "C:\xampp\htdocs\inventario3\html"
    ServerName localhost
    ErrorLog "logs/dummy-host2.example.com-error.log"
    CustomLog "logs/dummy-host2.example.com-access.log" common
</VirtualHost>
``` 
Listo con eso podríamos empezar 
## Descarga el repositorio
1. Para instalar descargue el repositorio en "C:\xampp\htdocs" y coloque de tal manera que quede "<inventarioFinalApp>\html" si gustas cambialo a "inventario3" para que quede igual que la instalación.
2. Ahora cambia el archivo .env.example a .env y en:
```
DB_DATABASE=inventario3
DB_USERNAME=inventario3
DB_PASSWORD=inventario3
```
configura los datos según los creaste en el mysql.
3. Pasar el `composer update` 
4. Cree un usuario por la app, al crearlo va a dar error ya que es necesario configurar el correo antes en el .env 

```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=25
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
```
Revise la base de datos, si se creó el dato en user ya está configurado gran parte de la aplicación.
entra en la base y cambia manualmente el dato de "rol" poner "system"  y "verified" colocar 1

Listo!!! 