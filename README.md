# Instrucciones para Clonar y Configurar el Proyecto FL

## Requisitos Previos
- Docker Desktop instalado y en ejecución
- Git instalado
- Composer instalado (opcional, Docker lo manejará)

## Paso 1: Clonar el Repositorio
```bash
cd ~
git clone https://github.com/Dedo0506/fl.git
cd fl
```

## Paso 2: Copiar el Archivo de Configuración

Laravel no incluye el archivo `.env` en el repositorio por seguridad. Debes crearlo a partir de la plantilla:
```bash
cp .env.example .env
```

## Paso 3: Instalar Dependencias de PHP
```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs
```

## Paso 4: Configurar el Atajo "Sail"
```bash
echo "alias sail='[ -f sail ] && bash sail || bash vendor/bin/sail'" >> ~/.bashrc
source ~/.bashrc
```

## Paso 5: Levantar los Contenedores Docker
```bash
sail up -d
```

(Espera a que todos los servicios estén corriendo. Verás mensajes en verde cuando estén listos)

## Paso 6: Generar la Clave de Aplicación

Laravel necesita una clave única de seguridad:
```bash
sail artisan key:generate
```

## Paso 7: Ejecutar las Migraciones de Base de Datos

Esto creará todas las tablas necesarias en PostgreSQL:
```bash
sail artisan migrate
```

Si te pregunta si deseas crear la base de datos, responde **"yes"**.

## Paso 8: Instalar Dependencias de Node.js
```bash
sail npm install
```

## Paso 9: Compilar los Assets (CSS/JS)
```bash
sail npm run dev
```

(Deja este comando corriendo. Abre una nueva terminal si necesitas ejecutar más comandos)

## Paso 10: Acceder a la Aplicación

Abre tu navegador y ve a:
```
http://localhost
```

## Panel Administrativo (Filament)

Para crear un usuario administrador:
```bash
sail artisan make:filament-user
```

Luego accede al panel en:
```
http://localhost/admin
```

## Configuración de Stripe (Pagos)

Para que funcionen los pagos, necesitas configurar tus claves de Stripe en el archivo `.env`:

1. Abre el archivo `.env` en tu editor de código
2. Busca estas líneas y agrega tus claves de Stripe:
```env
STRIPE_KEY=tu_clave_publica_de_stripe
STRIPE_SECRET=tu_clave_secreta_de_stripe
```

Puedes obtener tus claves en: https://dashboard.stripe.com/apikeys

## Comandos Útiles

### Detener los contenedores
```bash
sail down
```

### Ver logs en tiempo real
```bash
sail logs -f
```

### Acceder a la base de datos
```bash
sail psql
```

### Limpiar caché
```bash
sail artisan cache:clear
sail artisan config:clear
sail artisan route:clear
```

## Solución de Problemas

### Error: "Port 80 already in use"
Si ya tienes algo corriendo en el puerto 80, detén ese servicio o modifica el archivo `docker-compose.yml` para usar otro puerto.

### Error de permisos
Si encuentras problemas de permisos con archivos:
```bash
sudo chown -R $USER:$USER .
```

### Reinstalar dependencias
Si algo sale mal con las dependencias:
```bash
sail composer install
sail npm install
```

## Estructura del Proyecto

- `/app` - Código PHP de la aplicación
- `/database` - Migraciones y seeders
- `/resources` - Vistas Blade, CSS, JS
- `/routes` - Definición de rutas
- `/config` - Archivos de configuración
- `/storage` - Archivos generados y logs

## Soporte

Si encuentras algún problema, abre un issue en el repositorio de GitHub.
