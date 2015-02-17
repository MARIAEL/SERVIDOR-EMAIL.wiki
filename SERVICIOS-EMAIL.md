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
El protocolo IMAP es un protocolo alternativo al de POP3, pero que ofrece más posibilidades:  

IMAP permite administrar diversos accesos de manera simultánea  
IMAP permite administrar diversas bandejas de entrada  
IMAP brinda más criterios que pueden utilizarse para ordenar los correos electrónicos  

Aunque pueda sonar algo confuso, POP es el protocolo de almacenamiento de email mientras que SMTP es el protocolo de envío y recepción.

Si hacemos una analogía con el correo postal, el protocolo SMTP sería el análogo al cartero o a los servicios de transporte de cartas. El o ella entrega y recoge el correo para transferirlo a otra localización.  
El protocolo POP3 y el protocolo IMAP serían como el buzón de correos de tu casa o un apartado postal. Es el sitio dónde el correo es enviado y dónde permanece hasta que el receptor está listo para leerlo. El correo saliente también puede ser puesto en el buzón de correo, es decir, los protocolos POP3 e IMAP también se utilizan para almacenar el correo enviado.  

*SMTP: el transporte de emails*

La inmensa mayoría de emails que viajan por internet lo hacen utilizando el estándar SMTP, un protocolo de transferencia. Aunque fue inventado a principios de la década de 1980, se considera un protocolo muy fiable, principal motivo por el que sigue siendo el más utilizado de forma casi universal. La mayoría de correos electrónicos enviados utilizando SMTP llegan rápido al receptor sin problemas.  

No obstante, SMTP presenta algunos inconvenientes ante eventos que no se tuvieron en cuenta cuándo se inventó, principalmente por ser problemas que no existían entonces y que no fueron anticipados. Por ejemplo, el protocolo SMTP no tiene forma de verificar si el remitente de un email es realmente quien dice ser. Si volvemos la vista a los años 1980, cuándo internet era utilizado por un selecto grupo de personas, principalmente en organismos gubernamentales y centros de docencia e investigación, esto no era un gran problema.  

A partir de los años 1990 la incapacidad de verificación del remitente comenzó a ser un problema importante y lo que ha permitido el continuo incremento del SPAM y otros usos malintencionados del email, como la transferencia de virus o el email spoofing (suplantación de identidad). Por ejemplo, un programa puede buscar en el buzón de email y enviar un virus como archivo adjunto a toda la lista de contactos de una persona en nombre de esa persona en la que los receptores confían. Se han realizado avances para mejorar la seguridad del estándar SMTP pero está aún muy lejos de ser verdaderamente seguro.  

*POP3 e IMAP: el almacenamiento y organización*  

El estándar **POP** es el protocolo utilizado para el almacenamiento y organización de los correos electrónicos. Se diseñó en 1984 con la idea de permitir a los usuarios tener acceso a un servidor de correo, recibir los mensajes y almacenarlos en una carpeta local del ordenador propio y poder desconectarse de internet para leer y escribir mensajes. La capacidad de estar offline para leer o escribir era realmente útil cuándo permanecer conectado a internet era caro y se pagaba por minutos de conexión. Actualmente la mayoría de servidores de correo utilizan POP3, la tercera versión del estándar POP que fue desarrollada en 1988, o el estándar IMAP.  

El protocolo **IMAP** es más moderno y ofrece más posibilidades que POP3. Por ejemplo, permite administrar varias bandejas de entrada, varios accesos a la vez o múltiples criterios de organización. 



##2.-Definir las características principales de los servidores de correo Microsoft Exchange, Exim, postfix, qmail y sendmail, teniendo en cuanta los siguientes aspectos:  

**Seguridad**  
**Rendimiento**  
**Sencillez configuración**  
**Interacción con bases de datos**  
**Integración con smtp**  
**Documentación disponible**  
**Tamaño comunidad**  





##3.-¿Qué son los webmail? Enumera los más conocidos.  


