# Instalación de WordPress con Ansible - Laboratorio DevOps

Este proyecto automatiza la instalación completa de WordPress utilizando Ansible y Vagrant.

## Estructura del Proyecto

```
.
├── Vagrantfile                          # Configuración de la máquina virtual
├── README.md                            # Este archivo
└── provisioning/
    ├── playbook.yml                     # Playbook principal de Ansible
    └── roles/
        ├── common/                      # Paquetes básicos del sistema
        ├── mysql/                       # Instalación y configuración de MySQL
        ├── php/                         # Instalación de PHP y módulos
        ├── apache/                      # Configuración de Apache2
        ├── wordpress/                   # Descarga y configuración de WordPress
        └── nginx/                       # Proxy reverso NGINX (opcional)
```

## Requisitos Previos

- VirtualBox instalado
- Vagrant instalado
- Ansible instalado en el host

## Componentes Instalados

### Stack LAMP
- **Apache 2.4**: Servidor web
- **MySQL 8.0**: Base de datos
- **PHP 8.1**: Con todos los módulos necesarios para WordPress

### WordPress
- Última versión de WordPress
- Configuración automática completa
- Post de bienvenida creado automáticamente
- WP-CLI instalado para gestión por línea de comandos

### NGINX (Extensión)
- Proxy reverso delante de Apache
- Bloqueo de rutas administrativas (configurable)
- Cacheo de contenido estático
- Logs separados para accesos administrativos

## Configuración

Las variables principales se encuentran en `provisioning/playbook.yml`:

```yaml
# MySQL
mysql_root_password: "root_password_123"
wordpress_db_name: "wordpress_db"
wordpress_db_user: "wordpress_user"
wordpress_db_password: "wordpress_pass_123"

# WordPress
wordpress_admin_user: "admin"
wordpress_admin_password: "admin123"
wordpress_admin_email: "admin@example.com"
wordpress_site_title: "Mi Blog WordPress"
wordpress_site_url: "http://192.168.56.10"
```

**IMPORTANTE**: Cambia estas contraseñas antes de usar en producción.

## Instalación

### Paso 1: Clonar o descargar el proyecto

```bash
cd /ruta/del/proyecto
```

### Paso 2: Iniciar la máquina virtual

```bash
vagrant up
```

Este comando:
1. Descarga la imagen de Ubuntu 22.04
2. Crea la máquina virtual
3. Ejecuta el aprovisionamiento con Ansible
4. Instala todo el stack LAMP + WordPress + NGINX

### Paso 3: Acceder a WordPress

Abre tu navegador y ve a:
- **Con NGINX**: http://192.168.56.10 o http://localhost:8080
- **Sin NGINX**: http://192.168.56.10 o http://localhost:8080

### Credenciales de acceso

- **Usuario**: admin
- **Contraseña**: admin123
- **Panel de administración**: http://192.168.56.10/wp-admin

## Comandos Útiles de Vagrant

```bash
# Ver estado de la VM
vagrant status

# Conectarse por SSH
vagrant ssh

# Detener la VM
vagrant halt

# Reiniciar la VM
vagrant reload

# Destruir la VM
vagrant destroy

# Re-aprovisionar (ejecutar Ansible de nuevo)
vagrant provision
```

## Comandos Útiles Dentro de la VM

```bash
# Ver logs de Apache
sudo tail -f /var/log/apache2/wordpress_error.log

# Ver logs de NGINX
sudo tail -f /var/log/nginx/wordpress_access.log

# Gestionar WordPress con WP-CLI
sudo wp --path=/var/www/html/wordpress plugin list --allow-root

# Reiniciar servicios
sudo systemctl restart apache2
sudo systemctl restart nginx
sudo systemctl restart mysql
```

## Arquitectura del Sistema

```
Internet/Usuario
    ↓
NGINX (Puerto 80) - Proxy Reverso
    ↓
Apache (Puerto 8080) - Servidor Web
    ↓
PHP 8.1 - Procesamiento
    ↓
MySQL - Base de Datos
```

## Características de Seguridad (NGINX)

El proxy NGINX implementa:

1. **Bloqueo de archivos sensibles**: .htaccess, .sql, .conf, etc.
2. **Logs separados**: Accesos a /wp-admin registrados por separado
3. **Protección configurable**: Comentarios en la configuración para restringir acceso admin
4. **Headers de seguridad**: X-Real-IP, X-Forwarded-For

Para habilitar restricción de acceso administrativo, edita:
`/etc/nginx/sites-available/wordpress-proxy` y descomenta las líneas `allow/deny`.

## Personalización

### Cambiar el tema de WordPress

```bash
vagrant ssh
sudo wp --path=/var/www/html/wordpress theme install twentytwentyfour --activate --allow-root
```

### Instalar plugins

```bash
sudo wp --path=/var/www/html/wordpress plugin install wordpress-seo --activate --allow-root
```

### Modificar configuración de PHP

Edita `/etc/php/8.1/apache2/php.ini` dentro de la VM.

## Troubleshooting

### WordPress muestra error de conexión a base de datos

```bash
vagrant ssh
sudo systemctl status mysql
sudo mysql -u root -p  # password: root_password_123
```

### Apache no inicia

```bash
vagrant ssh
sudo apache2ctl configtest
sudo systemctl status apache2
sudo journalctl -xe
```

### NGINX no funciona

```bash
vagrant ssh
sudo nginx -t
sudo systemctl status nginx
```

## Limpieza

Para eliminar completamente el entorno:

```bash
vagrant destroy -f
```

## Notas de Desarrollo

- La instalación tarda aproximadamente 5-10 minutos dependiendo de la conexión
- La VM usa 2GB de RAM y 2 CPUs (configurable en Vagrantfile)
- El puerto 8080 del host se mapea al puerto 80 de la VM
- La IP privada 192.168.56.10 permite acceso directo

## Referencias

- [Documentación de WordPress](https://wordpress.org/support/)
- [Documentación de Ansible](https://docs.ansible.com/)
- [Documentación de Vagrant](https://www.vagrantup.com/docs)
- [WP-CLI Commands](https://developer.wordpress.org/cli/commands/)
