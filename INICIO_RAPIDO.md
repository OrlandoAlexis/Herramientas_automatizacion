# Guía Rápida de Inicio

## ¿Qué contiene este proyecto?

Este proyecto automatiza completamente la instalación de WordPress con Ansible.
Incluye:

✅ Stack LAMP completo (Linux, Apache, MySQL, PHP)
✅ WordPress instalado y configurado
✅ NGINX como proxy reverso
✅ Post de bienvenida creado automáticamente
✅ Todo listo para usar en 5-10 minutos

## Inicio Rápido (3 pasos)

### 1. Asegúrate de tener instalado:
- VirtualBox
- Vagrant  
- Ansible

### 2. Iniciar el servidor
```bash
vagrant up
```
*Esto descarga Ubuntu, crea la VM y ejecuta toda la instalación automáticamente*

### 3. Acceder a WordPress
Abre tu navegador en: **http://192.168.56.10** o **http://localhost:8080**

🎉 ¡Listo! WordPress está funcionando.

## Credenciales de Acceso

**Usuario admin:** admin  
**Contraseña:** admin123  
**Panel admin:** http://192.168.56.10/wp-admin

## Comandos Útiles

```bash
# Ver estado de la VM
vagrant status

# Conectarse por SSH
vagrant ssh

# Detener la VM
vagrant halt

# Reiniciar
vagrant reload

# Destruir completamente
vagrant destroy

# Re-ejecutar Ansible
vagrant provision
```

## Estructura de Archivos

```
.
├── Vagrantfile                 # Config de la VM
├── README.md                   # Documentación completa
├── INICIO_RAPIDO.md           # Esta guía
├── informe_laboratorio_wordpress.pdf  # Informe del proyecto
└── provisioning/
    ├── playbook.yml           # Playbook principal
    └── roles/                 # Roles de Ansible
        ├── common/            # Sistema base
        ├── mysql/             # Base de datos
        ├── php/               # PHP y módulos
        ├── apache/            # Servidor web
        ├── wordpress/         # WordPress
        └── nginx/             # Proxy reverso
```

## Personalización Rápida

Edita `provisioning/playbook.yml` para cambiar:
- Contraseñas de MySQL y WordPress
- Nombre del sitio
- Email del administrador
- URL del sitio

## Solución de Problemas

**La VM no inicia:**
```bash
# Verifica que VirtualBox esté corriendo
VBoxManage --version
```

**WordPress no carga:**
```bash
vagrant ssh
sudo systemctl status apache2
sudo systemctl status mysql
```

**Quiero empezar de cero:**
```bash
vagrant destroy -f
vagrant up
```

## Próximos Pasos

1. Cambia las contraseñas por defecto
2. Instala tu tema favorito
3. Agrega plugins desde /wp-admin
4. Personaliza NGINX para mayor seguridad

## Documentación Completa

Lee `README.md` para información detallada sobre:
- Arquitectura del sistema
- Configuración avanzada
- Comandos WP-CLI
- Personalización de roles
- Referencias y recursos

---

**¿Necesitas ayuda?** Consulta el README.md o el informe PDF incluido.
