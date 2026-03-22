# Practica Parcial - Automatizacion con Ansible y Docker

## Descripcion

Esta practica tiene como objetivo automatizar la configuracion de servidores web utilizando Ansible, simulando multiples servidores mediante contenedores Docker.

Se crearon nodos basados en Ubuntu con acceso SSH habilitado, y mediante un playbook de Ansible se realizo la instalacion de Nginx, el despliegue de una pagina web personalizada y la activacion del servicio en cada servidor.

---

## Objetivos

- Simular servidores usando Docker
- Automatizar tareas administrativas con Ansible
- Configurar un servidor web (Nginx)
- Desplegar contenido web personalizado
- Validar el funcionamiento del sistema

---

## Tecnologias utilizadas

- Docker
- Docker Compose
- Ubuntu 24.04
- Ansible
- WSL (Windows Subsystem for Linux)

---

## Estructura del proyecto

```
ansible-docker-lab/
├── Dockerfile
├── docker-compose.yml
├── inventory.ini
├── ansible.cfg
├── playbook.yml
└── site/
    └── index.html
└── img/
```

---

## Configuracion de los contenedores

Cada contenedor representa un servidor y contiene:

- Sistema operativo Ubuntu
- Servicio SSH habilitado
- Usuario `ansible` con privilegios sudo
- Python3 instalado (requerido por Ansible)

---

## Ejecucion del proyecto

### 1. Levantar los contenedores

```
docker compose up --build -d
```

### 2. Verificar los contenedores

```
docker ps
```

### 3. Probar conectividad con Ansible

```
ansible -i inventory.ini all -m ping
```

### 4. Ejecutar el playbook

```
ansible-playbook -i inventory.ini playbook.yml
```

---

## Funcionalidades del playbook

El playbook realiza las siguientes acciones en cada servidor:

- Instalacion de Nginx
- Copia de una pagina HTML personalizada
- Configuracion de permisos del archivo
- Inicio y habilitacion del servicio Nginx

---

## Verificacion del despliegue

Una vez ejecutado el playbook, se puede acceder a los servidores desde el navegador:

- http://localhost:8081
- http://localhost:8082

Tambien se puede validar con:

```
curl http://localhost:8081
curl http://localhost:8082
```

---

## Capturas del proyecto

### Contenedores en ejecucion

![Contenedores](/img/contenedores.png)

### Ejecucion del playbook

![Playbook](/img/playbook.png)

![Playbook](/img/playbook2.png)

### Resultado en navegador

![Web](/img/web.png)

---

## Resultados obtenidos

- Conexion exitosa entre Ansible y los nodos
- Automatizacion completa de la configuracion
- Despliegue correcto de Nginx en multiples servidores
- Pagina web accesible desde ambos nodos

---

## Aprendizajes

- Uso de Ansible para automatizacion de infraestructura
- Manejo de inventarios y playbooks
- Simulacion de entornos reales con Docker
- Integracion de herramientas DevOps

---

## Autor

Yeliana Diaz  
Desarrollo de Software - ITLA
