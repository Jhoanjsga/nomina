# Nomina Savio Abogados
Proyecto Integrador - Cotecnova
## Que se necesita instalar
- XAMPP (con PHP 8.3 o mayor)
- Composer
## Pasos para correrlo
1. Copiar la carpeta del proyecto en `C:\xampp\htdocs\nomina`
2. Abrir XAMPP y darle Start a MySQL
3. En phpMyAdmin crear una base de datos llamada `nomina_savio`
4. Verificar que el archivo .env este en la raiz del proyecto, sin el no funciona
Importante: el proyecto esta configurado con MySQL en el puerto 3307. Si en su XAMPP MySQL corre en otro puerto (por defecto es 3306), cambiar `DB_PORT` en el `.env` por ese puerto
5. Abrir una terminal en la carpeta del proyecto y correr:
composer install
php artisan migrate --seed
php artisan serve
6. Entrar a http://127.0.0.1:8000
## Usuarios
Administrador: admin@savio.test / Cambiar123*
Dependiente: dependiente@savio.test / Cambiar123*
## Pruebas
php artisan test
Si la terminal no reconoce php, hay que agregar `C:\xampp\php` al Path de Windows.
