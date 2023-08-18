# Laboratorio de Redes y Comunicación de Datos #1

***

## 1. Introducción

Para el primer laboratorio del curso de Administración de Redes, se le asignó al grupo de trabajo realizar una topología de red donde se buscaba recordar los conocimientos previos vistos en el curso "Redes y Comunicación de Datos". Asimismo, se buscaba aplicar los conocimientos vistos a lo largo de la clase e investigados por el grupo de trabajo. Dicha topología debería ser construida y simulada en la herramienta Cisco Packet Tracer, se identifico que esta contaba con 3 redes LAN Siendo estas: "Intranet BOG", "Intranet MAD" y "LAN Servidores" conenctadas entre si por medio de una red WAN llamada "Internet". Finalmente, cabe destacar que el equipo realizó una revisión exhaustiva de los pasos, recomendaciones e instrucciones detalladas en la documentación proporcionada por el instructor para poder cumplir todos los objetivos del laboratorio y responder o solucionar todos los ítems que se buscaban lograr en este laboratorio.


***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez lograda la revisión de los requerimientos, instrucciones y recomendaciones, el grupo de trabajo decidió realizar un paso a paso y asignar ciertos roles en el grupo. Una vez logrado esto, se dispuso a desglosar la topología, identificando así todos los elementos con el propósito de poder organizarlos en la herramienta Cisco Packet Tracer, según la topología. Se decidió clasificar los elementos de red de manera similar a como se hacía en el curso anterior, dividiéndolos en dos grandes categorías.

La primera categoría consiste en la capa a la cual pertenecen, tomando en cuenta principalmente la capa 2 y la capa 3, o a partir de si son dispositivos intermedios o terminales. Los dispositivos que se identificaron y pertenecen a esta categoría son los siguientes: Cuatro PC's en la red "Intranet BOG" y otros cuatro en la red "Intranet MAD", lo que hace un total de 8 PC's. Además, hay cuatro impresoras, dos en cada una de las redes previamente mencionadas. También se encuentran cuatro IP Phones, dos de cada una de las redes. Los servidores son parte de los dispositivos terminales, por lo que en la topología se encuentran 3 servidores: 2 en la "LAN Servidores" y uno en la LAN "Intranet BOG".

La segunda categoría comprende los dispositivos intermedios, que están conformados por tres switches en la red "Intranet BOG", dos en la red "Intranet MAD" y uno en la red "LAN Servidores", lo que suma un total de 6 switches. Además, hay un multilayer switch en la red "Intranet MAD". Un router pertenece a la red "Intranet MAD", pero también a la red WAN, ya que está conectado por un lado mediante un cable FastEthernet y por el otro mediante un enlace serial a la WAN. Algo similar ocurre con un segundo switch que pertenece a dos redes LAN: la de los servidores y la de BOG, además de la red WAN. Por último, se cuentan con 4 routers que actúan como el enlace a Internet, es decir, forman parte de la red WAN que permite la conexión entre las diferentes redes LAN.


En la siguiente imagen (Imagen 1) los dispositivos terminales (o hosts) se identifican con un circulo de color rojo y los intermedios con un circulo de color azul.

![Image1v](https://github.com/Sloac21/ProyectoFinalRedes/blob/4203692ec1cac26965bb2a6fb1c160dc5e11ed84/Imagen1.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

Una vez que la topología de la red fue organizada y categorizada, el equipo de trabajo procedió a examinar y evaluar el sistema de cableado estructurado que había sido utilizado en laboratorios previos del curso de Redes. Debido a que se había empleado este cableado durante el transcurso del curso, fue simple ensamblar y detectar las modificaciones requeridas para adaptarlo a la topología actual. En primera instancia, el cableado estructurado implicaba establecer las conexiones desde las interfaces FastEthernet de las computadoras (PC) hasta los conectores de pared Jack 3. Una vez que se completó esta etapa, se establecieron conexiones desde los módulos PunchDown 3 hacia los módulos PunchDown en el PatchPanel B. Cabe destacar que este PatchPanel se ubicaba en el Rack 1, y las conexiones se llevaron a cabo utilizando cables de cobre. Para asegurar una disposición lógica y secuencial de los módulos PunchDown y un orden coherente en el cableado, el equipo de trabajo llevó a cabo un minucioso proceso, logrando que el número de montura de pared "n" coincidiera con el número del módulo PunchDown "m". Estos números fueron asignados de derecha a izquierda en el PatchPanel. En consecuencia, se logró que la montura número 0 se conectara con el PunchDown número 0, siguiendo esta secuencia con todas las conexiones restantes. Para concluir, se establecieron las conexiones entre los racks utilizando los PatchPanels de interconexión (1, 2, 3 y 4). En la Tabla 1 que sigue, se presenta una representación visual de las conexiones descritas previamente.

![Tabla 1](https://github.com/Sloac21/WikiLab2/blob/7f627d941d85f8d9dfd2954aabe4fd760179d73b/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposición PunchDowns de PatchPannels de Interconexión.


Por último, pero no menos importante, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado, como se muestra en la siguiente Imagen 2.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topología

Para lograr armar la topología requerida para el laboratorio, se utilizó el documento proporcionado por el profesor, así como los conocimientos adquiridos en laboratorios anteriores. Esto permitió que al momento de construir la topología, ciertos procesos se nos facilitaran, agilizando así nuestro trabajo. Durante la construcción de la topología, se identificaron ciertos elementos como las redes mencionadas anteriormente, así como ciertas similitudes de la topología con otro laboratorio.


#### 2.3.1 Subneteo

La información de direccionamiento que sería utilizada para las interfaces de red de los nodos terminales, requiere ser configurada por el protocolo DHCP, exceptuando las interfaces de los routers y servidores (se asignan manualmente). Para las redes y enlaces WAN, se requería formular y llevar a cabo un esquema de direccionamiento IPv4, teniendo en cuenta los espacios de direccionamiento dados. En la "lan de servidores", se brindó el espacio de direccionamiento: 209.175.50+X.1/24 considerando que esta requería de 30 clientes. En la "lan mi casa inteligente", se  brindó el espacio de direccionamiento: 192.168.0+X.1/16 considerando que la lan requería de 254 clientes. Por último, la red "campus" debía tener el espacio de direccionamiento: 128.10+X.0.0/16. No obstante, la red "campus" utilizaba 5 Vlans, siendo estas Vlan 99: Nativa, Vlan 35: Biblioteca, Vlan 20: Estudiantes, Vlan 40: Profesores y Vlan 55: servicio técnico. Donde las Vlans 35, 20 y 40 requerían 950 clientes mientras que las Vlans 99 y 55 requerían de 254 clientes cada una.

Para cumplir con los requerimientos anteriormente mencionados, se realizó un subneteo a cada espacio de direccionamiento. Comenzando con el espacio de direccionamiento de la de "Campus" y con el fin de optimizar el espacio de direccionamiento dado pensando a futuro tener un buen espacio disponible a cualquier cambio deseado (tal como el crecimiento del numero de departamentos, es decir más VLANS) El desarrollo que se realizó consistió en utilizar el proceso de subneteo aprendido en clase, mas específicamente se empezó analizando el numero de clientes requeridos de mayor a menor, obteniendo tres subredes de 950 clientes y dos subredes de 254 por lo tanto el equipo, en función de la optimización del espacio, decidió utilizar una mascara de subred variable. El siguiente paso fue hallar la cantidad de dígitos binarios necesarios para construir el numero de usuarios requeridos por las primeras tres VLANs obteniendo 10 dígitos binarios (numero que indica la cantidad de ceros que se deben dejar libres en la mascara de subred), luego de esto para obtener la máscara de subred basta con realizar una simple operación restando los espacios binarios totales de la mascara (32) con el numero obtenido (10) teniendo /22 como resultado. Seguidamente se encontró el incremento a utilizar, este proceso consiste en tomar el valor del último dígito binario igual a 1 de la máscara de subred contando de izquierda a derecha obteniendo que el valor de 4 era el incremento a utilizar según nuestra máscara de subred obtenida. Finalmente encontramos los intervalos de cada una de las subredes, comenzando por la dirección dada para el espacio de direccionamiento (128.11.0.0) y sumando el incremento en el octeto correspondiente obteniendo un primer intervalo de 128.11.0.0-128.11.3.255, un segundo 128.11.4.0-128.11.7.255 y un tercero 128.11.8.0-128.11.11.255 correspondientes a las VLANs 20, 35 y 40 respectivamente. Luego de obtener las tres subredes de 950 clientes se procedió a realizar el mismo procedimiento con las dos subredes faltantes de 254 clientes, primero se halla el numero de dígitos binarios necesarios para escribir la cantidad de clientes obteniendo 8 dígitos y se realiza la resta con el número total de dígitos de la máscara obteniendo la máscara /24, seguidamente se encuentra el incremento obteniendo el valor 1 y se crean los intervalos, siendo estos 128.11.12.0-128.11.12.255 y 128.11.13.0-128.11.13.255 correspondientes a las VLANs 55 y 99 respectivamente. Como resultado general se obtuvo una mascara de subred variable, en otras palabras, para las tres VLANS de 950 usuarios usamos /22 obteniendo 1022 clientes (host) disponibles para asignar. Por otro lado, en las dos VLANS de 254 usamos /24 obteniendo exactamente 254 clientes (host) disponibles para asignar.

Seguidamente se realizó el subneteo del espacio de direccionamiento destinado para la WAN, siendo este un proceso muchísimo mas corto ya que simplemente se tuvo que subdividir en dos subredes, una utilizada para la red entre el router de Campus e ISP y la otra entre el router ISP y el HomeGateaway. Por lo tanto, se utilizó una técnica distinta a la antes vista en el proceso de "campus" ya que en este caso en vez de reservar ceros para numero de clientes se reservaron unos para numero de redes. Esto quiere decir que en lugar de ver cuantos dígitos binarios eran necesario para escribir X numero de clientes, se verificó con cuantos dígitos se podía escribir el numero de redes necesarias (2) en este caso obteniendo 1 digito binario, el cual va a ser añadido a la máscara de subred del espacio de direccionamiento dado (11.130.3.0/24) obteniendo así una mascara de subred de /25 además de el incremento con un valor de 128. Con el incremento el equipo procedió a hallar los intervalos necesarios para cada red sumando el incremento al octeto correspondiente, obteniendo 11.130.1.0-11.130.127 y 11.130.3.128-11.130.3.255 para la red de Router campus a ISP y ISP a HomeGateaway respectivamente.

Finalmente, un proceso aun más simple se siguió para el espacio dado para la red LAN de servidores y la red LAN de Mi casa. Esto ya que estas dos redes no contaban con ninguna subred, por lo tanto no necesitaban reservar un espacio para cierto numero de redes o clientes. Gracias a este análisis el grupo decidió primero realizar un subneteo simple a la red LAN mi casa ya que el espacio para el número de clientes con el que se contaba era inmenso, y el grupo lo consideraba exagerado para el número de dispositivos que se podrían llegar a conectar en una red de hogar como esta. Por lo tanto, se buscó reservar el espacio simplemente para 254 usuarios, a diferencia de los 65534 disponibles anteriormente (un numero absurdo para la red de hogar). Para ello se buscó reservar una cantidad de ocho ceros para escribir el numero de usuarios (254) así obteniendo una nueva mascara de subred de /24. Seguidamente se obtiene el valor del incremento (1) y se suma en el octeto correspondiente obteniendo un primer intervalo de 192.168.1.0-192.168.1.255 siendo esta la subred que se utilizara para LAN mi casa. Finalmente, se analizó el espacio de direccionamiento de LAN servidores y se decidió utilizar todo el espacio sin realizar modificación alguna, esto debido a que no se pedía reservar ningún número de usuario o de redes y además, a diferencia del espacio de LAN mi casa, este espacio brindaba un número realista de clientes para el caso que se esta planteando (254 clientes). Toda esta información, de los cuatro procesos realizados se encuentra organizada e ilustrada en la Tabla de Subneteo (Imagen 3), construida a partir de los procesos mencionados anteriormente.


![Imagen 3](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/tabla%20subneteo.png)
> Imagen 3 - Tabla de subneteo.


#### 2.3.2 Direccionamiento

A partir del subneteo realizado y de tomar en cuenta la tabla de asignaciones VLANs brindada en el documento guía del proyecto[1] se construyó una tabla de direccionamiento, la cual describe la información de direccionamiento de cada uno de los Host y Switches asignada manualmente, además de los dispositivos configurados de forma dinámica utilizando el protocolo....


DHCP. Cabe recalcar que a pesar de que ciertos dispositivos se les asigna su información dinámicamente utilizando dicho protocolo, y se indica en la tabla con la palabra "DHCP_Campus" o "DHCP_HomeGateaway", aun así se ingresan datos como el default gateaway, mascara de subred y servidor DNS ya que a pesar de que esta información, como ya se dijo, se asigna dinámicamente los datos mencionados no varían a menos de que los dispositivos sean manualmente desconectados y cambiados de interfaz en los switches a los cuales se encuentran asignados (de esta forma cambiando a otra VLAN) y, consecuentemente, cambiando su información de mascara de subred y default gateaway. Esta tabla se ilustra en la Imagen 4.

![Image 4](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/Tabla%20direccionamiento.png)
> Imagen 4 - Tabla de Direccionamiento.

Adicionalmente, el grupo encontro pertinente desarrollar una tabla adicional indicando las direcciones asignadas a cada una de las interfaces y subinterfaces de los routers, ademas de indicar a que red pertenecen, disponible en la Imagen 5.

![Image 5](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/reuterU-ISP.png)
> Imagen 5 - Tabla IPs interfaces routers.

 
***

## 3. Configuración y Verificación.

### 3.1 Configuracion Basica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, multilayer switch y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo (ver 2.3). Esta Configuracion Basica involucró asignar direcciones IP, máscaras de subred y puertos de enlace a los dispositivos. Como se indicó previamente, algunos dispositivos reciben esta información automáticamente a través del protocolo DHCP, mientras que otros requieren una configuración manual.

![Imagen ]()
> Imagen - Confirguracion Basica.

#### 3.1.1 Configuración básica switches y routers

Para llevar a cabo la configuración inicial de los switches, se accedió al apartado de "Command Line" y se introdujeron las instrucciones correspondientes para asignar un nombre, establecer la contraseña de modo privilegiado, configurar los accesos a la consola y vty, así como definir el mensaje del día. Las instrucciones específicas se encuentran detalladas en el material de estudio proporcionado por el profesor [2]. El procedimiento para los routers es idéntico al de los switches.

![Imagen ]()
> Imagen - Confirguracion Basica Switches.

#### 3.1.2 Configuración Hosts

En ambas Intranets (BOG Y MAD) se configuraron servidores con el protocolo DHCP el cual permite que la confirguracion de los host sea casi inmediata. Por un lado, la configuracion de los PC's es sensilla, ya que solo se deve de seleccionar la opcion de DHCP en "Config, logrando asi que el servidor haga su trtabajo y se le asigne la informacion de direccionamiento de manera automatica e inmediata. Por el lado de las impresoras, el proceso es muy similar al de los PC's, sin enbargo, en este caso se debe de entrar al apartado de "Interface" y activar la opcion de DHCP. Para los telefonos...

![Imagen ]()
> Imagen - Confirguracion Basica hosts.


#### 3.1.3 Configuración Servidores

Para aquellos dispositivos que  se les fue asignada de manera manual la informacion de direccionamiento, se hizo uso de la tabla de subneteo para asignarle la informacion de cada uno de los dispositivos. Esto entrando al el apartado de "Config" y poniendo de manera manual la infromacion teniendo en cuenta la tabla de subneteo en todo momento.

![Imagen ]()
> Imagen - Confirguracion Basica servidores

Con el fin se verificar la información puesta por DHCP se encontrara asignada de manera correcta, se verifico meticulosamante que se hubieran configuirado la IP, máscara de subred, puerta de enlace de los dispositivos configurados de esta menera.

![Imagen ]()
> Imagen -  Asignacion IP mascara de subred y puerta de enlace.

#### 3.1.4 Configuración basica multilayer Switch

.......


### 3.2 Configuracion Avanzada y creacion de Vlans

#### 3.2.1 Configuración Avanzada Servidores DHCP

Lograda la configuracion basica de los servidores DHCP, se debe de proceder a activar los servicios DHCP en la puerta de enlace respectiva de cada una de las Intranets. Este proceso se hace a traves de el apartado de services, donde a su vez, se deveran de añadir las Vlans respectivas de cada una de las redes. Siendo en "Intranet BOG" 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool) y en "Intranet MAD" otras 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool). Cada una de ellas debia de tener: puerta de enlace, DNS server, primera IP, mascara de sub red y numero de usuarios.


![Imagen ]()
> Imagen - Creacion y asignacion de Vlans Servidores

#### 3.2.2 Configuración Avanzada Lan servidores

Una vez se halla acabado la configuracion basica de ambos servidores, se deve de activar los servicios de HTTP en el servidor Web. Accediendo al apartado de servicios del mismo y activando dichos servicios, pero tambien, desactivando los servicios de HTTPS. Hecho esta activacion se podr aproceder a añadir los archivos nesesarios para la observacion e utilizacion de la pagina WEB creada (HTML, CSS e imágenes utilizadas).

![Imagen ]()
> Imagen - Configuracion Avanzada servidor WEB

De manera similar, finalizada dicha configuracion se puede dar paso a la configurarcion en el servidor de DNS. Consistiendo en ingresar a servicios y entrar o selccionar a la opcion DNS. Donde se le dara un nombre al dominio, en este caso msj.org las cuales son las iniciales del grupo de trabajo y se le asignara o mas bien se le dara la IP del servidor Web.

![Imagen ]()
> Imagen - Configuracion Avanzada servidor DNS

#### 3.2.3 Configuración Avanzada Multilayer Switch

#### 3.2.4 Configuración protocolos....
 


### 3.3 Verificación General

#### 3.3.1 Verificacion routers y Switches

Para poder comprobar la correcta configuracion de los routers y switches se utilizo la funcionalidad de Command line Interface. Donde utilziando el comando "show running-config" se puede observar la confirguracion del mismo y comparar con la tabla de subneteo su correcto funcionamiento.


![Imagen ]()
> Imagen - Verificacion SW

![Imagen ]()
> Imagen - Verificacion Router

#### 3.3.2 Verificación DHCP

Para comprobar el protocolo DHCP, se tuvo que revisar de manera detallada todos los dispositivos los cuales obtuvieron su infromacion de red por medio del mismo. Buscando que la infromacion proporcionada por el mismo fuera correcta y coherente con lo que se buscaba en la topologia de red. Buscando y comprobando sus IP's, que perteniecieran a las vlans correspodientes, la puerta de enlace fuera la indicada, al igual, queinformacion crucial como la mascara de red y mas informacion.


![Imagen ]()
> Imagen - Verificacion DHCP

#### 3.3.3 Verificación asignación Vlans

Al buscar comprobar la correcta asignacion de las Vlans es totalemnte nesesario utilizar el comando "show vlans brief" en los switches dado que al utilizarlo podemos ver todas las vlans utilizadas/ asignadas a cada uno de ellos y como fueron aprendidas. A su vez, se deve de comprobar con la tabla de direccionamiento los puertos que debia de ser utilizados por cada una de ellas. Tambien, es prudente comprobar la informacion de direccionamiento ubicada en el servidor DHCP, dado que, es este el que brinda la informacion de dichas Vlans al resto de dispositivos. Por lo que si esta informacion esta mal desdde este isntante el resto de dispositivos tendra informacion erronea.


![Imagen ]()
> Imagen - Verificacion Vlans SW

![Imagen ]()
> Imagen - Verificacion Vlans Servidor DHCP



#### 3.3.4 Verificación Conectividad Vlans

Si se quiere verificar la conectividad de las Vlans es nesesario utilizar el comando "ping" dado que este nos permite de manera rapida y concisa revisar si existe la cumunicacion en las Vlans. En primer lugar se revisa si dicha comunicacioon se puede lograr entre dispositivos de la misma Vlan.


![Imagen ]()
> Imagen - Verificacion misma Vlan

Por otro lado, se uilizo el mismo proceso para comprobar la conexion entre dos dispositivos pertenecientes a otra Valan. Confirmando asi la correcta comunicacion y confirguracion de las mismas.

![Imagen ]()
> Imagen - Verificacion diferente Vlan

#### 3.3.5 Verificación servidores WEB Y DNS

Para comprobar el funcionamiento de los servidores pertenecientes a la red "Lan de Servidores" se debe de ingresar a la pagina web (mcs.net) desde alguno de los Pc. Esto de deve de hacer en el apartado de desktop--> Web Browser. si se puede visualizar la pagina se puede cuncluir si correcto funcionamiento.


![Imagen ]()
> Imagen - Verificacion servidores web y DNS


#### 3.3.6 Verificación acceso a pagina WEB

Con el fin de verificar que todos los host pueden acceder a la pagina WEB se debe de acceder a web browser y buscar la página web mcs.net y verificar que se abra de manera correcta.

![Imagen ]()
> Imagen - Verificacion Pagina web desde PC


#### 3.3.7 Verificacion Multilayer Switch

![Imagen ]()
> Imagen - Verificacion Multilayer Switch


#### 3.3.8 Verificacion Protocolos

![Imagen ]()
> Imagen - Verificacion Protocolos


 

***
## 4. RESULTADOS Y ANÁLISIS

### 4.1 Responda a cada una de las preguntas guíasdel diseño estructurado propuesto en clase y documente todo el proceso de desarrollo del esquema de direccionamiento IPv4 propuesto por su equipo y diligencie las tablas de subneteoy direccionamientode la red empresarial.

### 4.2 Presenteel  análisis  y  proceso de  configuración  de  los  servicios  de  red  requeridos para  el  correcto funcionamiento de la red empresarial.

### 4.3 Compareel flujo bidireccional de datos generado al acceder al Servido Webpor el puerto 80 y 443 desde los PC1 y PC6utilizando un navegador Web. Justifique su análisis utilizando capturas conel simulador y los filtros de paquetes de Cisco Packet Tracer.

***
## 5. Retos y Recomendaciones del grupo de trabajo


***
## 6. Conclusiones


***

***
## 7. Referencias



