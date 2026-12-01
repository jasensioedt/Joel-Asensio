Joel Asensio
---
# Plan de Respaldos, Recuperación e Inmutabilidad

## Objetivo General
Diseñar, implementar y automatizar una política de copias de seguridad profesional basada en la Estrategia 3-2-1, garantizando la seguridad, cifrado, 
deduplicación y rápida recuperabilidad de los datos y configuraciones críticas desplegados en el servidor o infraestructura de vuestro proyecto final

## Escenario y Requisitos Previos
Cada grupo/alumno debe partir del mapa de servicios de su propio proyecto (por ejemplo: servidor web Apache/Nginx, 
base de datos MariaDB/PostgreSQL, repositorio de logs centralizado, archivos de configuración /etc/, o volúmenes cifrados LUKS2). La entrega se realizará individualmente.

## Tareas
### 1. Definición del Inventario de Datos y Estrategia 3-2-1 (Fase de Diseño)
#### Identificación y Clasificación de Datos:
- Especificad qué archivos y directorios de vuestro proyecto son críticos (ej. bases de datos en /var/lib/mysql, sitios web en /var/www/html, configuraciones en /etc/, certificados TLS).
- Determinación de la frecuencia de respaldo según el ritmo de cambio de los datos (diario, semanal, mensual).
