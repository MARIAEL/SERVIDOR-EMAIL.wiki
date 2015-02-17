##1.-Diferencia entre SMTP y POP, POP3, IMAP características de cada uno, ventajas y desventajas, enlaces a páginas o vídeos de interés.  

**Diferencia entre SMTP y POP, POP3, IMAP**  

Existen tres estándares que utilizan actualmente la mayoría de servicios de correo electrónico (email).  
Estos son el SMTP, el POP3 y el IMAP.  

* El estándar SMTP son las siglas de Simple Mail Transfer Protocol (Protocolo Simple de Transferencia de Correo).   
El protocolo SMTP es el protocolo estándar que permite la transferencia de correo de un servidor a otro mediante una conexión punto a punto.  
Éste es un protocolo que funciona en línea, encapsulado en una trama TCP/IP. El correo se envía directamente al servidor de correo del destinatario.  

* POP es el acrónimo de Post Office Protocol (Protocolo de Oficina Postal). POP3 es la tercera versión desarrollada del estándar POP. 
El protocolo POP, como su nombre lo indica, permite recoger el correo electrónico en un servidor remoto (servidor POP). Es necesario para las personas que no están permanentemente conectadas a Internet, ya que así pueden consultar sus correos electrónicos recibidos sin que ellos estén conectados.  
El protocolo POP3 administra la autenticación utilizando el nombre de usuario y la contraseña. Sin embargo, esto no es seguro, ya que las contraseñas, al igual que los correos electrónicos, circulan por la red como texto sin codificar.    

* IMAP (Internet Message Access Protocol) es otro protocolo de almacenamiento más moderno que POP3 y con más posibilidades.  

Aunque pueda sonar algo confuso, POP es el protocolo de almacenamiento de email mientras que SMTP es el protocolo de envío y recepción.

Si hacemos una analogía con el correo postal, el protocolo SMTP sería el análogo al cartero o a los servicios de transporte de cartas. Entrega y recoge el correo para transferirlo a otra localización.  
El protocolo POP3 y el protocolo IMAP serían como el buzón de correos de tu casa o un apartado postal. Es el sitio dónde el correo es enviado y dónde permanece hasta que el receptor está listo para leerlo. El correo saliente también puede ser puesto en el buzón de correo, es decir, los protocolos POP3 e IMAP también se utilizan para almacenar el correo enviado.  

*SMTP: el transporte de emails*

La inmensa mayoría de emails que viajan por internet lo hacen utilizando el estándar SMTP, un protocolo de transferencia. Aunque fue inventado a principios de la década de 1980, se considera un protocolo muy fiable, principal motivo por el que sigue siendo el más utilizado de forma casi universal. La mayoría de correos electrónicos enviados utilizando SMTP llegan rápido al receptor sin problemas.  

No obstante, SMTP presenta algunos inconvenientes ante eventos que no se tuvieron en cuenta cuándo se inventó, principalmente por ser problemas que no existían entonces y que no fueron anticipados. Por ejemplo, el protocolo SMTP no tiene forma de verificar si el remitente de un email es realmente quien dice ser. 

A partir de los años 1990 la incapacidad de verificación del remitente comenzó a ser un problema importante y lo que ha permitido el continuo incremento del SPAM y otros usos malintencionados del email, como la transferencia de virus o el email spoofing (suplantación de identidad). Se han realizado avances para mejorar la seguridad del estándar SMTP pero está aún muy lejos de ser verdaderamente seguro.  

*POP3 e IMAP: el almacenamiento y organización*  

El estándar **POP** es el protocolo utilizado para el almacenamiento y organización de los correos electrónicos. Se diseñó en 1984 con la idea de permitir a los usuarios tener acceso a un servidor de correo, recibir los mensajes y almacenarlos en una carpeta local del ordenador propio y poder desconectarse de internet para leer y escribir mensajes. La capacidad de estar offline para leer o escribir era realmente útil cuándo permanecer conectado a internet era caro y se pagaba por minutos de conexión. Actualmente la mayoría de servidores de correo utilizan POP3, la tercera versión del estándar POP que fue desarrollada en 1988, o el estándar IMAP.  

El protocolo **IMAP** es más moderno y ofrece más posibilidades que POP3. 
Permite administrar varias bandejas de entrada, varios accesos a la vez o múltiples criterios de organización. 

Vídeo de interés: https://www.youtube.com/watch?v=v9MCuUW5pKs


##2.-Definir las características principales de los servidores de correo Microsoft Exchange, Exim, postfix, qmail y sendmail, teniendo en cuanta los siguientes aspectos:  


***Microsoft Exchange Server*** es un sistema de mensajería que incluye un servidor de correo, un programa de correo electrónico (cliente de correo electrónico) y aplicaciones de trabajo en grupo.  

Tiene dos *propósitos* principales:  
1.-Exchange Server soporta POP, IMAP, emails web, así como su propio cliente de correo Microsoft Outlook.  
2.-Exchange Server permite a los usuarios compartir información, ya sea a través de Outlook en sus escritorios o Outlook Web Access a través de un navegador web.  

***Exim (EXperimental Internet Mailer)*** es un agente de transporte de correo (Mail Transport Agent, usualmente MTA) desarrollado por la Universidad de Cambridge y puede ser utilizado en la mayoría de los sistemas Unix (entre ellos GNU/Linux).   
Se distribuye sin costo bajo la licencia GNU GPL por lo que es, además, software libre.  
Tiene una gran flexibilidad en los caminos que pueden seguir los mensajes según su origen y por presentar funcionalidades para control de spam, listas de bloqueo basados en DNS (DNSBL), virus, control de relay, usuarios y dominios virtuales y otros, que se configuran y mantienen en forma más o menos sencilla. El proyecto cuenta con buena documentación, ejemplos y recetas claras de “como hacer” determinadas tareas.  
En términos generales se destaca que no existen situaciones para las que Exim sea una opción incorrecta y en muchas situaciones se desempeña como la mejor opción.

***Postfix*** es un servidor de correo de software libre / código abierto, un programa informático para el enrutamiento y envío de correo electrónico, creado con la intención de que sea una alternativa más rápida, fácil de administrar y segura al ampliamente utilizado Sendmail.  

***qmail*** es un servidor de correo electrónico (SMTP) hecho para Unix. Utiliza el formato maildir para almacenar mensajes (un archivo por mensaje), eliminando varios problemas asociados al manejo del formato mbox. Qmail es distribuido como código fuente (sourcecode), escrito en lenguaje C.  

El programa está estructurado en módulos que se ejecutan de manera separada, añadiendo por ello un nivel extra de seguridad:  
Atiende las transacciones SMTP entrantes y pone los mensajes en la cola.  
Gestiona la cola, almacenando los mensajes e invocando a qmail-send.  
Inicia la entrega de mensajes en cola a los destinatarios locales o remotos.  
Envían los mensajes salientes a los servidores SMTP donde radican los destinatarios.  
Distribuye los mensajes entrantes a sus destinatarios locales.  

Qmail tiene reputación de ser muy seguro, además de rápido y eficiente.  

Sendmail es calificado de "inseguro", y con justa razón. Tiene una larga historia de "vulnerabilidades" que han conminado a algunos administradores a optar por soluciones supuestamente más seguras como postfix y qmail.  
Es "legendario", en el sentido que es una de las utilidades más antiguas de los sistemas Unix, se proporciona en prácticamente todas sus variantes (y también en Linux), es el servidor de email más utilizado a nivel mundial, y sorprendéntemente es a la vez una de las utilidades menos "dominadas" por los administradores debido a lo antes indicado así como a una muy deficiente documentación.  




**Seguridad**  
**Rendimiento**  
**Sencillez configuración**  
**Interacción con bases de datos**  
**Integración con smtp**  
**Documentación disponible**  
**Tamaño comunidad**  





##3.-¿Qué son los webmail? Enumera los más conocidos.  

Webmail, correo electrónico de sitio web, correo basado en web o correo web, es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.  

Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.  

La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.  

**Los principales servidores de webmail son:**  

hotmail  
gmail  
yahoo  

**Ventajas de webmail**  

Los mensajes pueden leerse, escribirse y enviarse desde cualquier lugar con un explorador y conexión a Internet.  
Los mensajes no tienen que descargarse al ordenador.  
Las cuentas de correo pueden crearse fácilmente, lo que permite crear cuentas para uso anónimo fácilmente.  

**Desventajas de webmail**  

El usuario tiene que estar conectado a Internet mientras lee y escribe los mensajes.  
Los servidores de webmail comerciales normalmente ofrecen espacio limitado para el almacenamiento de los mensajes y muestran propaganda en los mensajes.  
No se pueden guardar los mensajes en el disco duro.  
Cuando la conexión a Internet es lenta, puede ser difícil enviar los mensajes.  
Los mensajes enviados utilizando webmail son unas veinte veces más grandes, ya que el mensaje se envuelve en código html, por lo que hace más lento su uso.  


#4.- Formar 4 grupos, cada uno dará las razones a un cliente para elegir un servidor web y no otro.  

**VENTAJAS DE POSTFIX**  
1.- Puedes hacer configuraciones de forma que todos tus usuarios estén almacenados en una BD(mysql), de esta forma, evitas agujeros de seguridad al no tener que crear usuarios en tu sistema.  
2.- Fácil configuración de filtros antispam(spamassassin) y antivirus(clamav, y otros) y gratis.  
3.- Inmensa posibilidad de crear reglas para el envío/recepción de mail, lo que te permite aplicar mejor las políticas de seguridad de tu empresa.  
