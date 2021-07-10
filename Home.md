***
### Introducción a los aspectos básicos de Azure
***
## Introducción
Azure, es una nube de servicios computacionales los cuales te brindaran soluciones a tu empresa y/o negocio.
No obstante antes de ello, hay varios conceptos básicos que tenemos que tomar en cuenta respecto a la nube 
algunos de ellos son los siguientes:

* **Cómputo en la nube** 
> > En resumidas palabras es la entrega de servicios de cómputo a través de Internet. Es decir, el cliente en vez de invertir en TI (**Tecnología informática**), almacena su infraestructura fuera de sus instalaciones en un centro de datos mantenido por el proveedor del mismo servicio, en nuestro caso, Azure es un ejemplo de ello.
``

![](https://cdn3.adaptixnetworks.com/wp-content/uploads/antecedentes-computo-en-la-nube.png)

* **Azure**
> > Azure es un servicio de computo en la nube (como lo veíamos anteriormente) que nos entrega múltiples servicios informáticos en la nube, tales como **IaaS**,**PaaS**,**SaaS**, Inteligencia Artificial, App service, almacenamiento de páginas web, Bases de datos, entre muchos otros.

* **Alta disponibilidad**
> > La alta disponibilidad puede variar en cada proveedor, esto dependerá de su SLA (**Service Level Agreement** que al español sería traducido como **Acuerdo de Nivel de Servicio**), es decir puedes acceder 24/7 a las aplicaciones que se están ejecutando en la nube.

* **SLA o Nivel de Servicios**
> >  El SLA o Nivel de servicios es aquel acuerdo dado por el proveedor respecto al compromiso en un período determinado de tiempo. Es decir, hay SLA de 99.9% de servicio en Azure durante un año, por lo tanto el servicio tendrá que estar disponible un 99.99% durante el año acordado, si esté servicio excede el tiempo acordado podremos reclamar a Microsoft respecto a nuestros créditos, pero si se cae, crackea entre otras cosas, mientras estas ultimas situaciones mencionadas no excedan el tiempo acordado, no estamos en posición de reclamar a Microsoft nuestros créditos.

* **Tolerancia a fallos**
> > Microsoft siempre tendrá un respaldo de tus datos, por si en dado caso, un servidor o un centro de datos falla, no tengas ningún problema respecto a tus servicios, tanto que no notaras que uno de los centros ha fallado y podrás continuar con tus servicios de manera natural.


![](https://www.wnpower.net/mx/wp-content/uploads/sites/8/2018/06/failover.gif)

* **Agilidad**
> > Azure es una nube de autoservicio, es decir, lo único que tendrás que hacer, es aplicar los servicios con unos cuantos clicks y ajustarlos al instante dependiendo tus necesidades.**Ojo**, tú serás quién configure y administre las aplicaciones que se ejecuten en la nube, esto último es a lo que se refiere a autoservicio. 

* **Elasticidad** 
> > La elasticidad es una función auto-escalar, es decir, sí un día tenemos demasiado flujo dentro de nuestra pagina web, la elasticidad entrará en marcha para soportar este pequeño exceso de flujo de datos, sin embargo, no deja de tener un límite. Por otro lado, ya habiendo pasado el gran tráfico o flujo, los recursos podrán volver a su estado normal, sin estrés.

* **Ëscalabilidad vertical** 
> > La escalabilidad vertical consiste en el aumento de memoria RAM o CPU a una VM (Virtual Machine).

* **Escalabilidad horizontal**
> > Es cuando creamos replicas o instancias del mismo recurso.

* **CapEx**
> > Es aquel gasto invertido en la instalación de los servidores, mantenimiento, entre otras cosas. El CapEx se presenta principalmente en las nubes privadas.

* **Nube privada**
> > Como vimos y mencionamos anteriormente, el cliente o empresa invertirá únicamente en la instalación de los servidores y equipos de su nube privada, de la cual se hará responsable el mismo por los daños o inconvenientes de los equipos y/o servidores.

* **OpEx**
> > El gasto operativo, es distinto del CapEx, ya que este no se hace como un enorme gasto inicial, si no como un gasto que se va **operando** mes con mes, conforme se vallan administrando múltiples servicios. 

* **Nube Pública**
> > La nube es pública ya que cualquier persona puede acceder a ella. **Ojo**, esto no implica que cualquiera tenga acceso a tus datos o los de millones de personas en el mundo, si no que, cualquiera puede comprar servicios de terceros en la nube, como alguien como tu o yo, que puede acceder o rentar servicios de Azure.

* **Nube híbrida**
> > Es cuando hacemos la conexión de nuestra nube privada a la nube pública, Azure por ejemplo, esto para compartir datos, aplicaciones, entre otras cosas, y hacer más ágil el trabajo en las empresas en otras partes del mundo. Sin embargo, los datos de las personas, al menos por ciertas reglamentaciones, no pueden salir del país desde el cual se están subiendo, en el caso de México, el registro de datos como INE, Pasaportes entre otros tienen que permanecer dentro de las bases de datos del mismo país. 

* **IaaS**
> > Las IaaS, o Infrastructure as a Service, es un modelo de servicio de la nube, en la cual Microsoft se encarga únicamente de otorgarte la infraestructura para tu nube, tu te encargas de instalar todo el software o recursos que necesites, Microsoft solo se hará cargo del mantenimiento de redes y la seguridad física de los servidores.

* **PaaS**
> > Solamente te encargaras de realizar tu página, programa o aplicación, y listo, Microsoft (en nuestro caso) se encargara de las máquinas virtuales y los recursos de red. En pocas palabras, es un servicio de alojamiento.

* **SaaS**
> > El software, el gestionamiento de la base de datos, servicios, aplicaciones, etc. ya están listos, el usuario simplemente se encarga de introducir los datos y se encarga de ellos.