
# Instalación de SonarQube con Docker
---
 
**Características de la implementación:** 
- Contenedor de SonarQube + Base de datos Postgres
- Proporciona la instalación del producto en la versión establecida
- Proporciona la configuración para su uso (usuarios, password, etc)
- Proporciona la configuración de la aplicación a partir de su fichero de propiedades (sonar.properties)
- Proporciona la configuración para mantener la persistencia en volúmenes mediante base de datos

**_Dependencias:_** 

[![APM](https://img.shields.io/badge/Docker%20macOS-Ir-brightgree?logo=Apple&logoColor=white)](https://docs.docker.com/desktop/mac/install/) [![APM](https://img.shields.io/badge/Docker%20Windows-Ir-brightgree?logo=windows&logoColor=white)](https://docs.docker.com/desktop/windows/install/) ![APM](https://img.shields.io/badge/java%20JDK-%3E%3D%201.8-brightgree?logo=java&logoColor=white) 

---
 
**Archivos necesarios:** 
Crear el archivo **docker-compose.yaml**

```yaml
version: '2'
 
services:
  sonarqube:
    image: sonarqube:8.9-community
    ports:
      - "9000:9000"
    networks:
      - sonarnet
    environment:
      - SONARQUBE_JDBC_URL=jdbc:postgresql://db:5432/sonar
      - SONARQUBE_JDBC_USERNAME=sonar
      - SONARQUBE_JDBC_PASSWORD=sonar
    volumes:
      - sonarqube_conf:/opt/sonarqube/conf
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_bundled-plugins:/opt/sonarqube/lib/bundled-plugins
      
  db:
    image: postgres:10
    networks:
      - sonarnet
    environment:
      - POSTGRES_USER=sonar
      - POSTGRES_PASSWORD=sonar
    volumes:
      - postgresql:/var/lib/postgresql
      - postgresql_data:/var/lib/postgresql/data
      
networks:
  sonarnet:
    driver: bridge
 
volumes:
  sonarqube_conf:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_bundled-plugins:
  postgresql:
  postgresql_data:

```


---
**Instrucciones:** 
1. Descargar e instalar docker según el sistema operativo:

[![APM](https://img.shields.io/badge/Docker%20macOS-Ir-brightgree?logo=Apple&logoColor=white)](https://docs.docker.com/desktop/mac/install/) [![APM](https://img.shields.io/badge/Docker%20Windows-Ir-brightgree?logo=windows&logoColor=white)](https://docs.docker.com/desktop/windows/install/)

2. Ejecutar desde el terminal el archivo **docker-compose.yaml** de la siguiente manera: `docker-compose up -d`
Esto crea las imagenes correspondiente a **_sonarqube:8.9-community_** y sus respectiva base de datos, si abrimos docker veremos lo siguiente: 

**En docker images:**

![image](https://user-images.githubusercontent.com/40207258/176329934-9e0d3206-80fb-42d8-87c9-26c840ac8017.png)

**En docker containers:**
**Nota**: `El nombre del contenedor es el nombre de la carpeta donde este ubicado el archivo docker-compose.yaml`

<img width="1070" alt="image" src="https://user-images.githubusercontent.com/40207258/176330194-de6bf06e-44d4-4daa-8967-3389a7802197.png">

Con esto ya queda instalado el sonar local con docker.

Para abrir sonar nos dirigimos en nuestro navegado a: 
http://localhost:9000/ 

----
**Levantar imagen de docker por segunda vez:**

Para levantar el servidor por segunda vez abrimos docker y nos dirigimos a la pestaña docker containers y ejecutamos la app de la siguiente manera: 

<img width="1403" alt="image" src="https://user-images.githubusercontent.com/40207258/176330456-28b6639b-b710-4457-a865-f3a151da7eff.png">

Para abrir sonar nos dirigimos en nuestro navegado a: 
http://localhost:9000/ 

----
**Crear reporte de cobertura y ejecución de análisis de sonar:**

Los comandos se deben ejecutar en ambiente DEV si se requiere generar el archivo de cobertura. 

Luego de esto y sincronizar el proyecto procedemos a ejecutar los comandos para obtener información de de cobertura de código, ejecutamos el siguiente comando:

`gradlew testDevelopDebugUnitTestCoverage`

o en la barra de tareas de gradle: 

<img width="360" alt="image" src="https://user-images.githubusercontent.com/40207258/176330555-18af80dc-e3f1-4ad7-8dee-3a844e95e96c.png">

<div class="isa_warning" style="
    color: #9F6000;
    background-color: #FEEFB3;
    padding: 10px;
">Advertencia : Para ejecutar este comando tiene que estar conectado un dispositivo físico o emulador para ejecutar las pruebas unitarias
</div><br>

Cuando termine de ejecutar el comando (_si se quiere ver reporte de cobertura_) ejecutamos el comando para realizar el analisis de codigo estatico y mandar los reportes a nuestro sonar, para esto ejecutamos la tarea:

`gradlew sonarqube` 

o en la barra de tareas de gradle en la subcategoria other 

Al finalizar esta tarea nos dirigimos a nuestro sonar local en http://localhost:9000/ , buscamos nuestro proyecto y listo:

<img width="1024" alt="image" src="https://user-images.githubusercontent.com/40207258/176330707-7339ea74-d639-426d-981d-3321547f8739.png">


---


