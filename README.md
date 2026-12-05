# Ansible — Automatización de servidores Linux

Playbooks de Ansible para administrar servidores Linux: inventario, comprobaciones, despliegue de servicios y monitorización con Zabbix.

## Playbooks

| Playbook | Qué hace |
|---|---|
| `ping.yaml` | Comprueba conectividad con los hosts del inventario |
| `mensaje.yaml` | Mensajes y depuración básica |
| `crea_archivo.yaml` | Creación de archivos en los hosts |
| `conversion.yaml` | Conversiones y manejo de variables |
| `when.yaml` | Ejecución condicional con `when` |
| `spacio.yaml` | Comprobación de espacio en disco |
| `restart_service_simple.yaml` | Reinicio de servicios |
| `squid.yaml` | Instalación y configuración de Squid |
| `zabbix_server.yaml` | Instalación de Zabbix Server |
| `zabbix_postgres.yaml` | PostgreSQL como backend de Zabbix |
| `main.yaml` | Genera el dashboard de Zabbix con Jinja2 e importa `zabbix_postgres.yaml` |

## Configuración

`ansible.cfg` — sin comprobación de host key, intérprete Python 3, timeout de 30 s e inventario en `./inventory`.

## Uso

```bash
# Comprobar conectividad
ansible-playbook ping.yaml

# Instalar Zabbix con PostgreSQL
ansible-playbook main.yaml

# Instalar Squid
ansible-playbook squid.yaml
```

## Experiencia detrás

Administro más de 35 servidores Linux con Ansible, con planes de recuperación ante desastres y automatización de configuración que redujo el trabajo manual un 70%.

## Autor

Jovanni Segura Isla — Senior DevOps Engineer | Senior Oracle DBA, 25+ años de experiencia.
