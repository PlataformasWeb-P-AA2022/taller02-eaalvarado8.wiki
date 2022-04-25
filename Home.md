# Servicios en la nube de Amazon

Amazon posee una amplia gama de servicios en la nube, dentro de su mayoría existen varios que son muy destacados, por lo que se tratará de dar una visión de los más solicitados por su comunidad.

## Análisis

* *Amazon Athena:* es un servicio de consultas interactivo que facilita el análisis de datos en Amazon S3 con SQL estándar. Athena no tiene servidor, de manera que no es necesario administrar infraestructura y solo paga por las consultas que ejecuta.

Athena es sencillo de utilizar. Simplemente señale los datos en Amazon S3, defina el esquema y comience a realizar consultas con SQL estándar.

* *Amazon CloudSearch:* es un servicio administrado en la nube de AWS que facilita la configuración, la administración y el escalado rentables de una solución de búsqueda para su sitio web o aplicación.
Amazon CloudSearch soporta 34 idiomas y características de búsqueda populares, como resaltar, autocompletar y la búsqueda geoespacial.

* *Amazon OpenSearch Service (sucesor de Amazon Elasticsearch Service):* le permite realizar fácilmente análisis interactivo de registros, monitoreo de aplicaciones en tiempo real, búsqueda de sitios web y mucho más. OpenSearch es un conjunto de búsqueda y análisis distribuido de código abierto derivado de Elasticsearch. Amazon OpenSearch Service es el sucesor de Amazon Elasticsearch Service y ofrece las últimas versiones de OpenSearch y compatibilidad con 19 versiones de Elasticsearch (versiones 1.5 a 7.10), además capacidades de visualización con tecnología de OpenSearch Dashboards y Kibana (versiones 1.5 a 7.10).

## Integración de aplicaciones

* *AWS Step Functions:* es un servicio de flujos de trabajo visual y que requiere poco código que los desarrolladores usan para crear aplicaciones distribuidas, automatizar procesos de TI y empresariales y crear canalizaciones de datos y machine learning mediante servicios de AWS. Los flujos de trabajo administran los errores, los reintentos, la paralelización, las integraciones de servicios y la observabilidad para que los desarrolladores se puedan centrar en la lógica empresarial de mayor valor.

* *Amazon AppFlow:* es un servicio de integración completamente administrado que permite, con unos pocos clics y de manera segura, la transferencia de datos entre aplicaciones de software como servicio (SaaS), como Salesforce, SAP, Zendesk, Slack y ServiceNow, y servicios de AWS, como Amazon S3 y Amazon Redshift. Con AppFlow, puede ejecutar flujos de datos a escala empresarial y con la frecuencia que elija, de manera programada, en respuesta a eventos del negocio, o bajo demanda. Puede configurar capacidades de transformación de datos, como filtrado y validación, para generar datos enriquecidos y listos para usar como parte del flujo, sin pasos adicionales. 

* *Amazon EventBridge:* es un bus de eventos sin servidor que facilita la creación de aplicaciones basadas en eventos a escala mediante eventos generados por sus aplicaciones, aplicaciones integradas de software como servicio (SaaS) y servicios de AWS. EventBridge distribuye un flujo de datos generados en tiempo real a partir de fuentes de eventos, como Zendesk o Shopify, a destinos como AWS Lambda y otras aplicaciones SaaS. Puede configurar reglas de enrutamiento para determinar adónde enviar los datos a fin de crear arquitecturas de aplicaciones que reaccionen en tiempo real a las fuentes de datos con el publicador y el consumidor de eventos completamente desacoplados.

## Blockchain

* *Amazon Managed Blockchain:* es un servicio totalmente administrado que facilita la adhesión a redes públicas o la creación y administración de redes privadas escalables mediante el uso de los populares marcos de código abierto Hyperledger Fabric y Ethereum.

* *Amazon Quantum Ledger Database (QLDB):* es una base de datos de libro mayor completamente administrada en la que se proporciona un registro de transacciones transparente, inmutable y que se puede verificar mediante criptografía.

## Contenedores
* *Amazon Elastic Container Registry:* es un registro de contenedores completamente administrado que ofrece alojamiento de alto rendimiento, de modo que sea posible implementar imágenes de aplicaciones y artefactos de forma confiable en cualquier lugar.

* *Amazon Elastic Container Service (ECS):* es un registro de contenedores completamente administrado que ofrece alojamiento de alto rendimiento, de modo que sea posible implementar imágenes de aplicaciones y artefactos de forma confiable en cualquier lugar.

* *Amazon ECS Anywhere:* es una función de Amazon ECS que le permite ejecutar y gestionar con facilidad cargas de trabajo de contenedores en una infraestructura administrada por el cliente.

ECS Anywhere se basa en la facilidad y sencillez de Amazon ECS para brindar una herramienta y una experiencia de API consistentes en sus aplicaciones basadas en contenedores.

## Base de datos
* *Amazon DynamoDB:* es una base de datos NoSQL de clave-valor sin servidor y completamente administrada que está diseñada para ejecutar aplicaciones de alto rendimiento a cualquier escala. DynamoDB ofrece seguridad integrada, copias de seguridad continuas, replicación automatizada en varias regiones, almacenamiento de caché en memoria y herramientas de exportación de datos.

* *Amazon ElastiCache:* es un servicio de almacenamiento de caché en memoria completamente administrado que admite casos de uso flexibles y en tiempo real. Puede utilizar ElastiCache para el almacenamiento en caché, lo que acelera el rendimiento de la aplicación y la base de datos, o como un almacén de datos primario para los casos de uso que no requieren durabilidad, como los almacenes de sesión, las tablas de clasificación de juegos, el streaming y el análisis. ElastiCache es compatible con Redis y Memcached.

* *Amazon Neptune:* es un servicio de base de datos de gráficos rápido, fiable y completamente administrado que permite crear y ejecutar aplicaciones fácilmente.

## Servicios de frontend web y móviles

* *AWS Amplify:* es un conjunto de herramientas y características creadas específicamente para que los desarrolladores web y móviles de frontend puedan crear aplicaciones de pila completa en AWS de forma rápida y sencilla, con la flexibilidad de aprovechar la amplitud de los servicios de AWS a medida que sus casos de uso evolucionan. Con Amplify, puede configurar un backend de aplicaciones móviles y web, conectar la aplicación en cuestión de minutos, crear visualmente una interfaz de usuario frontend web y administrar el contenido de las aplicaciones fácilmente fuera de la consola de AWS. Envíe de manera más rápida y escale sin esfuerzo. No es necesario contar con experiencia en la nube.

* *Amazon API Gateway:* es un servicio completamente administrado que facilita a los desarrolladores la creación, la publicación, el mantenimiento, el monitoreo y la protección de API a cualquier escala. Las API actúan como la "puerta de entrada" para que las aplicaciones accedan a los datos, la lógica empresarial o la funcionalidad de sus servicios de backend. Con API Gateway, puede crear API RESTful y API WebSocket que permiten aplicaciones de comunicación bidireccional en tiempo real. API Gateway admite cargas de trabajo en contenedores y sin servidor, así como aplicaciones web.

* *Amazon Location Service:*  hace que sea más fácil para los desarrolladores agregar a las aplicaciones funcionalidades de ubicación sin comprometer la seguridad de los datos ni la privacidad del usuario.

Los datos de ubicación son un ingrediente vital en las aplicaciones actuales, ya que permiten capacidades que van desde el seguimiento de activos hasta el marketing basado en la ubicación. Sin embargo, los desarrolladores se enfrentan a importantes obstáculos a la hora de integrar las funciones de ubicación en sus aplicaciones. Esto incluye costos, compromisos de privacidad y seguridad, y un trabajo de integración tedioso y lento.

## Tecnología para videojuegos
* *Amazon GameLift:* es una solución de alojamiento de servidores para juegos dedicados que implementa, opera y escala servidores en la nube para juegos multijugador. Ya sea que busque una solución completamente administrada o una característica específica que necesite, GameLift aprovecha las capacidades de AWS para ofrecer la mejor latencia posible, tiempos de espera reducidos para los jugadores y el máximo nivel de ahorro.

## Machine Learning

* *IA aumentada de Amazon:* es un servicio de aprendizaje automático que facilita la creación de los flujos de trabajo necesarios para la revisión humana. Amazon A2I lleva la revisión humana a todos los desarrolladores al eliminar las tareas más arduas asociadas con la creación de sistemas de revisión humanos o la administración de un gran número de revisores humanos, sin importar que se ejecute o no en AWS.

* *Amazon CodeGuru:* es una herramienta para desarrolladores que proporciona recomendaciones inteligentes para mejorar la calidad del código e identificar las líneas de código más costosas de una aplicación. Integre CodeGuru en el flujo de trabajo de desarrollo de software para automatizar las revisiones de código durante el desarrollo de la aplicación y monitorear de manera continua el rendimiento de la aplicación en producción y proporcionar recomendaciones e indicaciones visuales sobre cómo mejorar la calidad del código y el funcionamiento de la aplicación, así como reducir el costo general.

* *Amazon Forecast:* es un servicio de pronóstico de series temporales basado en el machine learning (ML) y creado para el análisis de las métricas.

## Administración y control
* *Amazon CloudWatch:* es un servicio de monitoreo y observabilidad creado por desarrolladores, ingenieros de fiabilidad de sitios (SRE), administradores de TI, propietarios de productos e ingenieros de DevOps. CloudWatch proporciona datos e información procesable para que monitoree sus aplicaciones, responda a cambios de rendimiento que afecten a todo el sistema y optimice el uso de recursos. CloudWatch recopila datos operativos y de monitoreo en forma de registros, métricas y eventos. Se obtiene una vista unificada del estado operativo y una visibilidad completa de sus recursos, aplicaciones y servicios de AWS que se ejecutan en AWS y en las instalaciones. 

* *Amazon Managed Service for Grafana:* es un servicio completamente administrado para Grafana de código abierto desarrollado en colaboración con Grafana Labs. Grafana es una plataforma de análisis de código abierto que le permite consultar, visualizar, alertar y comprender sus métricas sin importar dónde se almacenen.

* *AWS Auto Scaling:* monitoriza sus aplicaciones y ajusta automáticamente la capacidad para mantener un desempeño predecible y estable al menor costo posible. Con AWS Auto Scaling, resulta sencillo configurar el escalado de aplicaciones para distintos recursos en varios servicios en cuestión de minutos. El servicio proporciona una interfaz de usuario simple y eficiente que permite crear planes de escalado para recursos, incluidas las instancias de Amazon EC2 y flotas de spot, las tareas de Amazon ECS, las tablas e índices de Amazon DynamoDB y las réplicas de Amazon Aurora. AWS Auto Scaling facilita el proceso de escalado con recomendaciones sencillas que le permiten optimizar el desempeño, los costos, o bien lograr un equilibrio entre ambos. 

## Servicios multimedia
* *Servicio de videos interactivos de Amazon: * es una solución de streaming en directo administrada que se puede configurar de manera rápida y sencilla. Además, es ideal para crear experiencias interactivas con videos. Envíe sus transmisiones en directo a Amazon IVS utilizando el software de streaming y el servicio hace todo lo que usted necesita para poner un video en directo de baja latencia a disposición de sus espectadores de todo el mundo, lo que le permite concentrarse en crear experiencias interactivas junto con el video en directo. Puede personalizar y mejorar la experiencia de la audiencia con facilidad a través de SDK de reproductor de Amazon IVS y de API de metadatos programadas, lo que le permite crear una relación más valiosa con sus espectadores en sus propios sitios web y aplicaciones.

* *Amazon Kinesis Video Streams: * acilita la transmisión segura de videos desde dispositivos conectados a AWS para tareas de análisis, aprendizaje automático (ML), reproducción y otros procesos. Kinesis Video Streams aprovisiona automáticamente y escala de manera elástica toda la infraestructura necesaria para incorporar datos de las transmisiones de vídeo de millones de dispositivos. Almacena, cifra e indexa de forma duradera datos de videos en transmisiones y permite obtener acceso a los datos mediante API fáciles de usar.

## Migración y transferencia
* *AWS Migration Hub:* es un destino único para la migración a la nube y la modernización, y le proporciona las herramientas necesarias para acelerar y simplificar su proceso con AWS. Probablemente esté proponiendo la nube dentro de su organización o creando un inventario controlado por datos de los activos de TI existentes. Quizás está planeando, ejecutando y haciendo un seguimiento de una cartera de aplicaciones que migran a AWS. O puede estar modernizando las aplicaciones que ya se ejecutan en AWS. En todos estos casos, Migration Hub puede ayudarlo en su proceso de transformación en la nube.
 
* *AWS Application Discovery Service:* ayuda a los clientes empresariales a planificar proyectos de migración al recopilar información sobre sus centros de datos locales.

La planificación de las migraciones de centros de datos puede conllevar miles de cargas de trabajo que con frecuencia tienen un profundo nivel de interdependencia. Los datos de uso de los servidores y el mapeo de dependencias son pasos importantes en las primeras fases del proceso de migración. AWS Application Discovery Service recopila y presenta datos de configuración, uso y comportamiento de sus servidores para ayudarle a entender mejor el funcionamiento de sus cargas de trabajo.

* *AWS Database Migration Service:* le ayuda a migrar las bases de datos a AWS de manera rápida y segura. La base de datos fuente permanece totalmente operativa durante la migración, lo que minimiza el tiempo de inactividad de las aplicaciones que dependen de ella. AWS Database Migration Service puede migrar datos hacia y desde la mayoría de las bases de datos comerciales de código abierto de uso más generalizado.

## Tecnología cuántica

* *Amazon Braket:* es un servicio de informática cuántica completamente administrado que se diseñó para ayudar a acelerar la investigación científica y el desarrollo de software para la informática cuántica.

* *Laboratorio de soluciones de Amazon Quantum:* le permiten trabajar con expertos líderes en computación cuántica, aprendizaje automático y computación de alto rendimiento. Los programas lo ayudan a investigar e identificar las aplicaciones más prometedoras de la computación cuántica para su negocio y prepararse para la tecnología cuántica. Los expertos de Amazon Quantum Solution Lab "trabajarán al revés" con usted para profundizar y aprender sobre la ciencia de la computación cuántica, desarrollar y comparar nuevos algoritmos y soluciones, y desarrollar la experiencia interna y las estrategias necesarias para preparar a su organización para el futuro de la computación cuántica. 

## Robótica

* *AWS RoboMaker:* es un servicio de simulación basado en la nube que permite a los desarrolladores de robótica ejecutar, escalar y automatizar la simulación sin necesidad de administrar ninguna infraestructura.

## Satélite

* *AWS Ground Station:* es un servicio completamente administrado que le permite controlar comunicaciones satelitales, procesar datos y ajustar la escala de sus operaciones sin tener que preocuparse por crear o administrar una infraestructura de estación terrestre propia. Los satélites se usan para una amplia variedad de casos de uso, incluidos los pronósticos meteorológicos, las imágenes de superficies, las comunicaciones y las transmisiones de videos. Las estaciones terrestres son la esencia de las redes satelitales globales.  

## Seguridad, identidad y conformidad

* *Amazon Cognito:* le permite incorporar de manera rápida y sencilla el registro, inicio de sesión y control de acceso de usuarios a sus aplicaciones web y móviles. Amazon Cognito cuenta con escalado para millones de usuarios y admite el inicio de sesión mediante proveedores de identidad social, como Apple, Facebook, Google y Amazon, así como con proveedores de identidad empresarial a través de SAML 2.0 y OpenID Connect.  

* *Amazon Detective:* facilita el análisis, la investigación y la rápida identificación de la causa raíz de posibles problemas de seguridad o actividades sospechosas. Amazon Detective recopila datos de registro de manera automática a partir de sus recursos de AWS y utiliza el aprendizaje automático, el análisis estadístico y la teoría de gráficos para crear un conjunto de datos vinculados que le permite llevar a cabo fácilmente investigaciones sobre la seguridad más rápidas y eficientes.

* *Amazon GuardDuty:* es un servicio de detección de amenazas que supervisa de manera continua sus cargas de trabajo y cuentas de AWS para detectar actividades maliciosas y envía hallazgos detallados de seguridad para su visibilidad y resolución.

## Almacenamiento

* *Amazon Elastic File System (EFS):* crece y se reduce automáticamente a medida que se agregan y eliminan archivos sin necesidad de administración o aprovisionamiento.

* *Amazon FSx for Windows File Server:* proporciona un almacenamiento compartido completamente administrado basado en Windows Server y ofrece una amplia gama de capacidades administrativas, de administración de datos y de acceso a ellos.

* *AWS Backup:* le permite centralizar y automatizar la protección de datos en distintos servicios de AWS y cargas de trabajo híbridas. AWS Backup ofrece un servicio rentable, completamente administrado y basado en políticas que simplifica aún más la protección de datos a escala. AWS Backup también contribuye a lograr el cumplimiento normativo y a que se cumplan las políticas empresariales en materia de protección de datos. Gracias a AWS Backup, junto con AWS Organizations, es posible implementar políticas de protección de datos de manera centralizada para configurar, administrar y controlar la actividad de copia de seguridad en todas las cuentas y los recursos de AWS de la organización.

## RV y RA
* *Amazon Sumerian:* transformará la experiencia y funcionalidad actuales para permitir a los clientes crear escenas con Babylon.js y publicarlas con AWS Amplify. El servicio de Amazon Sumerian ya no está aceptando nuevos clientes.