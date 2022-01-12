### Documento de plan de proyecto.
 * [Plan de proyecto](https://github.com/RobertoGonzalez-UCA/iw2021-2022-UniversalCinemas/wiki/Plan-de-Proyecto)


### Documento de análisis de requisitos.
###### Requisitos funcionales:
> * Están listados en los _issues_ del proyecto.

###### Requisitos no funcionales:
> * **Funcional**: El proyecto cumple con su objetivo, da acceso a un sistema de cine con un back-office y front-office. Además permite monitorizar la actividad de la empresa.
> * **Seguro:** La App controla el acceso a los recursos, de tal forma que estos se usan por personas que están autorizadas. (Diferentes roles)
> * **Compatible:** El sistema permite ser usado en Smartphones, TPV, ordenadores... entre otros dispositivos.
> * **Portable:** (?)
> * **Eficiente:** La aplicación tiene un consumo racional y aceptable de los recursos, pudiendo ser usada en dispositivos de bajo recursos como Smartphones.
> * **Mantenible:** El proyecto ha sido creado de forma homogénea en todos módulos para asegurar así la fácil mantenibilidad y bajo coste.
> * **Fiable:** La aplicación se comporta de forma esperada en los diferentes casos de uso.
> * **Usable:** Es intuitiva, fácil de aprender y usar por el usuario final.

###### Requisitos tecnológicos:
> * **Herramienta de gestión de la construcción:** Apache Maven.
> * **Herramientas de comunicación:** Slack.
> * **Frameworks de desarrollo:** Spring y Vaadin Flow.
> * **Herramienta de gestión de proyecto, control de versiones y documentación:** Github.
> * **Herramienta de diseño:** Figma.
> * **Arquitectura y base de datos:** MySQL (Relacional)

###### Reglas de negocio:
> * El sistema no debe permitir comprar entradas iguales (Mismo sesión, asiento y hora).
> * El sistema no debe acceder a usuarios sin autorización a páginas administrativas y de monitoreo.
> * El sistema no debe dejar registrarse a usuarios con el mismo email.
> * El sistema no debe permitir la autenticación de un usuario no registrado.

###### Requisitos de información:
> * [Diagrama UML](https://imgur.com/a/gnx9M9p)

###### Prototipado:
> * Este prototipo fue diseñado **sin tener en cuenta** el diseño que tiene _Vaadin_, por lo que el diseño final difiere de este [prototipo inicial](https://www.figma.com/file/U389MsdkNu43MwGuM10Euf/UniversalCinemas-Design1.0?node-id=41%3A70).


### Documento de diseño e implementación.
###### Descripción de la arquitectura física:
> * Base de datos relacional, _MySQL_
> * Contenedor de servlets, _Apache Tomcat_
> * Servidor de hosting, _Azure_
> * [Diagrama arquitectura física](https://imgur.com/a/ONW0Vdj)

###### Descripción de la arquitectura lógica:
> * Se ha usado un **patrón arquitectónico** denominado _Layers_ el cuál se compone de 3 capas, estas son:
> * **La capa de presentación** se encarga de generar el código que requieren los navegadores para visualizar las páginas y gestionar la interacción con el usuario.
> * **La capa de negocio** se ocupa de ejecutar la lógica necesaria para soportar la funcionalidad de las aplicaciones.
> * **La capa de acceso a datos** se usa para gestionar la información persistente en la base de datos, transacciones entre otras cosas.

###### Esquema resultante de la base de datos:
> * [Esquema base de datos](https://imgur.com/9WDfT65)

###### Estructura del código fuente:
> * `MainView.java` en `src/main/java` contiene la configuración de navegación. También es la vista que envuelve a todas las demás vistas del proyecto siempre y cuando se haya requerido en ellas.
> * El paquete `views` en `src/main/java` contiene las vistas Java del lado del servidor de la aplicación.
> * La carpeta `views` en `frontend/` contiene las vistas JavaScript del lado del cliente de la aplicación.
> * La carpeta `themes` en `frontend/` contiene los estilos CSS personalizados.

###### Aspectos de programación de interés:
> * Se han respetado los principios _SOLID_.
> * Se ha utilizado un conjunto de técnicas para resolver problemas recurrentes en el desarrollo de software, también conocido como, **patrones de diseño**.

### Documento de pruebas.
> * Las pruebas han sido realizadas de manera manual
###### Prueba de registro
> * Si se rellena algún campo, se avisa al usuario correctamente ![](https://imgur.com/a/9WqCn8p)
> * Si el formato del correo no es correcto, se avisa al usuario ![](https://imgur.com/a/D4pZCbf)
> * Una vez nos registramos, se guardan correctamente nuestros datos en la base de datos (la contraseña está encriptada) ![](https://imgur.com/a/sltYk7g) ![](https://imgur.com/a/V049Z0k)

###### Prueba de inicio de sesión
> * Si no introducimos los datos correctos, no se puede iniciar sesión ![](https://imgur.com/a/PRO0KJ6)
> * Si introducimos los datos correctos, entramos en nuestro perfil. Para comprobar que estamos en el perfil correcto, nos vamos al apartado de perfil del menú y verificamos los datos ![](https://imgur.com/a/JJWqlM1) ![](https://imgur.com/a/1bIi6za)


### Documento de implantación.
######  Requisitos de instalación
> * Es necesario añadir las líneas de código visibles en las imágenes al fichero `pom.xml`
> * [Creación de perfil](https://imgur.com/a/tN0UE3w)
> * [Adición de dependencia](https://imgur.com/a/gvYlhWn)
> * [Adición de dependencia](https://imgur.com/IaU8J4v)

###### Configuración necesaria
> * Hace falta tener instalado los siguientes paquetes, que se comprueban con los siguientes comandos:
> * Java `java --version`
> * Java Compiler `javac --version`
> * Maven `mvn --version`
> * Azure `az --version`

###### Pasos para el arranque
> * `mvn clean package -Pproduction` (construir la aplicación preparada para ser subida en producción)
> * `mvn com.microsoft.azure:azure-webapp-maven-plugin:2.2.3:config` (configuración del despliegue)
> * `mvn package -Pproduction com.microsoft.azure:azure-webapp-maven-plugin:2.2.3:deploy` (comando para hacer el despliegue)