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

![Imagen 1](https://github.com/Sloac21/WikiLab1/blob/a8ddf4b5ae8a6e6ea24bcb0748967448dce1648d/image_2023-08-17_224652287.png)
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

La topología desarrollada por el grupo de trabajo contaba, como se ha mencionado antes, con 4 redes. Cada una de ellas con sus respectivos dispositivos y espacios de red y/o IP's. La información de direccionamiento sería una parte crucial para el correcto funcionamiento de la topología. Dicha información podía ser administrada de manera automática o manual, dependiendo de las funcionalidades o necesidades que se tuvieran para dicho dispositivo. Para la topología, en especial las interfaces de red de los nodos terminales, requerían ser configuradas por medio del protocolo DHCP. Ahora bien, las interfaces que no pertenecerían a este grupo serían los routers y los servidores. A estos se les asignaría su información de direccionamiento de manera manual con el fin de que cumplieran sus funciones en la topología.

Teniendo esto claro, es pertinente mencionar que para las redes y enlaces WAN fue necesario llevar un esquema de direccionamiento utilizando IPv4, considerando que en el documento proporcionado por el docente se encontraban ciertos espacios de direccionamiento para cada una de las redes. Para la red "Intranet BOG" se brindó el espacio: 172.16+X.0.0/16; para la red "Intranet MAD" se brindó el espacio 10.X.0.0/8; para la red "LAN Servidores" se dio: 161.130.1+x.0/24; por último, para la red WAN (Internet) se brindó el espacio: 191.90.X.0/24. De los espacios anteriormente mencionados, solo se nos brindó la información de que la red "LAN Servidores" debía tener 10 hosts. Además de esta, ninguna otra especificó el número de clientes necesarios para cada una de ellas. Por lo cual, el grupo de trabajo decidió analizar la funcionalidad de cada una de las redes con el fin de determinar un número idóneo de clientes para cada una de las redes.

Ahora bien, cabe aclarar que en las redes "Intranet BOG" e "Intranet MAD", respectivamente, contaban con 5 VLANs: VoIP, Guest, Internal, Server y ServerPool. Teniendo esto en cuenta, se consideró la posible funcionalidad de cada una de ellas y se les asignó un número de clientes. A las VLANs Guest e Internal se les asignaron 1000 clientes, mientras que a las otras tres VLANs (Server, VoIP y ServerPool) se les asignaron 250 clientes a cada una. Estos clientes serían utilizados para ambas redes intranet.

Para cumplir con los requerimientos mencionados anteriormente, se utilizó el Subneteo para cada uno de los espacios de direccionamiento. En primer lugar, se realizó el Subneteo de las redes Intranet, respectivamente. El grupo de trabajo, al asignar los clientes a cada una de las VLANs, tuvo en cuenta el futuro, pensando en la necesidad de tener ciertas direcciones adicionales en un futuro, ya sea por algún cambio en la red o alguna eventualidad en alguna de las redes. Para lograr esto, se utilizó la técnica de Subneteo aprendida en clase, donde se debía trabajar teniendo en cuenta el número de clientes de mayor a menor. El grupo de trabajo obtuvo tres subredes de 254 clientes y dos de 1022 clientes. Por lo cual, se decidió utilizar una máscara de subred variable. Teniendo en cuenta los clientes, se dispuso a calcular la máscara de subred necesaria para cada una de las subredes por medio de un cambio a binario, con el fin de construir el número de usuarios requeridos para las VLANs y realizar una operación sencilla una vez reservados los ceros necesarios. Una vez logrado esto, se debía buscar el incremento, este proceso consiste en tomar el valor del último dígito binario igual a 1 de la máscara de subred, contando de izquierda a derecha, obteniendo así el incremento a utilizar según nuestra máscara de subred obtenida.

Obteniendo así las siguientes subredes e intervalos: VLAN Guest 172.17.00-172.17.3.255 /22, VLAN Internal 172.17.4.0-172.17.7.255 /22, VLAN VoIP 172.17.8.0-172.17.8.255 /24, VLAN ServerPool 172.17.9.0-172.17.9.255, VLAN Native 172.17.10.0-172.17.10.255. Este mismo proceso se realizó de la misma manera para la "Intranet MAD" (revisar tabla de Subneteo).

Terminado el Subneteo de las redes Intranet, se realizó el proceso para el direccionamiento destinado a la red WAN. Este proceso, en comparación con el anterior, fue mucho más sencillo ya que solo se tuvo que subdividir en 5 subredes: BOG-NET, NET-ISP, NET-ESP, ESP-ISP e ISP-BOG. No obstante, para obtener esos espacios, se utilizó una técnica distinta a la utilizada en el Subneteo de las Intranet. En este caso, en lugar de reservar ceros para el número de clientes, se reservaron algunos para el número de redes. Esto quiere decir que en lugar de ver cuántos dígitos binarios eran necesarios para escribir X número de clientes, se verificó con cuántos dígitos se podía escribir el número de redes necesarias, obteniendo así los intervalos y la máscara de subred (/30) para estas subredes (revisar tabla de Subneteo). Finalmente, para la red "LAN Servidores", el proceso fue aún más simple debido a que esta red solo contaba con 10 clientes. Y analizando el proceso realizado para las Intranets, el grupo pudo analizar el espacio de direccionamiento de LAN servidores y lograr de manera casi inmediata los intervalos y la máscara de subred que se debía utilizar.

Toda esta información, de los cuatro procesos realizados se encuentra organizada e ilustrada en la Tabla de Subneteo (Imagen 3), construida a partir de los procesos mencionados anteriormente.


![Imagen 3](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/tabla%20subneteo.png)
> Imagen 3 - Tabla de subneteo.


#### 2.3.2 Direccionamiento

Teniendo en cuenta el subneteo realizado, se decidió como grupo de trabajo crear una tabla de direccionamiento. El objetivo era tener a mano toda la información de direccionamiento de los dispositivos, VLAN y redes. De esta manera, en caso de problemas durante la configuración y revisión del proyecto, se contaría con un lugar donde se pudiera consultar de manera fácil y sencilla toda esta información.

En nuestra topología, se utilizaron espacios de red estáticos y otros variables. Los estáticos fueron configurados manualmente, mientras que los variables se establecieron a través del protocolo DHCP. La tabla de direccionamiento hace referencia a los dispositivos configurados mediante DHCP, con el propósito de identificar aquellos que fueron configurados manualmente y aquellos que obtuvieron su configuración "automáticamente".

Es importante mencionar las razones por las cuales ciertos dispositivos se configuraron manualmente y otros de manera variable. La configuración dinámica o variable de algunos dispositivos tiene sentido al considerar los dispositivos terminales (hosts) en esta red. En una red como la que se está implementando, es poco probable que haya tan pocos hosts como los que tenemos en nuestra topología. Una red intranet podría tener miles o incluso más hosts, lo cual hace que la configuración manual sea impracticable. Además, estos dispositivos tienden a cambiar, aumentar y desaparecer con el tiempo. Configurar manualmente cada nuevo host en la red sería impráctico y poco eficiente.

Es por esto que protocolos como el DHCP son importantes y eficientes, ya que asignan automáticamente la información de direccionamiento a los nuevos hosts que se conectan a la red, lo que permite utilizarlos casi de inmediato.

Por otro lado, la configuración estática se aplica a dispositivos intermedios como routers, switches e incluso servidores. Estos dispositivos suelen configurarse manualmente, ya que su información tiende a ser constante y estática. Cambiar esta información con frecuencia sería innecesario y poco práctico. Tomemos como ejemplo el gateway predeterminado: muchos hosts comparten esta información, y si fuera variable, se requeriría actualizarla constantemente.

Imaginemos un servidor configurado manualmente. Sabemos que podemos acceder a él a través de su dirección IP. Sin embargo, si esta dirección cambiara, perderíamos acceso al servidor. Por ejemplo, si la dirección del servidor web cambiara constantemente, tendríamos que actualizarla constantemente en el servidor DNS, lo cual sería poco eficiente y práctico.

![Image 4](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/Tabla%20direccionamiento.png)
> Imagen 4 - Tabla de Direccionamiento.

Adicionalmente, el grupo encontro pertinente desarrollar una tabla adicional indicando las direcciones asignadas a cada una de las interfaces y subinterfaces de los routers, ademas de indicar a que red pertenecen, disponible en la Imagen 5.

![Image 5](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/reuterU-ISP.png)
> Imagen 5 - Tabla IPs interfaces routers.

 
***

## 3. Configuración y Verificación.

### 3.1 Configuracion Basica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, multilayer switch y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo (ver 2.3). Esta Configuracion Basica involucró asignar direcciones IP, máscaras de subred y puertos de enlace a los dispositivos. Como se indicó previamente, algunos dispositivos reciben esta información automáticamente a través del protocolo DHCP, mientras que otros requieren una configuración manual.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Router%20BOG.png)
> Imagen - Confirguracion Basica.

#### 3.1.1 Configuración básica switches y routers

Para llevar a cabo la configuración inicial de los switches, se accedió al apartado de "Command Line" y se introdujeron las instrucciones correspondientes para asignar un nombre, establecer la contraseña de modo privilegiado, configurar los accesos a la consola y vty, así como definir el mensaje del día. Las instrucciones específicas se encuentran detalladas en el material de estudio proporcionado por el profesor [2]. El procedimiento para los routers es idéntico al de los switches.


#### 3.1.2 Configuración Hosts

En ambas Intranets (BOG Y MAD) se configuraron servidores con el protocolo DHCP el cual permite que la confirguracion de los host sea casi inmediata. Por un lado, la configuracion de los PC's es sensilla, ya que solo se deve de seleccionar la opcion de DHCP en "Config, logrando asi que el servidor haga su trtabajo y se le asigne la informacion de direccionamiento de manera automatica e inmediata. Por el lado de las impresoras, el proceso es muy similar al de los PC's, sin enbargo, en este caso se debe de entrar al apartado de "Interface" y activar la opcion de DHCP. Para los telefonos...

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20PC1.png)
> Imagen - Confirguracion Basica hosts.


#### 3.1.3 Configuración Servidores

Para aquellos dispositivos que  se les fue asignada de manera manual la informacion de direccionamiento, se hizo uso de la tabla de subneteo para asignarle la informacion de cada uno de los dispositivos. Esto entrando al el apartado de "Config" y poniendo de manera manual la infromacion teniendo en cuenta la tabla de subneteo en todo momento.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DNS.png)
> Imagen - Confirguracion Basica servidores

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DHCP.png)
> Imagen - Confirguracion Basica servidores


Con el fin se verificar la información puesta por DHCP se encontrara asignada de manera correcta, se verifico meticulosamante que se hubieran configuirado la IP, máscara de subred, puerta de enlace de los dispositivos configurados de esta menera.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DHCP%202.png)
> Imagen -  Asignacion IP mascara de subred y puerta de enlace.

#### 3.1.4 Configuración basica multilayer Switch

Para la confirguracion de este dispositivo, al ser uno nunca antes utilizado se investigo la forma de utilziarlo y confirgurarlo. Este Switch es especial ya que permite, o mejor dicho se puede comportar como un router y un switch a la vez. Su configuracion basica consiste en configurarlo igual que un switch normal. Es decir configurando su informacion de direccionamiento, al igual, que en el command line agregar su nombre, contraseña vty, entre otra informacion.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/3ba957153818e3dfc363739cf866f485f735ebe0/Config%20Basica%20MultiSW.png)
> Imagen - Configuracion Basica MultilayerSwitch



### 3.2 Configuracion Avanzada y creacion de Vlans

#### 3.2.1 Configuración Avanzada Servidores DHCP

Lograda la configuracion basica de los servidores DHCP, se debe de proceder a activar los servicios DHCP en la puerta de enlace respectiva de cada una de las Intranets. Este proceso se hace a traves de el apartado de services, donde a su vez, se deveran de añadir las Vlans respectivas de cada una de las redes. Siendo en "Intranet BOG" 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool) y en "Intranet MAD" otras 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool). Cada una de ellas debia de tener: puerta de enlace, DNS server, primera IP, mascara de sub red y numero de usuarios.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DHCP.png)
> Imagen - Creacion y asignacion de Vlans Servidores

#### 3.2.2 Configuración Avanzada Lan servidores

Una vez se halla acabado la configuracion basica de ambos servidores, se deve de activar los servicios de HTTP en el servidor Web. Accediendo al apartado de servicios del mismo y activando dichos servicios, pero tambien, desactivando los servicios de HTTPS. Hecho esta activacion se podr aproceder a añadir los archivos nesesarios para la observacion e utilizacion de la pagina WEB creada (HTML, CSS e imágenes utilizadas).

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20Servidor%20WEB.png)
> Imagen - Configuracion Avanzada servidor WEB

De manera similar, finalizada dicha configuracion se puede dar paso a la configurarcion en el servidor de DNS. Consistiendo en ingresar a servicios y entrar o selccionar a la opcion DNS. Donde se le dara un nombre al dominio, en este caso msj.org las cuales son las iniciales del grupo de trabajo y se le asignara o mas bien se le dara la IP del servidor Web.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DNS.png)
> Imagen - Configuracion Avanzada servidor DNS

#### 3.2.3 Configuración Avanzada Multilayer Switch

Para completar la cinfiguracion del Multilayer Switch, se deven de realizar diferetes pasos. El primero es creando las Vlans diractamente en el. Esto se logra por medio de la comand line y los siguientes comandos: Config terminal, todos los nombres de la vlan e.j Vlan 40, luego de ser agregados toca agregar su informacion de direccionamiento por medio de int "nombre de la Vlan", Ip add "Ip que se desea asignar a la Vlan" y asi para cada una de las vlans. Una vez acabado este proceso se devera de asignar los puertos troncales, es decir los puertos Gigabit. Esto se logra por medio de los siguientes comandos: int range gig1/0/1-3(utilizando este comando se pueden configurar los 3 puertos a la vez), luego por medio del comando "switchport trunk encapsulation dotlq, al igual que activar el modo de switch con sw mode trunk. Ademas de esta configuracion se le deve de activar el Ip routing por medio del comando "Ip routing", al igual, que activar la interfaz conectada al router para que este sea el encargado de enrutar los paquetes.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/13980b916a6c7244dcd9a52e38f02a7123a7a353/Config%20Avanzada%20MultiSW.png)
> Imagen - Configuracion Avanzada servidor DNS



#### 3.2.4 Configuración protocolos

##### 3.2.4.1 Configuración Protocolo OSPF

Para este laboratorio fue pertinente configurar un protocolo, el cual fuera capaz de calcular la ruta mas corta y eficiente. Esto se deve a que en la topologia dada existen varios caminos para llegar a el destino o dispositivo deseado. Por lo que, el grupo de trabajo, con el fin de optiomizar y mejorar la eficiencia del laboratorio utilzo el protocolo OSPF; siendo este "Open shortest path firts". Se selecciono este protocolo por su eficiencia, su estabilidad ya que es utilziado en redes de gran escala, su rapido funcionamiento y/o convergencia y no menos importante su capacidad de adaptabilidad a cambios en la topologia.

Este protocolo se configuro en los routers, servidores y en el multilayer Switch. Su configuracion consiste en entrar al command line de cada uno de ellos y ingresar al nivel (config#) y utilziar los siguientes comandos: router OSPF 1 donde deve de ingresar al siguinete apartado (config-router) si se estuviera configurando en el router. una vgez ingresado se deven de agregar los direcciones de los dispositivos conectados directamente al dispositivo que se esta configurando. Por ejemplo, si se tuvier ana topologia con 3 routers conectados entre si, se devera de agregar la direccion de los dos que se encuentran conectados. Utilziando el comando "network" seguido por la direccion Ip de uno de los dispositivos(imaginemos que se esta configurando el router1, se deve de agregar la direccion del R2 y R3), a su vez se deve de poner la mascara de subred de la red agregada, sin embargo, esta sen devera de escribir de forma volteada. Esto es mayor mente conocido como WILD CARD donde si la mascara de subred es 255.255.255.0 se devera de escribir de la siguiente manera 0.255.255.255. y para acabar el comando se deve de agregar "area 0". Se devera de ver de la siguiente manera: "network 191.90.1.18 0.255.255.255 area 0" este proceso se devera de realizar para todas las redes y en los dispositivos seleccionados.

##### 3.2.4.2 Configuración Protocolo NAT

Otro protocolo que se volvio pertinente utilizar en el laboratorio, fue uno que permitiera la traduccion de la informacion de direccionamiento de privada a publica. Esto dado que en las intranets dicha informacion es privada, sin embargo si se desea ingresar a un servidor, o pagina web, es completamente nesesario tener o ingresar con una direccion publica. Si no, no se podra acceder a dichas paginas o dispositivos que se desean alcanzar. El protocolo que se utilizo fue el NAT, no obstante, se utilizo uno Dinamico en especial uno conocido como PAT. Se selecciono este protocolo dado que en el documento brindado por el docente, todas los espacios de red brindados, en especial los de las Intranets eran espacios privados, no se dieron espacios publicos. A su vez, no se expecifico cual protocolo utilziar para esta traduccion, por lo cual, en la investigacion del equipo el protocolo qeu mas se adaptaba a nuestra problematica fue el PAT.

Para configurar PAT se deve de acceder al dispositivo que se desea configurar, en el apartado de command line y utilizar los siguientes comandos. Cabe aclarar que el grupo de trabajo trabajo con solo una IPV4 adress con el fin que multiples Hosts usen solo una sola IP publica. Ahora bien los pasos para lograr esto son: el comando "ip nat inside source list 1 interface "puerto por el cual llegara la infromacion de los hosts" overload". Luego de este comando se devera de dar acceso a la red de la cual llegaran los host, e.j todos los host de guest se encuentran en la vlan guest, por lo cual se le devera de dar acceso a esta vlan, con el fin de que todos los host de esta red sea traducidos al llagar al dispositivo que se estya configurando. Esto con el comando "acces-list 1 permit "ip de la red" y la mascara de subred volteada o la WiLD CARD. El proceso se finaliza con: "interface "puerto de entrada" (e.j serial)", "ip nat inside" y "interface "puerto de salida" (e.j serial)", "ip nat outside". Una vez acadado, se devera de realizar el mismo proceso para todas aquellas redes que desea que la informacion de sus host sea traducidad.

### 3.3 Verificación General

#### 3.3.1 Verificacion routers y Switches

Para poder comprobar la correcta configuracion de los routers y switches se utilizo la funcionalidad de Command line Interface. Donde utilziando el comando "show running-config" se puede observar la confirguracion del mismo y comparar con la tabla de subneteo su correcto funcionamiento.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20SW3.png)
> Imagen - Verificacion SW

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20Router%20BOG.png)
> Imagen - Verificacion Router

#### 3.3.2 Verificación DHCP

Para comprobar el protocolo DHCP, se tuvo que revisar de manera detallada todos los dispositivos los cuales obtuvieron su infromacion de red por medio del mismo. Buscando que la infromacion proporcionada por el mismo fuera correcta y coherente con lo que se buscaba en la topologia de red. Buscando y comprobando sus IP's, que perteniecieran a las vlans correspodientes, la puerta de enlace fuera la indicada, al igual, queinformacion crucial como la mascara de red y mas informacion.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Verificacion%20DHCP%20PC4.png)
> Imagen - Verificacion DHCP

#### 3.3.3 Verificación asignación Vlans

Al buscar comprobar la correcta asignacion de las Vlans es totalemnte nesesario utilizar el comando "show vlans brief" en los switches dado que al utilizarlo podemos ver todas las vlans utilizadas/ asignadas a cada uno de ellos y como fueron aprendidas. A su vez, se deve de comprobar con la tabla de direccionamiento los puertos que debia de ser utilizados por cada una de ellas. Tambien, es prudente comprobar la informacion de direccionamiento ubicada en el servidor DHCP, dado que, es este el que brinda la informacion de dichas Vlans al resto de dispositivos. Por lo que si esta informacion esta mal desdde este isntante el resto de dispositivos tendra informacion erronea.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20VLans%20Sw7.png)
> Imagen - Verificacion Vlans SW

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DHCP.png)
> Imagen - Verificacion Vlans Servidor DHCP



#### 3.3.4 Verificación Conectividad Vlans

Si se quiere verificar la conectividad de las Vlans es nesesario utilizar el comando "ping" dado que este nos permite de manera rapida y concisa revisar si existe la cumunicacion en las Vlans. En primer lugar se revisa si dicha comunicacioon se puede lograr entre dispositivos de la misma Vlan.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20misma%20Vlan%20PC1-PC3.png)
> Imagen - Verificacion misma Vlan

Por otro lado, se uilizo el mismo proceso para comprobar la conexion entre dos dispositivos pertenecientes a otra Valan. Confirmando asi la correcta comunicacion y confirguracion de las mismas.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20diferente%20Vlan%20PC5-PC6.png)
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

Para verificar el correcta configuracion del MultiSW se deve de revisar meticulosanmente las vlans asignadas y los puertos troncales. Con esto se puede verficar que esta realizando su trabajo de manera correcta y no dando informacion erronea.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4ade0d2b87943942a87014f29d2cd249571feef/Verificacion%20MultiSW.png)
> Imagen - Verificacion Multilayer Switch Puertos troncales

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4ade0d2b87943942a87014f29d2cd249571feef/Verificacion%20MultiSW%202.png)
> Imagen - Verificacion Multilayer Switch Vlans

#### 3.3.8 Verificacion Protocolos

##### 3.3.8.1 Verificacion OSPF

Para verificar que se configuro de manera correcta el protocolo se devera utilizar el command line y por medio del comando "show running-config" y revisar la correcta asignacion de las redes.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/1b8e236a435f440060937b7e79e31413f2a2a23e/Verificacion%20OSPF.png)
> Imagen - Verificacion OSPF

##### 3.3.8.1 Verificacion NAT

Para verificar que se configuro de manera correcta el protocolo se devera utilizar el command line y por medio del comando  "show ip nat translations" para revisar las traducciones y cambios que han habido en la red

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/2b9c5bb18ebf0e6389af86935c7432997ab30c1a/Verificacion%20NAT.jpg)
> Imagen - Verificacion NAT



 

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



