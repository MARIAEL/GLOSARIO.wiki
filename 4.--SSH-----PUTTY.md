#SSH  

SSH (Secure SHell, en español: intérprete de órdenes segura) es el nombre de un protocolo y del programa que lo implementa, y sirve para acceder a máquinas remotas a través de una red.  
Permite manejar por completo la computadora mediante un intérprete de comandos, y también puede redirigir el tráfico de X para poder ejecutar programas gráficos si tenemos ejecutando un Servidor X (en sistemas Unix y Windows).  

Además de la conexión a otros dispositivos, SSH nos permite copiar datos de forma segura (tanto archivos sueltos como simular sesiones FTP cifradas), gestionar claves RSA para no escribir claves al conectar a los dispositivos y pasar los datos de cualquier otra aplicación por un canal seguro tunelizado mediante SSH.  

#PUTTY  

PuTTY es un cliente SSH y Telnet con el que podemos conectarnos a servidores remotos iniciando una sesión en ellos que nos permite ejecutar comandos.  
El ejemplo más claro es cuando empleamos PuTTY para ejecutar comandos en un servidor VPS y así poder instalar algún programa o configurar alguna parte del servidor.   
El nombre PuTTY proviene de las siglas Pu: Port unique TTY: terminal type. Su traducción al castellano sería: Puerto único de tipo terminal.  

**Características de Putty**  

Es gratuito y de código abierto.  
Disponible para varias plataformas (Windows y Linux).  
Es una aplicación portable.  
Interfaz sencilla y manejable.  
Muy completo y ofrece una gran flexibilidad con multitud de opciones.  
Está en constante desarrollo.  

**Uso básico de PuTTY**  
Tras ejecutar PuTTY se nos muestra el apartado Session con las opciones básicas  

![](http://grabilla.com/0520f-91709120-46c2-429d-af20-04fa8e6522d2.png)

y tan sólo hay que:  
Introducir la IP o Hostanme del servidor remoto.  
Seleccionar el puerto (normalmente para conectar a través de SSH es el 22 por defecto).  
Seleccionar en connection type la opción SSH (ya suele venir marcada por defecto).  
Hacemos click en el botón Open.  
Puede que se nos muestre alguna advertencia, la cual aceptamos y tras unos segundos nos solicitará nuestro nombre de usuario y contraseña para iniciar sesión en el servidor remoto.  
Con esos pasos tan sencillos ya estaremos conectados con nuestro servidor remoto.