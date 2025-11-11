Se integró la herramienta Jenkins, la cual corresponde a una herramienta de integración continua/despliegue continuo (CI/CD) diseñada para para automatizar el proceso de construcción, pruebas y despliegue para aplicaciones. El objetivo de la implementación de la herramienta es optimizar el proceso de despliegue y disminuir los errores generados por incidencia directa de los desarrolladores en el despliegue. Específicamente, en el proyecto se implementó una pipeline, la cual corresponde a un procedimiento que se deben llevar a cabo por agentes, lo cuales a su vez corresponden a máquinas que ejecutan las pipelines.

## Estructura de la pipeline

Se creó una pipeline declarativa (Jenkinsfile) en la raíz del repositorio, la cual especifica la estructura de la pipeline. En resumen, se incluyen etapas de:

1. **Variables de entorno**: Se declaran todas las variables necesarias para el funcionamiento del sistema, que generalmente corresponden a datos sensibles.
2. **Checkout**: Extrae y carga el código del repositorio remoto a la máquina en donde se ejecuta el sistema.
3. **Dependencias**: Se instalan las dependencias esenciales para que el sistema funcione correctamente.
4. **Testing**: La ejecución de pruebas es esencial para robustecer el funcionamiento de producción.
5. **Build**: Se construye un ejecutable a partir del código fuente.
6. **Deploy**: Se sube a producción si todo lo anterior se cumplió con éxito.

## Detalles funcionales

La pipeline está enlazada a través de una webhook con el repositorio, de manera que solo se ejecuta cada vez que detecta un cambio en la rama principal del proyecto. Además, también está enlazada a un canal de Slack, donde comunica si la ejecución de la pipeline para cierta instancia fue exitosa o no. Ambas integraciones se pueden realizar gracias a la interacción con la interfaz gráfica que ofrece Jenkins, disponible en el puerto 8080.

También son muy importantes las configuraciones de otras tecnologías. Entre ellas está AWS EC2, que ofrece una máquina virtual, en la cual se despliega el proyecto, a la que se puede acceder a través de SSH. También, es muy importante la existencia de una archivo con las variables de entorno, pues como se mencionó en la misma estructura, requieren de estos valores secretos para que funcione el sistema. Luego, se debe considerar la configuración de Nginx, para habilitar así los puertos que requieren ser abiertos para que se pueda interactuar con todo lo relacionado al servidor; en particular, los puertos 22 (SSH, habilitado por defecto) y 80 (HTTP). Por último, PM2, que permite el funcionamiento continuo del sistema sin que se deba permanecer activo dentro de la máquina.

## Próximos pasos
* Migración de HTTP a HTTPS, para garantizar seguridad en la conexión.
* Establecimiento de una dirección IP elástica, por si el servidor se apaga o sufre un problema, que se pueda acceder bajo una misma URL.
* Solo versiones estables a desplegar.

