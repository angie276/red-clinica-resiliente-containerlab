# Red Clínica Resiliente — Alta Disponibilidad con OSPF Multiárea y HSRP v2

### Diseño de la red
Definí la segmentación en 4 VLANs, el esquema de direccionamiento IP y la
ubicación de los grupos HSRP con sus prioridades, además de los costos de
ruta (50/100) para priorizar la conexión primaria sobre la de respaldo.
La distribución de routers en las 4 áreas OSPF fue definida por el equipo.

| VLAN / Área | Subred | Gateway | Rol |
|---|---|---|---|
| VLAN 10 | 172.16.10.0/26 | .1 | Admisión y Triaje |
| VLAN 20 | 172.16.10.64/26 | .65 | Consultorios y Laboratorio |
| VLAN 30 | 172.16.10.128/26 | .129 | Farmacia y Administración |
| VLAN 40 | 172.16.10.192/26 | VIP HSRP .200 (R1 costo 50 / R3 costo 100) | Centro de Datos |

<img width="679" height="690" alt="image" src="https://github.com/user-attachments/assets/eef59df0-3ae1-4db6-8b13-59d352c1d412" />

### Configuración
Implementé ese diseño en los 3 routers y 4 switches Cisco IOL: VLANs,
enrutamiento OSPF (proceso, redes por área y costos de interfaz), HSRP v2
(con preemption) y el direccionamiento IP en cada interfaz, incluyendo las
estaciones clínicas (host1–host4).


#### Configuración de R1: OSPF, costo y HSRP v2 Active

<img width="498" height="512" alt="Captura de pantalla 2026-12-06 172632" src="https://github.com/user-attachments/assets/126e5bbc-67a7-4f2c-a9e8-f88103ae15c8" />

#### Configuración de R2: OSPF, VLAN

<img width="370" height="263" alt="Captura de pantalla 2026-12-06 172550" src="https://github.com/user-attachments/assets/1f91f5bc-918d-4780-bd61-169d9aa7dcdf" />

#### Configuración de R3: OSPF, costo y HSRP v2 Standby

<img width="488" height="490" alt="Captura de pantalla 2026-12-06 172449" src="https://github.com/user-attachments/assets/22553d44-9492-4eb2-9c71-f7e257be2274" />

*Verificación de interfaces, OSPF y HSRP v2 en los 3 routers de la topología.*

#### Direccionamiento en hosts clínicos

<img width="874" height="945" alt="image" src="https://github.com/user-attachments/assets/96d3b88a-c701-42b6-84dc-a12508a1f641" />

*Configuración estática /26 y resolución DNS en los hosts host1–host4.*

### Exposición técnica
Presenté el enfoque de seguridad Zero Trust en Capa 2 (Port Security, BPDU
Guard, DHCP Snooping, aislamiento de puertos) en la sustentación del
proyecto ante el docente.

## Aporte del equipo
- Distribución de routers en las áreas OSPF
- Archivo de despliegue (`topology.yml`) para Containerlab, elaborado por
  un compañero a partir del diseño acordado en equipo
- Implementación de los controles de seguridad de Capa 2
- Pruebas de failover y validación de tráfico con Wireshark

## Despliegue verificado

<img width="768" height="797" alt="image" src="https://github.com/user-attachments/assets/afa4d9ae-ee94-4d9f-a582-aadc178d118a" />

