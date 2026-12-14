# Despliegue de Odoo en Alta Disponibilidad (Arquitectura de 3 Capas en AWS)

## Índice
- [Fase 1. Análisis, diseño y documentación](#fase-1-análisis-diseño-y-documentación) (en el README.md)
- [Fase 2. Capa de red y seguridad](#fase-2-capa-de-red-y-seguridad)
- [Fase 3. Capa de datos (RDS y EFS) y primera instancia de Odoo](#fase-3-capa-de-datos-rds-y-efs-y-primera-instancia-de-odoo)
- [Fase 4. Capa de presentación, Auto Scaling y pruebas de alta disponibilidad](#fase-4-capa-de-presentación-auto-scaling-y-pruebas-de-alta-disponibilidad)

---

## Fase 1. Análisis, diseño y documentación

### 1.1 Repositorio público y organización
Repositorio público creado en GitHub con estructura por fases, y documentación centralizada en `README.md`.

### 1.2 Arquitectura de 3 capas frente a monolito y 2 capas
### Arquitectura de 3 capas frente a monolito y 2 capas

Una arquitectura de 3 capas es un diseño en la nube que separa el acceso y presentación, la capa de aplicación y la capa de bases de datos en distintos niveles de red dentro de una VPC en AWS, distribuyendo componentes en diferentes zonas de disponibilidad (AZ) para lograr alta disponibilidad.

#### Capas y componentes

- **Capa de presentación (subredes públicas):**
  - Controla el tráfico exterior y es la única expuesta a Internet. Recibe las solicitudes de los usuarios a través del balanceador de carga (ALB) y las redirige hacia la capa de aplicación. También alberga la salida a Internet de las capas privadas mediante el NAT Gateway y el punto de acceso SSH a través del Bastion Host.
  - **Componentes:** Application Load Balancer (ALB), NAT Gateway y Bastion Host.

- **Capa de aplicación (subredes privadas):**
  - Ejecuta el servicio principal (Odoo en contenedores Docker sobre instancias EC2). Al estar en subredes privadas, las instancias no tienen IP pública ni reciben peticiones directas de Internet: solo reciben tráfico desde el ALB y salen hacia Internet a través del NAT Gateway para descargar paquetes o actualizaciones. El Auto Scaling Group (ASG) ajusta el número de instancias según la demanda, y todas comparten un sistema de archivos en red (EFS) para mantener sincronizados los archivos persistentes o cambios entre instancias.
  - **Componentes:** instancias EC2 con Docker y Odoo, Auto Scaling Group (ASG) y Amazon EFS.

- **Capa de datos (subredes privadas):**
  - Almacena los datos persistentes de la aplicación en una base de datos aislada de Internet, configurada para aceptar conexiones únicamente desde la capa de aplicación. En modo Multi-AZ, mantiene una réplica en espera sincronizada en otra zona de disponibilidad; si falla la instancia principal, la réplica pasa a ser primaria y AWS aprovisiona una nueva réplica en espera.
  - **Componentes:** base de datos primaria, réplica en espera (*Standby*) y RDS Multi-AZ.

#### Ventajas e inconvenientes

##### 3 capas frente a 2 capas

- **Ventajas:**
  - **Mayor seguridad y aislamiento:** las instancias de Odoo pasan de estar expuestas a subredes privadas sin IP pública directa, saliendo a Internet únicamente mediante el NAT Gateway.
- **Inconvenientes:**
  - **Mayor complejidad:** requiere configurar y mantener más rutas, grupos de seguridad y relaciones entre capas.
  - **Mayor coste:** supone un gasto mensual superior al incorporar elementos como el NAT Gateway o el Bastion Host.

##### 3 capas frente a monolito (un único servidor)

- **Ventajas:**
  - **Alta disponibilidad:** se distribuye entre varias zonas de disponibilidad, evitando que la caída de una sola zona o servidor tumbe todo el sistema.
  - **Escalado más flexible:** permite adaptar la capacidad de la capa de aplicación según la carga.
  - **Mayor seguridad:** separa presentación, aplicación y base de datos en subredes y grupos de seguridad distintos, en lugar de concentrarlo todo en un único servidor público.
- **Inconvenientes:**
  - **Mayor complejidad:** requiere diseñar y mantener más recursos (VPC, subredes, rutas, ALB, ASG, EFS, RDS Multi-AZ y Security Groups).
  - **Mayor coste:** sumar balanceador, NAT Gateway, Bastion Host, EFS, varias instancias EC2 y Multi-AZ resulta más caro que un único servidor monolítico.

### 1.3 Elementos de la arquitectura y su función
### Elementos de la arquitectura y su función

- **VPC:** red virtual aislada dentro de AWS donde se alojan todos los recursos de red, cómputo y datos de la arquitectura.
- **Subredes:** divisiones de la VPC repartidas entre zonas de disponibilidad y clasificadas como públicas o privadas según su función y nivel de exposición.
- **IGW (Internet Gateway):** puerta de enlace conectada a la VPC que habilita la comunicación con Internet en las subredes públicas que tienen ruta hacia él.
- **NAT Gateway:** puerta de enlace ubicada en una subred pública que permite a las instancias de las subredes privadas iniciar conexiones salientes hacia Internet (por ejemplo, para descargar paquetes o actualizaciones), bloqueando conexiones entrantes no solicitadas desde el exterior.
- **Bastion Host:** instancia situada en una subred pública utilizada como punto de acceso SSH para conectarse de forma controlada a las instancias de las subredes privadas.
- **ALB (Application Load Balancer):** balanceador de carga de capa de aplicación en subredes públicas que recibe las peticiones HTTP/HTTPS de los usuarios y las distribuye entre las instancias sanas de Odoo.
- **Target Group:** grupo de destinos al que el ALB envía el tráfico y sobre el que realiza comprobaciones periódicas de salud (health checks) para marcar las instancias como Health o Unhealthy.
- **Launch Template:** plantilla que define los parámetros de configuración (AMI, tipo de instancia, clave, grupos de seguridad y *user data*) con los que se lanzan las instancias EC2.
- **ASG (Auto Scaling Group):** grupo de autoescalado que mantiene el número de instancias dentro del rango configurado, las distribuye entre zonas de disponibilidad y reemplaza automáticamente las que fallen o queden *Unhealthy*.
- **EC2 con Docker:** instancias virtuales en subredes privadas donde se ejecuta el motor Docker para levantar el contenedor de la aplicación Odoo.
- **EFS (Amazon Elastic File System):** sistema de archivos en red compartido y montado en las instancias de Odoo para mantener sincronizados datos persistentes comunes, como adjuntos y sesiones.
- **RDS Multi-AZ:** servicio de base de datos relacional gestionada por AWS con una réplica en espera sincronizada en otra zona de disponibilidad, que realiza conmutación automática ante fallos en la instancia principal.
- **Grupos de seguridad:** Son los filtros asociados a cada recurso o nivel para especificar que puertos están abiertos y desde que origen se permite el tráfico.

### 1.4 Diagrama de la arquitectura

![Diagrama de la arquitectura de 3 capas](Diagrama%20estructura%203%20capas.png)

### 1.5 Plan de direccionamiento y Grupos de seguridad

### Plan de direccionamiento (VPC 10.100.0.0/16)

| Subred | CIDR | Zona | Ruta |
| :--- | :--- | :--- | :--- |
| `AA1-DevOps-subnet-public1-us-east-1a` | `10.100.1.0/24` | `us-east-1a` | `local`, Internet Gateway |
| `AA1-DevOps-subnet-public2-us-east-1b` | `10.100.2.0/24` | `us-east-1b` | `local`, Internet Gateway |
| `AA1-DevOps-subnet-private1-us-east-1a` | `10.100.3.0/24` | `us-east-1a` | `local`, NAT Gateway |
| `AA1-DevOps-subnet-private2-us-east-1b` | `10.100.4.0/24` | `us-east-1b` | `local`, NAT Gateway |
| `AA1-DevOps-subnet-private3-us-east-1a` | `10.100.5.0/24` | `us-east-1a` | `local` |
| `AA1-DevOps-subnet-private4-us-east-1b` | `10.100.6.0/24` | `us-east-1b` | `local` |

### Grupos de seguridad

| Grupo de seguridad | Asociado a | Protocolo / Puerto | Origen | Justificación de la regla |
| :--- | :--- | :--- | :--- | :--- |
| `SGALB` | Application Load Balancer | HTTP (`80`) | `0.0.0.0/0` | Permite el acceso web público a Odoo desde Internet a través del balanceador de carga. |
| `SGBASTION` | EC2 Bastion Host | SSH (`22`) | IP pública propia (`88.5.169.30/32`) | Permite conectarse por SSH al Bastion únicamente desde la IP de administración sin exponer el puerto 22 a todo Internet. |
| `SGEC2` | Instancias EC2 | HTTP (`80`) y SSH (`22`) | `SGALB` (`80`) , `SGBASTION`(`22`) | Acepta tráfico web solo desde el ALB (sin exponer las instancias a Internet), permite administrar por SSH únicamente mediante desde el Bastion y habilita la salida vía NAT Gateway. |
| `SGEFS` | Puntos de montaje EFS | NFS (`2049`) | `SGEC2` | Permite montar el sistema de archivos compartido únicamente desde las instancias de Odoo. |
| `SGPOSTGRES` | RDS PostgreSQL | PostgreSQL (`5432`) | `SGEC2` | Restringe el acceso a la base de datos exclusivamente a las instancias de aplicación de Odoo. |

### 1.6 Explicad por qué Odoo necesita EFS y RDS y no puede guardar sus datos dentro del contenedor ni en el disco de la instancia

-Si Odoo guardara sus datos dentro de una EC2 estos quedan ligados a la máquina virtual, cuando esta es eliminada se pierden. Cuando el ASG elimina una instancia porque se reduce la carga o porque falla un Healthy en el grupo de destino, esa máquina desaparece junto con los datos guardados en ella. Las nuevas instancias creadas partirían con la configuración base sin esa información. También, en el caso de que ninguna máquina fuese borrada, los cambios efectuados en una máquina no se verían reflejados en las demás máquinas sin el EFS. EFS almacena los ficheros compartidos de las instancias, como adjuntos, plantillas, logotipos o sesiones en un sistema de archivos de red montado para todas las instancias en ambas zonas de disponibilidad, todas las máquinas ven los mismos datos y nada se pierde si se borra una instancia. Con respecto al RDS, si este sistema no estuviera, no habría una réplica sincronizada con la principal dispuesta para ser activada en caso que fallase la principal, y el riesgo de pérdida de datos sería mucho mayor.


### 1.7 Estimación de costes mensuales (AWS Pricing Calculator)
![AWS Estimación de precios](./AWS%20Estimaci%C3%B3n%20de%20precios.png)
