# Laboratorio de Redes y Comunicación de Datos #1

***

## 1. Introducción

Para el primer laboratorio del curso de Administración de Redes, se le asignó al grupo de trabajo realizar una topología de red donde se buscaba recordar los conocimientos previos vistos en el curso "Redes y Comunicación de Datos". Asimismo, se buscaba aplicar los conocimientos vistos a lo largo de la clase e investigados por el grupo de trabajo. Dicha topología debería ser construida y simulada en la herramienta Cisco Packet Tracer, se identificó que esta contaba con 3 redes LAN Siendo estas: "Intranet BOG", "Intranet MAD" y "LAN Servidores" conectadas entre sí por medio de una red WAN llamada "Internet". Finalmente, cabe destacar que el equipo realizó una revisión exhaustiva de los pasos, recomendaciones e instrucciones detalladas en la documentación proporcionada por el instructor para poder cumplir todos los objetivos del laboratorio y responder o solucionar todos los ítems que se buscaban lograr en este laboratorio.


***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez lograda la revisión de los requerimientos, instrucciones y recomendaciones, el grupo de trabajo decidió realizar un paso a paso y asignar ciertos roles en el grupo. Una vez logrado esto, se dispuso a desglosar la topología, identificando así todos los elementos con el propósito de poder organizarlos en la herramienta Cisco Packet Tracer, según la topología. Se decidió clasificar los elementos de red de manera similar a como se hacía en el curso anterior, dividiéndolos en dos grandes categorías.

La primera categoría consiste en la capa a la cual pertenecen, tomando en cuenta principalmente la capa 2 y la capa 3, o a partir de si son dispositivos intermedios o terminales. Los dispositivos que se identificaron y pertenecen a esta categoría son los siguientes: Cuatro PC's en la red "Intranet BOG" y otros cuatro en la red "Intranet MAD", lo que hace un total de 8 PC's. Además, hay cuatro impresoras, dos en cada una de las redes previamente mencionadas. También se encuentran cuatro IP Phones, dos de cada una de las redes. Los servidores son parte de los dispositivos terminales, por lo que en la topología se encuentran 3 servidores: 2 en la "LAN Servidores" y uno en la LAN "Intranet BOG".

La segunda categoría comprende los dispositivos intermedios, que están conformados por tres switches en la red "Intranet BOG", dos en la red "Intranet MAD" y uno en la red "LAN Servidores", lo que suma un total de 6 switches. Además, hay un multilayer switch en la red "Intranet MAD". Un router pertenece a la red "Intranet MAD", pero también a la red WAN, ya que está conectado, por un lado, mediante un cable FastEthernet y por el otro mediante un enlace serial a la WAN. Algo similar ocurre con un segundo switch que pertenece a dos redes LAN: la de los servidores y la de BOG, además de la red WAN. Por último, se cuentan con 4 routers que actúan como el enlace a Internet, es decir, forman parte de la red WAN que permite la conexión entre las diferentes redes LAN.


En la siguiente imagen (Imagen 1) los dispositivos terminales (u hosts) se identifican con un círculo de color rojo y los intermedios con un círculo de color azul.

![Imagen 1](https://github.com/Sloac21/WikiLab1/blob/a8ddf4b5ae8a6e6ea24bcb0748967448dce1648d/image_2023-08-17_224652287.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

Una vez que la topología de la red fue organizada y categorizada, el equipo de trabajo procedió a examinar y evaluar el sistema de cableado estructurado que había sido utilizado en laboratorios previos del curso de Redes. Debido a que se había empleado este cableado durante el transcurso del curso, fue simple ensamblar y detectar las modificaciones requeridas para adaptarlo a la topología actual. En primera instancia, el cableado estructurado implicaba establecer las conexiones desde las interfaces FastEthernet de las computadoras (PC) hasta los conectores de pared Jack 3. Una vez que se completó esta etapa, se establecieron conexiones desde los módulos PunchDown 3 hacia los módulos PunchDown en el PatchPanel B. Cabe destacar que este PatchPanel se ubicaba en el Rack 1, y las conexiones se llevaron a cabo utilizando cables de cobre. Para asegurar una disposición lógica y secuencial de los módulos PunchDown y un orden coherente en el cableado, el equipo de trabajo llevó a cabo un minucioso proceso, logrando que el número de monturas de pared "n" coincidiera con el número del módulo PunchDown "m". Estos números fueron asignados de derecha a izquierda en el PatchPanel. En consecuencia, se logró que la montura número 0 se conectara con el PunchDown número 0, siguiendo esta secuencia con todas las conexiones restantes. Para concluir, se establecieron las conexiones entre los racks utilizando los PatchPanels de interconexión (1, 2, 3 y 4). En la Tabla 1 que sigue, se presenta una representación visual de las conexiones descritas previamente.

![Tabla 1](https://github.com/Sloac21/WikiLab2/blob/7f627d941d85f8d9dfd2954aabe4fd760179d73b/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposición PunchDowns de PatchPannels de Interconexión.


Por último, pero no menos importante, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado, como se muestra en la siguiente Imagen 2.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topología

Para lograr armar la topología requerida para el laboratorio, se utilizó el documento proporcionado por el profesor, así como los conocimientos adquiridos en laboratorios anteriores. Esto permitió que al momento de construir la topología, ciertos procesos se nos facilitaran, agilizando así nuestro trabajo. Durante la construcción de la topología, se identificaron ciertos elementos como las redes mencionadas anteriormente, así como ciertas similitudes de la topología con otro laboratorio.


#### 2.3.1 Subneteo

La topología desarrollada por el grupo de trabajo contaba, como se ha mencionado antes, con 4 redes. Cada una de ellas con sus respectivos dispositivos y espacios de red y/o IP's. La información de direccionamiento sería una parte crucial para el correcto funcionamiento de la topología. Dicha información podía ser administrada de manera automática o manual, dependiendo de las funcionalidades o necesidades que se tuvieran para dicho dispositivo. Para la topología, en especial las interfaces de red de los nodos terminales, requerían ser configuradas por medio del protocolo DHCP. Ahora bien, las interfaces que no pertenecerían a este grupo serían los routers y los servidores. A estos se les asignaría su información de direccionamiento de manera manual con el fin de que cumplieran sus funciones en la topología.

Teniendo esto claro, es pertinente mencionar que para las redes y enlaces WAN fue necesario llevar un esquema de direccionamiento utilizando IPv4, considerando que en el documento proporcionado por el docente se encontraban ciertos espacios de direccionamiento para cada una de las redes. Para la red "Intranet BOG" se brindó el espacio: 172.16+X.0.0/16; para la red "Intranet MAD" se brindó el espacio 10.X.0.0/8; para la red "LAN Servidores" se dio: 161.130.1+X.0/24; por último, para la red WAN (Internet) se brindó el espacio: 191.90.X.0/24. De los espacios anteriormente mencionados, solo se nos brindó la información de que la red "LAN Servidores" debía tener 10 hosts. Además de esta, ninguna otra especificó el número de clientes necesarios para cada una de ellas. Por lo cual, el grupo de trabajo decidió analizar la funcionalidad de cada una de las redes con el fin de determinar un número idóneo de clientes para cada una de las redes.

Ahora bien, cabe aclarar que en las redes "Intranet BOG" e "Intranet MAD", respectivamente, contaban con 5 VLANs: VoIP, Guest, Internal, Server y ServerPool. Teniendo esto en cuenta, se consideró la posible funcionalidad de cada una de ellas y se les asignó un número de clientes. A las VLANs Guest e Internal se les asignaron 1000 clientes, mientras que a las otras tres VLANs (Server, VoIP y ServerPool) se les asignaron 250 clientes a cada una. Estos clientes serían utilizados para ambas redes intranet.

Para cumplir con los requerimientos mencionados anteriormente, se utilizó el Subneteo para cada uno de los espacios de direccionamiento. En primer lugar, se realizó el Subneteo de las redes Intranet, respectivamente. El grupo de trabajo, al asignar los clientes a cada una de las VLANs, tuvo en cuenta el futuro, pensando en la necesidad de tener ciertas direcciones adicionales en un futuro, ya sea por algún cambio en la red o alguna eventualidad en alguna de las redes. Para lograr esto, se utilizó la técnica de Subneteo aprendida en clase, donde se debía trabajar teniendo en cuenta el número de clientes de mayor a menor. El grupo de trabajo obtuvo tres subredes de 254 clientes y dos de 1022 clientes. Por lo cual, se decidió utilizar una máscara de subred variable. Teniendo en cuenta los clientes, se dispuso a calcular la máscara de subred necesaria para cada una de las subredes por medio de un cambio a binario, con el fin de construir el número de usuarios requeridos para las VLANs y realizar una operación sencilla una vez reservados los ceros necesarios. Una vez logrado esto, se debía buscar el incremento, este proceso consiste en tomar el valor del último dígito binario igual a 1 de la máscara de subred, contando de izquierda a derecha, obteniendo así el incremento a utilizar según nuestra máscara de subred obtenida.

Obteniendo así las siguientes subredes e intervalos: VLAN Guest 172.17.00-172.17.3.255 /22, VLAN Internal 172.17.4.0-172.17.7.255 /22, VLAN VoIP 172.17.8.0-172.17.8.255 /24, VLAN ServerPool 172.17.9.0-172.17.9.255, VLAN Native 172.17.10.0-172.17.10.255. Este mismo proceso se realizó de la misma manera para la "Intranet MAD" (revisar tabla de Subneteo).

Terminado el Subneteo de las redes Intranet, se realizó el proceso para el direccionamiento destinado a la red WAN. Este proceso, en comparación con el anterior, fue mucho más sencillo, ya que solo se tuvo que subdividir en 5 subredes: BOG-NET, NET-ISP, NET-ESP, ESP-ISP e ISP-BOG. No obstante, para obtener esos espacios, se utilizó una técnica distinta a la utilizada en el Subneteo de las Intranets. En este caso, en lugar de reservar ceros para el número de clientes, se reservaron algunos para el número de redes. Esto quiere decir que en lugar de ver cuántos dígitos binarios eran necesarios para escribir X número de clientes, se verificó con cuántos dígitos se podía escribir el número de redes necesarias, obteniendo así los intervalos y la máscara de subred (/30) para estas subredes (revisar tabla de Subneteo). Finalmente, para la red "LAN Servidores", el proceso fue aún más simple debido a que esta red solo contaba con 10 clientes. Y analizando el proceso realizado para las Intranets, el grupo pudo analizar el espacio de direccionamiento de LAN servidores y lograr de manera casi inmediata los intervalos y la máscara de subred que se debía utilizar.

Toda esta información, de los cuatro procesos realizados, se encuentra organizada e ilustrada en la Tabla de Subneteo (Imagen 3), construida a partir de los procesos mencionados anteriormente.


![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Subneteo.png)
> Imagen - Tabla de subneteo.


#### 2.3.2 Direccionamiento

Teniendo en cuenta el subneteo realizado, se decidió como grupo de trabajo crear una tabla de direccionamiento. El objetivo era tener a mano toda la información de direccionamiento de los dispositivos, VLAN y redes. De esta manera, en caso de problemas durante la configuración y revisión del proyecto, se contaría con un lugar donde se pudiera consultar de manera fácil y sencilla toda esta información.

En nuestra topología, se utilizaron espacios de red estáticos y otros variables. Los estáticos fueron configurados manualmente, mientras que los variables se establecieron a través del protocolo DHCP. La tabla de direccionamiento hace referencia a los dispositivos configurados mediante DHCP, con el propósito de identificar aquellos que fueron configurados manualmente y aquellos que obtuvieron su configuración "automáticamente".

Es importante mencionar las razones por las cuales ciertos dispositivos se configuraron manualmente y otros de manera variable. La configuración dinámica o variable de algunos dispositivos tiene sentido al considerar los dispositivos terminales (hosts) en esta red. En una red como la que se está implementando, es poco probable que haya tan pocos hosts como los que tenemos en nuestra topología. Una red intranet podría tener miles o incluso más hosts, lo cual hace que la configuración manual sea impracticable. Además, estos dispositivos tienden a cambiar, aumentar y desaparecer con el tiempo. Configurar manualmente cada nuevo host en la red sería impráctico y poco eficiente.

Es por esto que protocolos como el DHCP son importantes y eficientes, ya que asignan automáticamente la información de direccionamiento a los nuevos hosts que se conectan a la red, lo que permite utilizarlos casi de inmediato.

Por otro lado, la configuración estática se aplica a dispositivos intermedios como routers, switches e incluso servidores. Estos dispositivos suelen configurarse manualmente, puesto que su información tiende a ser constante y estática. Cambiar esta información con frecuencia sería innecesario y poco práctico. Tomemos como ejemplo el gateway predeterminado: muchos hosts comparten esta información, y si fuera variable, se requeriría actualizarla constantemente.

Imaginemos un servidor configurado manualmente. Sabemos que podemos acceder a él a través de su dirección IP. Sin embargo, si esta dirección cambiara, perderíamos acceso al servidor. Por ejemplo, si la dirección del servidor web cambiara constantemente, tendríamos que actualizarla constantemente en el servidor DNS, lo cual sería poco eficiente y práctico.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento.png)
> Imagen - Direccionamiento Intranet

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento%201.png)
> Imagen - Direccionamiento

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento%202.png)
> Imagen- Direccionamiento Internet

 
***

## 3. Configuración y Verificación.

### 3.1 Configuración Básica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, multilayer switch y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo (ver 2.3). Esta Configuración básica involucró asignar direcciones IP, máscaras de subred y puertos de enlace a los dispositivos. Como se indicó previamente, algunos dispositivos reciben esta información automáticamente a través del protocolo DHCP, mientras que otros requieren una configuración manual.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Router%20BOG.png)
> Imagen - Confirguracion Basica.

#### 3.1.1 Configuración básica switches y routers

Para llevar a cabo la configuración inicial de los switches, se accedió al apartado de "Command Line" y se introdujeron las instrucciones correspondientes para asignar un nombre, establecer la contraseña de modo privilegiado, configurar los accesos a la consola y vty, así como definir el mensaje del día. Las instrucciones específicas se encuentran detalladas en el material de estudio proporcionado por el profesor [2]. El procedimiento para los routers es idéntico al de los switches.


#### 3.1.2 Configuración Hosts

En ambas Intranets (BOG Y MAD) se configuraron servidores con el protocolo DHCP el cual permite que la configuración de los hosts sea casi inmediata. Por un lado, la configuración de los PC's es sencilla, ya que solo se debe de seleccionar la opción de DHCP en "Config, logrando así que el servidor haga su trabajo y se le asigne la información de direccionamiento de manera automática e inmediata. Por el lado de las impresoras, el proceso es muy similar al de los PC's, sin embargo, en este caso se debe de entrar al apartado de "Interface" y activar la opción de DHCP. Para los teléfonos...

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20PC1.png)
> Imagen - Confirguracion Basica hosts.


#### 3.1.3 Configuración Servidores

Para aquellos dispositivos que  se les fue asignada de manera manual la información de direccionamiento, se hizo uso de la tabla de subneteo para asignarle la información de cada uno de los dispositivos. Esto entrando al el apartado de "Config" y poniendo de manera manual la información teniendo en cuenta la tabla de subneteo en todo momento.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DNS.png)
> Imagen - Confirguracion Basica servidores

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DHCP.png)
> Imagen - Confirguracion Basica servidores


Con el fin de verificar la información puesta por DHCP se encontrara asignada de manera correcta, se verificó meticulosamente que se hubieran configurado la IP, máscara de subred, puerta de enlace de los dispositivos configurados de esta manera.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Basica%20Servidro%20DHCP%202.png)
> Imagen -  Asignacion IP mascara de subred y puerta de enlace.

#### 3.1.4 Configuración básica multilayer Switch

Para la configuración de este dispositivo, al ser uno nunca antes utilizado, se investigó la forma de utilizarlo y configurarlo. Este Switch es especial, ya que permite, o mejor dicho, se puede comportar como un router y un switch a la vez. Su configuración básica consiste en configurarlo igual que un switch normal. Es decir, configurando su información de direccionamiento, al igual, que en el command line agregar su nombre, contraseña, vty, entre otra información.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/3ba957153818e3dfc363739cf866f485f735ebe0/Config%20Basica%20MultiSW.png)
> Imagen - Configuracion Basica MultilayerSwitch



### 3.2 Configuración Avanzada y creación de Vlans

#### 3.2.1 Configuración Avanzada Servidores DHCP

Lograda la configuración básica de los servidores DHCP, se debe de proceder a activar los servicios DHCP en la puerta de enlace respectiva de cada una de las Intranets. Este proceso se hace a través del apartado de services, donde, a su vez, se deberán de añadir las Vlans respectivas de cada una de las redes. Siendo en "Intranet BOG" 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool) y en "Intranet MAD" otras 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool). Cada una de ellas debía de tener: puerta de enlace, DNS server, primera IP, mascará de sub red y número de usuarios.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DHCP.png)
> Imagen - Creacion y asignacion de Vlans Servidores

#### 3.2.2 Configuración Avanzada Lan servidores

Una vez se halla acabado la configuración básica de ambos servidores, se debe de activar los servicios de HTTP en el servidor Web. Accediendo al apartado de servicios del mismo y activando dichos servicios, pero también, desactivando los servicios de HTTPS. Hecho esta activación se podrá proceder a añadir los archivos necesarios para la observación y utilización de la página WEB creada (HTML, CSS e imágenes utilizadas).

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20Servidor%20WEB.png)
> Imagen - Configuracion Avanzada servidor WEB

De manera similar, finalizada dicha configuración, se puede dar paso a la configuración en el servidor de DNS. Consistiendo en ingresar a servicios y entrar o seleccionar a la opción DNS. Donde se le dará un nombre al dominio, en este caso msj.org las cuales son las iniciales del grupo de trabajo y se le asignara o más bien se le dará la IP del servidor Web.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DNS.png)
> Imagen - Configuracion Avanzada servidor DNS

#### 3.2.3 Configuración Avanzada Multilayer Switch

Para completar la configuración del Multilayer Switch, se deben de realizar diferentes pasos. El primero es creando las Vlans directamente en él. Esto se logra por medio de la comand line y los siguientes comandos: Config terminal, todos los nombres de la vlan e.j Vlan 40, luego de ser agregados toca agregar su información de direccionamiento por medio de int "nombre de la Vlan", Ip add "Ip que se desea asignar a la Vlan" y así para cada una de las vlans. Una vez acabado este proceso se deberá de asignar los puertos troncales, es decir, los puertos Gigabit. Esto se logra por medio de los siguientes comandos: int range gig1/0/1-3(utilizando este comando se pueden configurar los 3 puertos a la vez), luego por medio del comando "switchport trunk encapsulation dotlq, al igual que activar el modo de switch con sw mode trunk. Además de esta configuración se le debe de activar el Ip routing por medio del comando "Ip routing", al igual, que activar la interfaz conectada al router para que este sea el encargado de enrutar los paquetes.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/13980b916a6c7244dcd9a52e38f02a7123a7a353/Config%20Avanzada%20MultiSW.png)
> Imagen - Configuracion Avanzada servidor DNS

#### 3.2.4 Configuración Avanzada IP Phones

Una herramienta sumamente relevante dentro de una red empresarial son los Telefonos-IP, los cuales economisan costos mediante el uso de la red para llamadas de voz entre usuarios de la red. Para esto se realizo una configuracion avanzada que incluyo no solo la conexion de IP-Phone sino preparar todo el entorno, incluyendo switches, routers y servicios DHCP, para la utilizacion de esta herramienta. El primer paso consiste en la adecuacion de las interfaces de los switches a las que van conectadas los telefonos, mas especificamente se ejecuto el comando "switchport voice vlan40" dentro de las interfaces fa0/21-24. La configuracion en los routers representa un proceso considerablemente mas complejo. Este, comienza con la configuracion del servicio de telefonia utilizando "#Telephony-service" para seguidamente asignar el numero maximo de directorios y de telefonos que se van a soportar. Finalmente, se asigna alguna informacion basica de direccionamiento ademas del numero de linea que utilizara cada uno de los dispositivos.

Es importante recalcar que se debio configurar el servicio DHCP para asignar rutas variables a los dispotivos de la VLAN 40 (VOIP) dentro de los routers donde se realizo la configuracion explicada en el parrafo inmediatamente anterior, esto debido a distintos problemas en la asignacion del numero de linea. Esta dificultad se ve expresa en el numeral 4.



#### 3.2.5 Configuración protocolos

##### 3.2.5.1 Configuración Protocolo OSPF

Para este laboratorio fue pertinente configurar un protocolo, el cual fuera capaz de calcular la ruta más corta y eficiente. Esto se debe a que en la topología dada existen varios caminos para llegar al destino o dispositivo deseado. Por lo que, el grupo de trabajo, con el fin de optimizar y mejorar la eficiencia del laboratorio, utilizó el protocolo OSPF; siendo este "Open shortest path firts". Se seleccionó este protocolo por su eficiencia, su estabilidad, ya que es utilizado en redes de gran escala, su rápido funcionamiento y/o convergencia y no menos importante su capacidad de adaptabilidad a cambios en la topología.

Este protocolo se configuró en los routers, servidores y en el multilayer Switch. Su configuración consiste en entrar al command line de cada uno de ellos e ingresar al nivel (config#) y utilizar los siguientes comandos: router OSPF 1 donde debe de ingresar al siguiente apartado (config-router) si se estuviera configurando en el router. Una vez ingresado se deben de agregar los direcciones de los dispositivos conectados directamente al dispositivo que se está configurando. Por ejemplo, si se tuviera ana topología con 3 routers conectados entre sí, se deberá de agregar la dirección de los dos que se encuentran conectados. Utilizando el comando "network" seguido por la dirección Ip de uno de los dispositivos(imaginemos que se está configurando el router1, se debe de agregar la dirección del R2 y R3), a su vez se debe de poner la máscara de subred de la red agregada, sin embargo, esta se deberá de escribir de forma volteada. Esto es mayormente conocido como WILD CARD donde si la máscara de subred es 255.255.255.0 se deberá de escribir de la siguiente manera 0.0.0.255 (basicamente la negacion de la mascara) y para acabar el comando se debe de agregar "area 0". Se deberá ver de la siguiente manera: "network 191.90.1.18 0.0.0.255 area 0" este proceso se deberá de realizar para todas las redes y en los dispositivos seleccionados.

##### 3.2.5.2 Configuración Protocolo NAT

Otro protocolo que se volvió pertinente utilizar en el laboratorio, fue uno que permitiera la traducción de la información de direccionamiento de privada a pública. Esto dado que en las intranets dicha información es privada, sin embargo, si se desea ingresar a un servidor, o página web, es completamente necesario tener o ingresar con una dirección pública. Si no, no se podrá acceder a dichas páginas o dispositivos que se desean alcanzar. El protocolo que se utilizó fue el NAT, no obstante, se utilizó uno Dinámico, en especial uno conocido como PAT. Se seleccionó este protocolo dado que en el documento brindado por el docente, todos los espacios de red brindados, en especial los de las Intranets, eran espacios privados, no se dieron espacios públicos. A su vez, no sé específico cuál protocolo utilizar para esta traducción, por lo cual, en la investigación del equipo, el protocolo que más se adaptaba a nuestra problemática fue el PAT.

Para configurar PAT se debe de acceder al dispositivo que se desea configurar, en el apartado de command line y utilizar los siguientes comandos. Cabe aclarar que el grupo de trabajo con solo una IPV4 adress con el fin que múltiples Hosts usen solo una sola IP pública. Ahora bien, los pasos para lograr esto son: el comando "ip nat inside source list 1 interface "puerto por el cual llegara la información de los hosts" overload". Luego de este comando se deberá de dar acceso a la red de la cual llegaran los hosts, e.j todos los hosts de guest se encuentran en la vlan guest, por lo cual se le deberá de dar acceso a esta vlan, con el fin de que todos los hosts de esta red sean traducidos al llagar al dispositivo que se está configurando. Esto con el comando "acces-list 1 permit "ip de la red" y la máscara de subred volteada o la WiLD CARD. El proceso se finaliza con: "interface "puerto de entrada" (e.j serial)", "ip nat inside" e "interface "puerto de salida" (e.j serial)", "ip nat outside". Una vez acabado, se deberá de realizar el mismo proceso para todas aquellas redes que desea que la información de sus hosts sea traducida.

### 3.3 Verificación General

#### 3.3.1 Verificación routers y Switches

Para poder comprobar la correcta configuración de los routers y switches se utilizó la funcionalidad de Command line Interface. Donde utilizando el comando "show running-config" se puede observar la configuración del mismo y comparar con la tabla de subneteo su correcto funcionamiento.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20SW3.png)
> Imagen - Verificación SW

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20Router%20BOG.png)
> Imagen - Verificacion Router

#### 3.3.2 Verificación DHCP

Para comprobar el protocolo DHCP, se tuvo que revisar de manera detallada todos los dispositivos, los cuales obtuvieron su información de red por medio del mismo. Buscando que la información proporcionada por el mismo fuera correcta y coherente con lo que se buscaba en la topología de red. Buscando y comprobando sus IP's, que pertenecieran a las vlans correspondientes, la puerta de enlace fuera la indicada, al igual, que información crucial como la máscara de red y más información.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Verificacion%20DHCP%20PC4.png)
> Imagen - Verificación DHCP

#### 3.3.3 Verificación asignación Vlans

Al buscar comprobar la correcta asignación de las Vlans es totalmente necesario utilizar el comando "show vlans brief" en los switches dado que al utilizarlo podemos ver todas las vlans utilizadas/ asignadas a cada uno de ellos y como fueron aprendidas. A su vez, se debe de comprobar con la tabla de direccionamiento los puertos que debía de ser utilizados por cada una de ellas. También, es prudente comprobar la información de direccionamiento ubicada en el servidor DHCP, dado que, es este el que brinda la información de dichas Vlans al resto de dispositivos. Por lo que si esta información está mal desde este instante, el resto de dispositivos tendrá información errónea.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20VLans%20Sw7.png)
> Imagen - Verificación Vlans SW

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20servidor%20DHCP.png)
> Imagen - Verificación Vlans Servidor DHCP



#### 3.3.4 Verificación Conectividad Vlans

Si se quiere verificar la conectividad de las Vlans es necesario utilizar el comando "ping" dado que este nos permite de manera rápida y concisa revisar si existe la comunicación en las Vlans. En primer lugar, se revisa si dicha comunicación se puede lograr entre dispositivos de la misma Vlan.


![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20misma%20Vlan%20PC1-PC3.png)
> Imagen - Verificación misma Vlan

Por otro lado, se utilizó el mismo proceso para comprobar la conexión entre dos dispositivos pertenecientes a otra Vlan. Confirmando así la correcta comunicación y configuración de las mismas.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/8ede39ad1dd9d646654fc09a26efcda15a330af7/Verificacion%20diferente%20Vlan%20PC5-PC6.png)
> Imagen - Verificación diferente Vlan

#### 3.3.5 Verificación servidores WEB Y DNS

Para comprobar el funcionamiento de los servidores pertenecientes a la red "Lan de Servidores" se debe de ingresar a la página web (mcs.net) desde alguno de los PC. Esto de debe de hacer en el apartado de desktop--> Web Browser. Si se puede visualizar la página se puede concluir si correcto funcionamiento.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/062b6f31e0894721169730757beaa7dd490a1220/Verificacion%20servidor%20web.png)
> Imagen - Verificación servidores web y DNS


#### 3.3.6 Verificación acceso a página WEB

Con el fin de verificar que todos los hosts pueden acceder a la página WEB se debe de acceder a web browser y buscar la página web mcs.net y verificar que se abra de manera correcta.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/062b6f31e0894721169730757beaa7dd490a1220/Verificacion%20Web.png)
> Imagen - Verificación Pagina web desde PC


#### 3.3.7 Verificación Multilayer Switch

Para verificar la correcta configuración del MultiSW se debe de revisar meticulosamente las vlans asignadas y los puertos troncales. Con esto se puede verificar que está realizando su trabajo de manera correcta y no dando información errónea.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4ade0d2b87943942a87014f29d2cd249571feef/Verificacion%20MultiSW.png)
> Imagen - Verificación Multilayer Switch Puertos troncales

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4ade0d2b87943942a87014f29d2cd249571feef/Verificacion%20MultiSW%202.png)
> Imagen - Verificación Multilayer Switch Vlans

#### 3.3.8 Verificación Protocolos

##### 3.3.8.1 Verificación OSPF

Para verificar que se configuró de manera correcta el protocolo se deberá utilizar el command line y por medio del comando "show running-config" y revisar la correcta asignación de las redes.

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/1b8e236a435f440060937b7e79e31413f2a2a23e/Verificacion%20OSPF.png)
> Imagen - Verificación OSPF


Para verificar que se configuró de manera correcta el protocolo se usa el comando "ping" desde una PC de ESP al servidor web y revisar la correcta ejecución del comando.

![Imagen] (https://github.com/Sloac21/WikiLab1/blob/5bbe786b98ffe2de365c7940ea5893faa918bcb0/Verificacion%20OSPF%20Ping.png)
> Imagen - Verificación OSPF Ping

##### 3.3.8.2 Verificación NAT

Para verificar que se configuró de manera correcta el protocolo se deberá utilizar el command line y por medio del comando  "show ip nat translations" para revisar las traducciones y cambios que han habido en la red

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/2b9c5bb18ebf0e6389af86935c7432997ab30c1a/Verificacion%20NAT.jpg)
> Imagen - Verificación NAT

##### 3.3.8.3 Verificación Access List

Para verificar que se configuró de manera correcta el protocolo se deberá conectar al Web Server desde 2 PCs diferentes, una Interna y una de tipo Guest para ver que en las que no tienen acceso, se mostrara Timeout y en las que si tienen acceso se podra visualizar la pagina web.
 
![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4182c26453dddc9653de60fb2e75e1fc4023232/Verificacion%20AC%20ESP.png)
> Imagen - Verificación Access List ESP PC 7-8

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/d4182c26453dddc9653de60fb2e75e1fc4023232/Verificacion%20AC%20BOG.png)
> Imagen - Verificación ACCess List BOG PC 3-4



***
## 4. RESULTADOS Y ANÁLISIS

### 4.1 Responda a cada una de las preguntas, guías del diseño estructurado propuesto en clase y documente todo el proceso de desarrollo del esquema de direccionamiento IPv4 propuesto por su equipo y diligencie las tablas de subneteo y direccionamiento de la red empresarial.

El equipo optó por crear una tabla de direccionamiento con el fin de consolidar los detalles de dispositivos, VLAN y redes. Esta medida garantizaba disponer de un recurso accesible para consultar la información en caso de problemas durante la configuración y evaluación del proyecto.

En nuestra configuración topológica, empleamos espacios de red con diferentes características: estáticos y variables. Los primeros se configuraron manualmente, mientras que los segundos se definieron mediante el protocolo DHCP. La tabla de direccionamiento se enfocó en los dispositivos configurados vía DHCP, para distinguir entre los que se configuraron de forma manual y aquellos que recibieron su configuración de manera "automática".

Vale la pena destacar las razones detrás de esta elección de configuración. La asignación dinámica o variable tiene sentido para los dispositivos terminales que estan en la red. En un entorno como el que estamos implementando, es improbable que la cantidad de hosts sea tan limitada como en nuestra topología. En una red intranet típica, podría haber miles de hosts, lo cual hace que la configuración manual resulte inviable en esos casos. Además, estos dispositivos tienden a cambiar, aumentar y desaparecer con el tiempo por lo cual configurar cada host manualmente sería ineficaz y poco eficiente.

Esta es la razón por la que protocolos como DHCP son valiosos y eficientes, ya que asignan automáticamente la información de direccionamiento a los nuevos hosts que se conectan a la red, permitiendo su uso casi de inmediato. En contraste, la configuración estática se aplica a dispositivos intermedios como routers, switches e incluso servidores. Estos elementos se configuran comúnmente manualmente, debido a que su información suele ser constante y estática. 

Estas con las talas de Subneteo y Direccionamiento:

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Subneteo.png)
> Imagen - Tabla de subneteo.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento.png)
> Imagen - Direccionamiento Intranet

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento%201.png)
> Imagen - Direccionamiento

![Imagen](https://github.com/Sloac21/WikiLab1/blob/b6c326eb256f32f6551cfa27e0ee0ba46a957e52/Direccionamiento%202.png)
> Imagen- Direccionamiento Internet


### 4.2 Presente el  análisis  y  proceso de  configuración  de  los  servicios  de  red  requeridos para  el  correcto funcionamiento de la red empresarial.

En el taller propuesto se establecen dos categorías de dispositivos: terminales e intermedios. Los terminales incluyen PCs, impresoras e IP Phones en las redes "Intranet BOG" y "Intranet MAD", sumando un total de 8 PCs, 4 impresoras y 4 IP Phones. Además, hay 3 servidores en las redes "LAN Servidores" e "Intranet BOG". Por otro lado, los dispositivos intermedios abarcan 6 switches (3 en "Intranet BOG", 2 en "Intranet MAD" y 1 en "LAN Servidores"), un multilayer switch en "Intranet MAD", un router conectado a "Intranet MAD" y la red WAN, y 4 routers para la conexión a Internet.

La configuración implica asignar direcciones IP, máscaras de subred y puertos de enlace a los dispositivos mediante DHCP o configuración manual. Los servidores DHCP se configuran en las Intranets para una configuración inmediata de hosts. Los PC's y las impresoras también utilizan DHCP. Para configurar el switch especial, se investiga y se ajusta su información de direccionamiento. Luego, se activan los servicios DHCP en las puertas de enlace de las Intranets, configurando las Vlans respectivas con puertas de enlace, DNS, IP y máscara de subred.

Se activan los servicios HTTP en los servidores web y se añaden archivos para su visualización. El Multilayer Switch se configura creando Vlans, asignando direcciones IP e implementando puertos troncales. Se activa el enrutamiento IP y se conecta con el router para el enrutamiento de paquetes. Los Telefonos-IP se configuran en interfaces específicas de switches. Se opta por el protocolo OSPF para enrutamiento eficiente y se configura en routers, servidores y el Multilayer Switch.

Además, se utiliza NAT, especialmente PAT, para traducir direcciones privadas a públicas. Se emplea un solo IP público (la IP de la interfaz del router) y distintos puertos para múltiples hosts. La configuración PAT se realiza en el command line, permitiendo el acceso de hosts a través de interfaces específicas. Finalmente, el uso de los ACL para controlar y denegar o permitir el acceso de los distintos dispositivos a el servidor web. Este servicio se configuro en la interfaz de entrada dentro de los routers de BOGOTA y MADRID.


### 4.3 Compare el flujo bidireccional de datos generado al acceder al Servido Web por el puerto 80 y 443 desde los PC1 y PC6 utilizando un navegador Web. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.

Para comprobar el flujo bidireccional de datos al acceder a la pagina web de ambos Pc's es necesario utilizar la herramienta de simulación. Para que esta funcione se debe de comprobar la comunicación de cada uno de los Pc's con el servidor DNS. Una vez comprobado que si existe una comunicación entre ambas, se debera de acceder al apartado de "Web browser" y intentar acceder al dominio creado (msj.net).

### 4.3.1 Flujo bidireccional PC1-Pagina WEB


Al ser activada la herramienta de simulación e intentado ingresar al dominio se debera de poner play puediendo observar graficamente como el paquete de información se mueve a traves de la topologia, es en este momento donde se puede analizar el flujo bidireccional de los datos.

En primer lugar se puede observar como el PC1 crea un DNS querry y sera enviado a servidor DNS.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/FLujo%20bidireccional%20Pc1%201.png)
> Imagen- flujo bidireccional pc1-pagina web

Este usa su default gateway(en este caso SW2) para mandar el querry y dar comienzo al flujo de datos.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%202.png)
> Imagen- flujo bidireccional pc1-pagina web

El querry se mueve a traves de los Sw para poder llegar al Sw que le dara la salida de la red Intranet a la cual pertenece.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%203.png)
> Imagen- flujo bidireccional pc1-pagina web

El querry sale de la topologia y llega al Router_BOG donde se lee su informacion donde se saca su destino, el cual en este caso es el Sw de la "LAN de Servidores".

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%204.png)
> Imagen- flujo bidireccional pc1-pagina web

El querry llega al Sw que controla los servidores y lo manda al servidor DNS.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%205.png)
> Imagen- flujo bidireccional pc1-pagina web

El querry llega al servidor DNS para acceder al dominio y manda una respuesta.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%206.png)
> Imagen- flujo bidireccional pc1-pagina web

La respuesta se devuelve por el mismo camino el cual tomo el querry para llegar al servidor.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%207.png)
> Imagen- flujo bidireccional pc1-pagina web

La respuesta llega al PC1 y se le da acceso al HTML.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc1-Pagina%20web%208.png)
> Imagen- flujo bidireccional pc1-pagina web

### 4.3.2 Flujo bidireccional PC6-Pagina WEB

Al ser activada la herramienta de simulación e intentado ingresar al dominio se debera de poner play puediendo observar graficamente como el paquete de información se mueve a traves de la topologia, es en este momento donde se puede analizar el flujo bidireccional de los datos.


Se crea un querry en el Pc6 para acceder al servidor DNS.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%201.png)
> Imagen- flujo bidireccional pc6-pagina web

El querry a traves del Sw6 llega al multilayer switch para salir de la intranet.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%202.png)
> Imagen- flujo bidireccional pc6-pagina web

El querry sale de la intranet y llega al Router2_ESP el cual cambiara la Ip del PC6 de privada a publica y le dara paso al internet.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%203.png)
> Imagen- flujo bidireccional pc6-pagina web

El querry se desplaza por el internet llegando al Router_Bogota que le dara paso a la red "LAN Servidores".

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%204.png)
> Imagen- flujo bidireccional pc6-pagina web

El querry llega al servidor DNS para acceder al dominio y manda una respuesta.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%205.png)
> Imagen- flujo bidireccional pc6-pagina web

La respuesta se devuelve por el mismo camino el cual tomo el querry para llegar al servidor.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%206.png)
> Imagen- flujo bidireccional pc6-pagina web

La respuesta del servidor llega al Pc6.


![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%207.png)
> Imagen- flujo bidireccional pc6-pagina web

La respuesta llega al PC y se le da acceso al HTML.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%208.png)
> Imagen- flujo bidireccional pc6-pagina web

***
## 5. Retos y Recomendaciones del grupo de trabajo

Uno de los retos encontrados en el taller fue en el momento de hacer la configuración avanzada del Multilayer Switch, esto se debe a que en la internet solo se podía conseguir información parcial sobre el multiswitch, nos referimos a que si se encontraba la información para configuración de VLANs, la configuración de un puerto para enrutamiento, sin embargo, no se encontraban ejemplos concretos que aportaran información, ni en internet, ni en videos donde hagan ejemplos de uso de VLANs nativos, el uso del modelo especifico que se está usando en este taller, por lo cual se comenzó a experimentar, en lo cual se nos ocurrió la idea de combinar la información de configuración de un switch normal, por lo cual hicimos eso mismo, al cual después se le adicionó dos cosas, el primero siendo la activación de IP Routing, y segundo, se le configuró la interfaz o el puerto para hacer enrutamiento, con esos cambios en la cual se combinó información obtenida en clase, la cual era la configuración avanzada de un switch y combinarla con información obtenida en internet hizo que se lograra hacer que funcione el multilayer switch.

Otro reto encontrada fue en la configuración NAT, que es el proceso que se encarga de traducir las IPs privadas a públicas y viceversa. Lo ocurrido fue que al principio se configuró este servicio en el R1_BOG, pero se vio que ese router recibe mucha información de muchas  VLANs , por lo cual para que haya un buen funcionamiento de las VLANs, se tuvo que configurar sub interfaces, pero esas sub interfaces ocasionaron problemas con NAT porque estaba haciendo las traducciones de las direcciones, si no que estaban saliendo como si fueran la misma dirección pública, en vez de diferentes. Por lo cual, la solución con la que seguimos fue que se realizó dicho protocolo en el siguiente router, en este caso el ISP_BOG, al hacer la configuración de NAT en este router las direcciones y las traducciones funcionaron como debería, se vio la correcta traducción de direcciones privadas a públicas.

El ultimo reto encontrado fue con respecto al funcionamiento de los VOIPs, especificamente, al hacer la configuración de los mismos. A estos se les asignaba una dirección IP, pero no se les asignaba un número de línea, quedando en un estado de incomunicacion con los demas telefonos teniendo como resultado la imposibilidad de hacer llamadas con los VOIPs. Por esta razon se buscó información para solucionar esto, sin embargo al no conseguir la información requerida se decidio no usar el servidor DHCP para la asignacion de los dispositivos de la VLAN 40, sino usar los routers para proporcionar este servicio, al hacer dicho cambio, los VOIPs obtuvieron sus números de líneas, y gracias a ello se logro la correcta asignacion de informacion de direccionamiento y comunicacion entre ellos.

Finalmente, aunque de igual manera sumamente significativo, el equipo presenta diversas sugerencias para aquellas personas que deseen utilizar el presente informe en calidad de fuente de inspiración o manual en futuros proyectos. En un enfoque general, se recomienda abordar tareas similares con una meticulosa atención al detalle al momento de llevar a cabo adiciones o modificaciones en la configuración del marco de trabajo. Es crucial mantener una secuencia lógica, establecer conexiones coherentes entre los dispositivos y mantener un registro preciso de los datos gestionados, tales como direcciones IP, tablas de enrutamiento y Vlans. Estos procedimientos revisten una gran importancia, no solamente en términos de ahorro de tiempo valioso, sino también para facultar al equipo en la identificación de cada componente tanto en la estructura como en el proyecto, en caso de que surjan fallos o dificultades inesperadas. La eficiente organización de estos aspectos ha propiciado la rápida corrección o solución de cualquier problema o error en la configuración que pudiese emerger en el seno de la estructura.

***
## 6. Conclusiones

En resumen, la ejecución del proyecto final demostró ser exitosa. Las exigencias inherentes a la topología de red fueron satisfactoriamente atendidas, evidenciando un rendimiento apropiado. Además, dicha topología facilitó la intercomunicación de los dispositivos tanto dentro como fuera de sus respectivas redes. Las interrogantes presentadas en el documento por el profesor fueron abordadas con precisión, y los objetivos fijados por el equipo de trabajo fueron logrados de manera plenamente satisfactoria. La creación y configuración del Multilayer Switch, así como la implementación de los protocolos NAT y OSPF, junto con la correcta disposición de los VOIPs, se efectuaron exitosamente. Con ello, se logró establecer los distintos servicios requeridos por la topología, permitiendo la simulación y análisis minucioso de sus flujos de datos.

A pesar de los desafíos y obstáculos que se presentaron a lo largo del proyecto, el equipo de trabajo demostró su capacidad para superarlos y proponer soluciones eficaces y ágiles. Es importante destacar que el equipo de trabajo desea expresar su reconocimiento al material didáctico proporcionado y a las herramientas suministradas a lo largo del curso, elementos que jugaron un papel fundamental en la realización exitosa de este proyecto. Especialmente, se hace mención al curso "Cisco Networking Essentials", el cual brindó un conjunto amplio de herramientas, conocimientos y estrategias que resultaron vitales para abordar este tipo de proyectos de manera más efectiva y eficiente.

***

***
## 7. Referencias



