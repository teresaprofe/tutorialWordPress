# Tutorial de WordPress

Dec 16, 2026 · @Profesora Teresa

**Índice**

- [Presentación](#presentación)
- [Unidad 1. Conocimientos previos y herramientas](#unidad-1-conocimientos-previos-y-herramientas)
  - [Webs estáticas y dinámicas](#webs-estáticas-y-dinámicas)
  - [Las piezas que necesita una web con WordPress](#las-piezas-que-necesita-una-web-con-wordpress)
  - [Las tres formas de ampliar WordPress](#las-tres-formas-de-ampliar-wordpress)
  - [La comunidad de WordPress](#la-comunidad-de-wordpress)
- [Unidad 2. Contratar el hosting y el dominio](#unidad-2-contratar-el-hosting-y-el-dominio)
  - [Tipos de alojamiento web](#tipos-de-alojamiento-web)
  - [El dominio](#el-dominio)
  - [Conectar dominio y hosting: DNS](#conectar-dominio-y-hosting-dns)
  - [Primeros pasos en un hosting nuevo](#primeros-pasos-en-un-hosting-nuevo)
  - [Entorno de prácticas en el aula](#entorno-de-prácticas-en-el-aula)
- [Unidad 3. WordPress como CMS](#unidad-3-wordpress-como-cms)
  - [Qué es un CMS](#qué-es-un-cms)
  - [Cómo funciona por dentro](#cómo-funciona-por-dentro)
  - [WordPress.org frente a WordPress.com](#wordpressorg-frente-a-wordpresscom)
  - [Requisitos del servidor](#requisitos-del-servidor)
  - [Instalación automática](#instalación-automática)
  - [Instalación manual](#instalación-manual)
- [Unidad 4. Conociendo WordPress](#unidad-4-conociendo-wordpress)
  - [El escritorio y su menú](#el-escritorio-y-su-menú)
  - [El editor de contenidos](#el-editor-de-contenidos)
  - [Autoguardado, borradores y revisiones](#autoguardado-borradores-y-revisiones)
  - [Entradas y páginas](#entradas-y-páginas)
  - [Categorías y etiquetas](#categorías-y-etiquetas)
  - [Medios](#medios)
  - [Comentarios](#comentarios)
  - [Apariencia y Plugins](#apariencia-y-plugins)
  - [Usuarios y roles](#usuarios-y-roles)
  - [Herramientas y Ajustes](#herramientas-y-ajustes)
- [Unidad 5. Configuración básica de WordPress](#unidad-5-configuración-básica-de-wordpress)
  - [Detalles importantes](#detalles-importantes)
- [Unidad 6. Temas y plantillas para WordPress](#unidad-6-temas-y-plantillas-para-wordpress)
  - [Tipos de tema](#tipos-de-tema)
  - [Dónde conseguir temas](#dónde-conseguir-temas)
  - [Precauciones](#precauciones)
  - [Instalar un tema](#instalar-un-tema)
  - [El menú Apariencia](#el-menú-apariencia)
  - [Hello Elementor + Elementor](#hello-elementor--elementor)
- [Unidad 7. Plugins para WordPress](#unidad-7-plugins-para-wordpress)
  - [Tipos de plugins](#tipos-de-plugins)
  - [Dónde conseguirlos](#dónde-conseguirlos)
  - [Cómo elegir un plugin](#cómo-elegir-un-plugin)
  - [Instalar un plugin](#instalar-un-plugin)
  - [Después de activarlo](#después-de-activarlo)
- [Unidades 8 y 9. Maquetadores visuales y Elementor](#unidades-8-y-9-maquetadores-visuales-y-elementor)
  - [Por qué Elementor](#por-qué-elementor)
  - [Qué incluye Elementor gratuito](#qué-incluye-elementor-gratuito)
  - [Instalación y primeros ajustes](#instalación-y-primeros-ajustes)
  - [Editar una página con Elementor](#editar-una-página-con-elementor)
  - [La interfaz del editor](#la-interfaz-del-editor)
  - [La estructura: contenedores y widgets](#la-estructura-contenedores-y-widgets)
  - [Atajos de trabajo](#atajos-de-trabajo)
  - [Diseño responsive](#diseño-responsive)
  - [Ajustes y estilos globales](#ajustes-y-estilos-globales)
  - [Plantillas y template kits](#plantillas-y-template-kits)
  - [Addons](#addons)
- [Unidades 10 y 11. Crear una web y un blog con Elementor](#unidades-10-y-11-crear-una-web-y-un-blog-con-elementor)
  - [Flujo de trabajo](#flujo-de-trabajo)
  - [Elementos comunes: cabecera y pie](#elementos-comunes-cabecera-y-pie)
  - [Las páginas](#las-páginas)
  - [Otros elementos](#otros-elementos)
  - [El blog](#el-blog)
- [Unidad 12. Plugins y últimos detalles: puesta en producción](#unidad-12-plugins-y-últimos-detalles-puesta-en-producción)
  - [Abrir la web al público](#abrir-la-web-al-público)
  - [Velocidad de carga](#velocidad-de-carga)
  - [Seguridad](#seguridad)
  - [Copias de seguridad](#copias-de-seguridad)
  - [SEO básico](#seo-básico)
  - [Lista de comprobación antes de publicar](#lista-de-comprobación-antes-de-publicar)
- [Unidad 13. Tienda online con WooCommerce](#unidad-13-tienda-online-con-woocommerce)
  - [Antes de empezar](#antes-de-empezar)
  - [Instalación y asistente](#instalación-y-asistente)
  - [Productos](#productos)
  - [Pagos](#pagos)
  - [Envíos](#envíos)
  - [Impuestos](#impuestos)
  - [Pedidos](#pedidos)
  - [Cuentas de cliente y privacidad](#cuentas-de-cliente-y-privacidad)
  - [Obligaciones legales en España](#obligaciones-legales-en-españa)
  - [Rendimiento y seguridad](#rendimiento-y-seguridad)
  - [Lista de comprobación antes de abrir la tienda](#lista-de-comprobación-antes-de-abrir-la-tienda)
- [Glosario](#glosario)
- [Preguntas de repaso](#preguntas-de-repaso)

## Presentación

Este tutorial recoge la teoría necesaria para empezar a crear y administrar sitios web con WordPress, siguiendo los 12 capítulos del *Curso de WordPress* de Álvaro Fontela, más una unidad propia sobre tiendas online con WooCommerce. Está pensado para alumnado de formación profesional sin experiencia previa en WordPress: cada unidad explica los conceptos, el vocabulario y el porqué de cada herramienta, y deja la parte práctica para el aula.

**Al terminar, el alumnado será capaz de:**

- Explicar qué es un CMS y qué piezas necesita una web (hosting, dominio, base de datos, WordPress).
- Instalar WordPress de forma automática y manual.
- Administrar contenidos: entradas, páginas, medios, comentarios, usuarios y roles.
- Configurar los ajustes básicos, instalar y elegir temas y plugins con criterio.
- Maquetar páginas con un constructor visual (Elementor) y montar un blog.
- Dejar la web lista para producción: velocidad, seguridad, copias de seguridad y SEO básico.
- Montar una tienda online con WooCommerce: productos, pagos, envíos, impuestos y pedidos.

## Unidad 1. Conocimientos previos y herramientas

Hoy no hace falta saber programar para crear una web profesional: WordPress, junto con temas, plugins y constructores visuales, permite montar sitios completos con poca o ninguna línea de código. Eso sí, dominarlo requiere práctica, y conviene empezar por webs sencillas antes de abordar proyectos complejos.


### Webs estáticas y dinámicas

| Tipo | Qué la caracteriza | Ejemplos |
| --- | --- | --- |
| Sencilla o “estática” | Contenido que cambia poco; el visitante sobre todo lee | Web corporativa, web personal, blog |
| Dinámica o compleja | El contenido depende del usuario y de sus acciones | Tienda online (WooCommerce), área de socios, campus |

En sentido técnico, toda web hecha con WordPress es dinámica, porque las páginas se generan con PHP a partir de la base de datos. La distinción anterior se refiere a la complejidad funcional del sitio.

### Las piezas que necesita una web con WordPress

1. **Hosting o alojamiento web**: espacio en un servidor conectado a Internet 24 horas, ubicado en un centro de datos (CPD) con energía y conexiones redundantes. “Hosting” y “alojamiento web” son sinónimos.
2. **Dominio**: el nombre de la web en Internet (por ejemplo, `miweb.es`). Funciona como una agenda: el sistema DNS traduce ese nombre a la dirección IP del servidor. Se registra por periodos, normalmente anuales.
3. **WordPress**: el software que se instala en el hosting y gestiona la web.
4. **Un navegador**: no hace falta instalar nada en el ordenador para trabajar; todo se administra desde el navegador, incluso desde una tableta, aunque para maquetar es mucho más cómodo un ordenador.

También se puede instalar WordPress en un servidor local (en el propio ordenador). Es ideal para aprender y hacer pruebas, pero no sirve para publicar: la web solo es visible desde esa máquina.

### Las tres formas de ampliar WordPress

| Pieza | Qué aporta | Ejemplo |
| --- | --- | --- |
| **Tema** (theme o plantilla) | El aspecto visual: diseño, tipografías, colores, estructura | Twenty Twenty-Five, Hello Elementor, Astra |
| **Plugin** | Funcionalidades nuevas | Formularios, tienda online, copias de seguridad, SEO |
| **Constructor visual** (pagebuilder o maquetador) | Diseñar páginas arrastrando y soltando elementos, viendo el resultado al momento | Elementor, el editor de bloques de WordPress |

Un constructor visual como Elementor es, técnicamente, un plugin; se trata aparte porque cambia por completo la forma de diseñar.

### La comunidad de WordPress

WordPress es software libre (licencia GPL) y lo desarrolla una comunidad mundial de voluntarios y empresas. Esa comunidad mantiene los repositorios oficiales de temas y plugins, la documentación, los foros de soporte y organiza eventos presenciales: **Meetups** locales y **WordCamps** (congresos). Es una de las grandes ventajas de WordPress: casi cualquier problema ya lo ha resuelto alguien antes.

**Nota para el aula.** Este es buen momento para hacer ver al alumnado que en la jerga profesional se mezclan términos en inglés y español (theme/tema, dashboard/escritorio, post/entrada). El glosario del final recoge las equivalencias.

## Unidad 2. Contratar el hosting y el dominio

Para una web pequeña o mediana con WordPress basta un hosting compartido o un hosting gestionado para WordPress, normalmente contratado en un pack junto con el dominio. El tipo de hosting se elige por el tráfico esperado, el control técnico que se necesita y el presupuesto.

### Tipos de alojamiento web

| Tipo | Cómo funciona | Cuándo usarlo |
| --- | --- | --- |
| Compartido | Muchos clientes comparten los recursos de un mismo servidor | Webs pequeñas, blogs, primeros proyectos |
| WordPress gestionado | Hosting optimizado para WordPress; el proveedor se ocupa de actualizaciones, caché y copias | Quien quiere despreocuparse de la parte técnica |
| VPS (servidor privado virtual) | Una máquina virtual con recursos reservados y acceso de administrador | Webs con más tráfico o necesidades especiales; exige saber administrar Linux |
| Dedicado | Un servidor físico entero para un cliente | Proyectos grandes |
| Cloud | Recursos que se amplían o reducen según la demanda (AWS, Google Cloud, Azure…) | Tráfico variable, proyectos que crecen |

**Qué mirar al contratar:** versión de PHP y de base de datos, espacio en disco (preferiblemente SSD/NVMe), certificado SSL incluido, copias de seguridad, cuentas de correo, ubicación de los servidores (mejor cerca del público de la web) y calidad del soporte.

### El dominio

- **Partes**: en `www.miweb.es`, `miweb` es el nombre elegido, `.es` es la extensión o TLD (dominio de primer nivel) y `www` es un subdominio.
- **Tipos de extensión**: genéricas (`.com`, `.org`, `.net`), territoriales (`.es`, `.eu`, `.cat`) y nuevas genéricas temáticas (`.shop`, `.blog`, `.online`).
- **Elegirlo**: corto, fácil de pronunciar y escribir, sin guiones si es posible. Para un público español, `.es` o `.com` son las opciones habituales.
- **Registro**: el dominio no se compra, se alquila a un registrador por periodos (normalmente un año) y hay que renovarlo. Si caduca, cualquiera puede registrarlo.

### Conectar dominio y hosting: DNS

El sistema DNS asocia el nombre de dominio con la IP del servidor. Los registros más habituales son:

| Registro | Para qué sirve |
| --- | --- |
| A | Apunta el dominio a una dirección IPv4 |
| AAAA | Igual, para IPv6 |
| CNAME | Hace que un nombre sea alias de otro (por ejemplo, `www` → `miweb.es`) |
| MX | Indica qué servidor recibe el correo del dominio |

Cuando el dominio y el hosting se contratan juntos, el proveedor configura las DNS automáticamente. Los cambios de DNS pueden tardar unas horas en propagarse.

### Primeros pasos en un hosting nuevo

- Acceder al **panel de control** del hosting (cPanel, Plesk o uno propio del proveedor).
- Activar el **certificado SSL** (suele ser gratuito, de Let’s Encrypt) para que la web funcione con `https://`.
- Localizar las herramientas clave: gestor de archivos, bases de datos, cuentas FTP/SFTP, correo y copias de seguridad.

### Entorno de prácticas en el aula

Para aprender no hace falta contratar nada. Hay tres opciones habituales:

- **Servidor local**: XAMPP, Local o contenedores Docker en el propio ordenador.
- **WordPress Playground**: WordPress completo que funciona dentro del navegador, sin instalar nada. Útil para demostraciones rápidas; no guarda el trabajo de forma permanente salvo que se exporte.
- **Nube (AWS Academy)**: una instancia EC2 con Linux, Apache, PHP y MySQL/MariaDB (pila LAMP). Simula un VPS real y permite practicar la instalación manual de la unidad 3. Conviene tener en cuenta que la IP pública de la instancia puede cambiar al reiniciar el laboratorio; como WordPress guarda la dirección del sitio en la base de datos, se recomienda usar una IP elástica si el laboratorio lo permite, o actualizar la dirección tras cada reinicio.

## Unidad 3. WordPress como CMS

WordPress es un CMS (sistema de gestión de contenidos): un programa que separa el contenido de la web del diseño y permite publicar sin tocar código. Es el CMS más usado del mundo, y se instala en un servidor que tenga PHP, una base de datos MySQL o MariaDB y un servidor web.

### Qué es un CMS

Un CMS guarda los contenidos (textos, imágenes, usuarios, ajustes) en una base de datos y los muestra a través de plantillas. Así, quien escribe no necesita saber HTML y quien diseña puede cambiar el aspecto sin rehacer los contenidos. Otros CMS conocidos son Joomla, Drupal o PrestaShop (tiendas); y hay creadores de webs cerrados como Wix o Squarespace, que no se instalan en un servidor propio.

### Cómo funciona por dentro

- **PHP**: lenguaje en el que está escrito WordPress. Se ejecuta en el servidor y genera el HTML que recibe el navegador.
- **Base de datos** (MySQL o MariaDB): guarda entradas, páginas, usuarios, comentarios y ajustes.
- **Archivos**: el núcleo de WordPress (carpetas `wp-admin` y `wp-includes`), la carpeta `wp-content` (temas, plugins y archivos subidos) y el archivo de configuración `wp-config.php`, que contiene los datos de conexión a la base de datos.

Regla práctica: nunca se modifica el núcleo. Todo lo personalizado vive en `wp-content`, por eso las actualizaciones no borran el trabajo.

*Diagram: WordPress genera cada página al momento a partir de la base de datos (Recorrido de una visita a una web con WordPress · 6 pasos)*

Cada visita sigue este recorrido: el dominio se traduce a una IP, el servidor ejecuta WordPress, WordPress consulta la base de datos y devuelve al navegador una página HTML. La caché (unidad 12) sirve para saltarse los pasos 4 y 5 en las visitas repetidas.

### WordPress.org frente a WordPress.com

|  | WordPress.org | WordPress.com |
| --- | --- | --- |
| Qué es | El software libre, que se descarga e instala en un hosting propio | Un servicio comercial que aloja webs con WordPress |
| Hosting | Lo contrata el usuario | Incluido |
| Control | Total: cualquier tema, plugin o cambio | Limitado según el plan |
| Coste | Software gratuito; se paga hosting y dominio | Plan gratuito limitado y planes de pago |

En este curso se trabaja siempre con **WordPress.org**.

### Requisitos del servidor

Según la [página oficial de requisitos](https://wordpress.org/about/requirements/), WordPress recomienda:

- PHP 8.3 o superior.
- MariaDB 10.11 o superior, o MySQL 8.4 o superior.
- Servidor web Apache (con el módulo `mod_rewrite`) o Nginx.
- Soporte HTTPS.

WordPress todavía funciona con versiones más antiguas (desde la versión 7.0 el mínimo absoluto es PHP 7.4), pero no es recomendable porque esas versiones ya no reciben parches de seguridad.

### Instalación automática

Casi todos los hostings incluyen un instalador (Softaculous, Installatron o uno propio). Basta con elegir el dominio, el idioma, el nombre del sitio y los datos del administrador: el instalador crea la base de datos y copia los archivos. Es la vía habitual en un hosting compartido.

### Instalación manual

Es la que hay que saber hacer cuando no hay instalador (por ejemplo, en un VPS o en una instancia en la nube). Los pasos son:

1. Descargar WordPress desde wordpress.org (o `es.wordpress.org` para la versión en español).
2. Crear una **base de datos** vacía y un **usuario** de base de datos con permisos sobre ella.
3. Subir los archivos al servidor, a la carpeta pública de la web, por SFTP o con el gestor de archivos.
4. Abrir el dominio en el navegador y lanzar el asistente: se introducen el nombre de la base de datos, el usuario, la contraseña, el servidor (normalmente `localhost`) y el prefijo de tablas. El asistente genera `wp-config.php`.
5. Indicar el título del sitio, el usuario administrador, su contraseña y el correo.

**Buenas prácticas desde la instalación:** no usar `admin` como nombre de usuario, usar una contraseña robusta, cambiar el prefijo de tablas `wp_` por otro y trabajar siempre con HTTPS.

**Nota para el aula.** La instalación manual en una instancia LAMP es una práctica excelente para el alumnado de SMR, porque obliga a entender cómo encajan servidor web, PHP y base de datos.

## Unidad 4. Conociendo WordPress

Toda la web se administra desde el **escritorio** (dashboard), al que se entra añadiendo `/wp-admin/` al dominio, por ejemplo `https://miweb.es/wp-admin/`. Su estructura apenas ha cambiado en más de diez años, así que lo que se aprende aquí dura.

### El escritorio y su menú

La pantalla se divide en un menú lateral oscuro a la izquierda y una zona de trabajo clara a la derecha. En una instalación recién hecha, el menú contiene:

| Menú | Para qué sirve |
| --- | --- |
| Escritorio | Resumen del sitio, avisos y actualizaciones |
| Entradas | Crear, editar y borrar artículos del blog, con sus categorías y etiquetas |
| Medios | Biblioteca de imágenes, vídeos y documentos subidos |
| Páginas | Crear, editar y borrar las páginas del sitio |
| Comentarios | Moderar y responder los comentarios de los visitantes |
| Apariencia | Temas, personalización, menús y widgets (o el editor del sitio en los temas de bloques) |
| Plugins | Instalar, activar, desactivar y borrar plugins |
| Usuarios | Gestionar cuentas y el perfil propio |
| Herramientas | Importar y exportar contenido, salud del sitio, datos personales |
| Ajustes | Configuración general de WordPress (unidad 5) |

Cada plugin o tema puede añadir sus propios menús, por lo que un WordPress con muchos plugins puede parecer muy distinto aunque la base sea la misma.

### El editor de contenidos

WordPress tiene dos editores:

- **Editor de bloques (Gutenberg)**: el editor oficial desde 2018. Cada elemento (párrafo, imagen, título, botón) es un bloque que se añade, mueve y configura por separado. Con los temas de bloques permite diseñar también cabeceras, pies y plantillas desde el **editor del sitio**.
- **Editor clásico**: un editor de texto similar a un procesador de textos. Ya no viene por defecto; se recupera con el plugin oficial *Classic Editor*.

El autor del libro prefiere el editor clásico combinado con Elementor, y es una opción muy extendida. Pero conviene que el alumnado conozca el editor de bloques, porque es el que trae WordPress y el que encontrará en la mayoría de instalaciones nuevas.

### Autoguardado, borradores y revisiones

- **Autoguardado**: mientras se escribe, WordPress guarda una copia cada pocos segundos.
- **Borrador**: contenido guardado pero no publicado. Otros estados son *pendiente de revisión*, *programado* (se publicará en una fecha), *privado* y *publicado*.
- **Revisiones**: cada vez que se guarda, WordPress conserva la versión anterior, y se puede volver a ella.

### Entradas y páginas

|  | Entradas (posts) | Páginas |
| --- | --- | --- |
| Tipo de contenido | Artículos con fecha, que forman el blog | Contenido fijo, sin fecha |
| Orden | Cronológico inverso (lo más nuevo primero) | Jerárquico (páginas madre e hijas) |
| Clasificación | Categorías y etiquetas | No tienen |
| Comentarios | Habituales | Normalmente desactivados |
| Ejemplos | Noticias, tutoriales, novedades | Inicio, Quiénes somos, Contacto, Aviso legal |

### Categorías y etiquetas

Ambas son **taxonomías**, formas de clasificar las entradas:

- **Categorías**: agrupan las entradas por grandes temas. Son jerárquicas (puede haber subcategorías) y toda entrada tiene al menos una (por defecto, *Sin categoría*).
- **Etiquetas**: palabras clave más concretas y opcionales, sin jerarquía.

Una buena analogía: las categorías son el índice de un libro y las etiquetas son su índice analítico.

### Medios

La biblioteca de medios guarda todo lo que se sube: imágenes, PDF, audio y vídeo. Al subir una imagen, WordPress crea automáticamente varias copias en distintos tamaños. De cada archivo conviene rellenar el **texto alternativo** (describe la imagen para personas que usan lectores de pantalla y para los buscadores) y el título.

### Comentarios

Los visitantes pueden comentar las entradas. Desde *Comentarios* se aprueban, responden, marcan como spam o borran. Es importante moderarlos: los comentarios son una de las principales vías de spam.

### Apariencia y Plugins

*Apariencia* controla el aspecto (se ve a fondo en la unidad 6) y *Plugins* las funcionalidades (unidad 7). Por ahora basta con saber qué hay en cada uno.

### Usuarios y roles

Cada persona que trabaja en la web debe tener su propia cuenta, con el rol mínimo que necesite (principio de mínimo privilegio). WordPress trae cinco roles:

| Rol | Qué puede hacer |
| --- | --- |
| Administrador | Todo: ajustes, temas, plugins, usuarios y contenido |
| Editor | Publicar y gestionar cualquier contenido, también el de otros |
| Autor | Publicar y gestionar solo sus propias entradas y subir archivos |
| Colaborador | Escribir sus entradas, pero no publicarlas ni subir archivos |
| Suscriptor | Solo gestionar su perfil (y leer contenido restringido, si lo hay) |

### Herramientas y Ajustes

*Herramientas* sirve sobre todo para importar y exportar contenido y para consultar la **salud del sitio**, que avisa de problemas de configuración y seguridad. *Ajustes* se explica en la unidad siguiente.

## Unidad 5. Configuración básica de WordPress

Antes de crear contenido hay que repasar el menú **Ajustes**: son pocas pantallas, pero algunas decisiones (sobre todo los enlaces permanentes) son difíciles de cambiar cuando la web ya está publicada.

| Sección | Qué se configura | Recomendación |
| --- | --- | --- |
| Generales | Título y descripción corta del sitio, dirección de WordPress y del sitio, correo del administrador, registro de usuarios, rol por defecto, idioma, zona horaria y formatos de fecha y hora | Zona horaria por ciudad (*Madrid*), no por desfase UTC. No permitir que cualquiera se registre salvo que la web lo necesite |
| Escritura | Categoría y formato por defecto de las entradas, publicación por correo, servicios de actualización | Cambiar la categoría por defecto *Sin categoría* por una con nombre real |
| Lectura | Si la portada muestra las últimas entradas o una página fija, qué página hace de blog, número de entradas por página y **visibilidad en buscadores** | En una web corporativa, portada = página estática. La casilla de visibilidad solo se marca durante el desarrollo |
| Comentarios | Si se permiten comentarios, si requieren aprobación, avisos por correo, lista de moderación y bloqueo, avatares | Moderar el primer comentario de cada persona y cerrar los comentarios en entradas antiguas |
| Medios | Tamaños de las copias de imágenes (miniatura, mediano, grande) y organización de subidas en carpetas por mes y año | Mantener la organización por fechas |
| Enlaces permanentes | La forma de las URL de las entradas | Usar **Nombre de la entrada** (`miweb.es/mi-articulo/`): legible y buena para SEO. Elegirla al principio |
| Privacidad | La página de política de privacidad del sitio | Crearla y adaptarla al RGPD y a la LOPDGDD |

### Detalles importantes

- **Dirección de WordPress y dirección del sitio**: no deben tocarse sin saber lo que se hace. Un error aquí deja el panel inaccesible y obliga a corregirlo en `wp-config.php` o en la base de datos.
- **Visibilidad en los motores de búsqueda**: al marcarla, WordPress pide a los buscadores que no indexen la web. Es útil mientras se construye, pero hay que desmarcarla al publicar: es un olvido muy frecuente.
- **Enlaces permanentes**: cambiarlos con la web ya publicada rompe los enlaces antiguos (errores 404) y perjudica el posicionamiento, salvo que se creen redirecciones.
- **Privacidad**: en España, cualquier web que recoja datos personales (un formulario de contacto, comentarios, analítica) necesita política de privacidad, aviso legal y, si usa cookies no técnicas, política de cookies con banner de consentimiento.

## Unidad 6. Temas y plantillas para WordPress

El tema (theme) decide cómo se ve la web: diseño, tipografías, colores y estructura de cabecera, pie y plantillas. Solo puede haber un tema activo a la vez, y cambiar de tema cambia el aspecto sin borrar los contenidos.

### Tipos de tema

| Tipo | Idea | Ventajas | Inconvenientes |
| --- | --- | --- | --- |
| Tema base + constructor visual | Un tema mínimo (Hello Elementor, Astra) y todo el diseño se hace con el constructor | Libertad de diseño sin programar; tema muy ligero | Dependes del constructor |
| Tema de bloques | Tema moderno de WordPress (Twenty Twenty-Five) que se diseña entero desde el editor del sitio | Nativo, sin plugins adicionales | Curva de aprendizaje del editor de bloques |
| Tema sencillo + código propio | Un tema simple que se adapta con CSS, PHP o un tema hijo | Máximo control y rendimiento | Exige saber programar |
| Multipropósito | Tema muy completo con muchas demos (Astra, Kadence, OceanWP) | Resultados rápidos | Pesados, muchas opciones, difíciles de abandonar |

### Dónde conseguir temas

- **Repositorio oficial** (wordpress.org/themes): miles de temas gratuitos revisados por el equipo de WordPress. Se instalan directamente desde el panel.
- **Marketplaces** como ThemeForest: temas de pago, con más funciones y soporte.
- **Web del desarrollador**: muchos temas tienen versión gratuita en el repositorio y versión Pro en su web.

En este curso se usan solo temas gratuitos del repositorio oficial.

### Precauciones

- Nunca usar temas **nulled** (versiones pirateadas de temas de pago): suelen llevar código malicioso.
- Comprobar la fecha de la última actualización, la compatibilidad con la versión actual de WordPress, las valoraciones y la actividad del foro de soporte.
- Probar la demo en móvil y medir su velocidad antes de decidirse.

### Instalar un tema

- **Desde el repositorio**: *Apariencia → Temas → Añadir tema*, buscar, *Instalar* y *Activar*.
- **Desde un archivo ZIP** (temas descargados fuera del repositorio): *Apariencia → Temas → Añadir tema → Subir tema*, elegir el ZIP, instalar y activar.
- Los temas que no se usan conviene borrarlos (dejando uno de los oficiales como respaldo), porque también pueden tener vulnerabilidades.

### El menú Apariencia

Su contenido depende del tipo de tema activo:

- **Temas clásicos**: *Personalizar* (el personalizador, con vista previa en directo de logo, colores, tipografías, portada…), *Menús* y *Widgets*.
- **Temas de bloques**: *Editor*, desde donde se editan plantillas, partes de plantilla (cabecera, pie), estilos globales y menús de navegación con bloques.

Conceptos clave:

- **Menú**: lista de enlaces (páginas, categorías, enlaces personalizados) que se coloca en una ubicación del tema, como la cabecera o el pie. Admite submenús.
- **Widget**: pequeño bloque de contenido (buscador, últimas entradas, texto) que se coloca en zonas predefinidas como la barra lateral o el pie.
- **Editor de archivos de temas**: permite modificar el código del tema desde el navegador. Es arriesgado: un error de PHP puede tumbar la web, y los cambios se pierden al actualizar el tema. Lo correcto es usar un **tema hijo**, que hereda el tema padre y guarda solo las modificaciones.

### Hello Elementor + Elementor

La combinación que usa el libro es el tema **Hello Elementor**, casi vacío y muy ligero, con el constructor **Elementor**. Elementor diseña el contenido de las páginas; la cabecera, el pie y las plantillas del blog se resuelven con otras herramientas gratuitas (unidades 10 y 11). Otra opción gratuita muy usada es el tema **Astra**, que trae un constructor de cabecera y pie y opciones de diseño para el blog.

## Unidad 7. Plugins para WordPress

Los plugins añaden funciones a WordPress sin tocar su núcleo: formularios, tienda, copias de seguridad, SEO, seguridad… Son la gran fuerza de WordPress y también su principal riesgo, porque cada plugin es código de terceros que se ejecuta en el servidor. La regla es instalar los necesarios, bien elegidos, y ninguno más.

### Tipos de plugins

| Categoría | Ejemplos de uso |
| --- | --- |
| Diseño y maquetación | Constructores visuales, bloques adicionales |
| Formularios | Formulario de contacto, encuestas, inscripciones |
| Comercio electrónico | Tienda online (WooCommerce), pasarelas de pago |
| SEO | Metadatos, mapa del sitio XML, redirecciones |
| Rendimiento | Caché, optimización de imágenes |
| Seguridad | Cortafuegos, límite de intentos de acceso, antispam |
| Copias de seguridad | Copias programadas y restauración |
| Legal | Banner de cookies, avisos de privacidad |

### Dónde conseguirlos

- **Repositorio oficial** (wordpress.org/plugins): decenas de miles de plugins gratuitos.
- **Marketplaces** como CodeCanyon: plugins de pago.
- **Web del desarrollador**: versiones Pro de plugins que tienen versión gratuita en el repositorio (modelo *freemium*).

En este curso se usan solo plugins gratuitos del repositorio oficial.

Igual que con los temas: nunca usar plugins *nulled*.

### Cómo elegir un plugin

Antes de instalar, se revisa su ficha en el repositorio:

1. **Estado y actualizaciones**: fecha de la última actualización. Un plugin sin actualizar en más de un año es una señal de alarma.
2. **Popularidad**: instalaciones activas y valoraciones.
3. **Compatibilidad**: si está probado con la versión actual de WordPress y con la versión de PHP del servidor.
4. **Soporte**: si el desarrollador responde en el foro y resuelve las incidencias.
5. **Necesidad real**: si la función ya la cubre WordPress, el tema u otro plugin instalado, sobra.

### Instalar un plugin

- **Desde el repositorio**: *Plugins → Añadir plugin*, buscar, *Instalar ahora* y *Activar*.
- **Desde un archivo ZIP**: *Plugins → Añadir plugin → Subir plugin*.
- **Activar no es lo mismo que instalar**: un plugin instalado pero desactivado no funciona, pero sus archivos siguen en el servidor. Los que no se usan, se borran.

### Después de activarlo

Muchos plugins abren un **asistente** de configuración inicial al activarlos, y añaden su propio menú en el panel o un apartado dentro de *Ajustes* o *Herramientas*. Conviene leer cada pantalla en lugar de aceptar todo por defecto, porque algunos activan opciones de seguimiento, publicidad o envío de datos.

**Nota para el aula.** Un buen ejercicio es dar al alumnado tres plugins que hacen lo mismo y que justifiquen por escrito cuál elegirían aplicando estos cinco criterios.

## Unidades 8 y 9. Maquetadores visuales y Elementor

Un maquetador visual (pagebuilder) permite diseñar páginas arrastrando elementos sobre la propia página y viendo el resultado al instante. Elementor es el más extendido en WordPress, y su versión gratuita basta para maquetar las páginas de una web completa.

### Por qué Elementor

- Interfaz sencilla y ordenada, con una curva de aprendizaje amable.
- Editor visual en directo (*WYSIWYG*: lo que ves es lo que obtienes).
- Enorme comunidad, plantillas y complementos de terceros.
- Funciona con casi cualquier tema, y especialmente bien con Hello Elementor.

Alternativas: el editor de bloques nativo de WordPress y otros constructores gratuitos como SiteOrigin Page Builder o Beaver Builder Lite.

### Qué incluye Elementor gratuito

- Editor visual en directo, con contenedores y diseño responsive.
- Los widgets básicos: título, texto, imagen, botón, vídeo, iconos, galería, mapa y shortcode, entre otros.
- Colores y fuentes globales.
- Plantillas guardadas y kits de la biblioteca gratuita.
- Modo mantenimiento.

Lo que Elementor gratuito no hace se cubre con otras herramientas gratuitas: la cabecera, el pie y las plantillas del blog, con el tema o con un plugin (unidades 10 y 11); los formularios, con plugins como Contact Form 7 o WPForms Lite.

### Instalación y primeros ajustes

1. Instalar y activar **Elementor** desde el repositorio de plugins.
2. Seguir el **asistente inicial**, que propone instalar Hello Elementor y nombrar el sitio. Se puede saltar.
3. Revisar *Elementor → Ajustes*: tipos de contenido en los que se puede usar Elementor, desactivar los colores y fuentes por defecto para que manden los ajustes globales, y las funciones experimentales (mejor no activarlas en producción).

### Editar una página con Elementor

Desde el listado de páginas, el botón **Editar con Elementor** abre el editor. El diseño afecta solo al contenido de esa página: la cabecera y el pie siguen siendo los del tema, salvo que se sustituyan con un plugin (unidades 10 y 11). Los diseños que se quieran reutilizar se guardan como plantillas en *Plantillas → Plantillas guardadas*.

### La interfaz del editor

- **Panel lateral**: muestra los **widgets** disponibles para arrastrar y, al seleccionar un elemento, sus opciones en tres pestañas: **Contenido** (qué muestra), **Estilo** (cómo se ve) y **Avanzado** (márgenes, rellenos, posición, animaciones, visibilidad por dispositivo, CSS).
- **Lienzo**: la página tal y como se verá, donde se sueltan y seleccionan los elementos.
- **Barra superior**: modo responsive, ajustes del sitio, navegador, historial, vista previa y botón de publicar.

Elementor evoluciona rápido y la posición exacta de algunos botones cambia entre versiones, pero estos conceptos se mantienen.

### La estructura: contenedores y widgets

Las páginas se construyen como cajas dentro de cajas:

- **Contenedor**: caja que agrupa y organiza elementos. Usa los modelos de diseño de CSS **Flexbox** (elementos en fila o en columna) o **Grid** (rejilla). Un contenedor puede llevar otros contenedores dentro.
- **Widget**: el elemento final con contenido: un título, una imagen, un botón.

El libro habla también de **secciones y columnas**, el sistema antiguo de Elementor. Hoy los contenedores lo han sustituido; las secciones solo aparecen en webs creadas con versiones antiguas.

Buenas prácticas: pensar la página como una pila de franjas horizontales (contenedores principales), usar los menos contenedores posible y nombrarlos en el **Navegador** (*Navigator*), la vista en árbol de todos los elementos de la página.

### Atajos de trabajo

El **clic derecho** sobre un elemento abre un menú para duplicar, copiar, pegar, **pegar solo el estilo**, guardar como plantilla o borrar. El historial permite deshacer cambios.

### Diseño responsive

Una web responsive se adapta a cualquier tamaño de pantalla. Elementor tiene **puntos de ruptura** (escritorio, tableta y móvil, ampliables) y muchas opciones se pueden ajustar por separado para cada uno: tamaño de letra, márgenes, orden de los elementos o si un elemento se muestra.

El enfoque **mobile first** consiste en pensar primero en la versión móvil, porque es por donde llega la mayoría de las visitas, y después ampliar a pantallas grandes.

### Ajustes y estilos globales

En *Ajustes del sitio* se definen los **colores globales**, las **fuentes globales** y los estilos de botones, enlaces y formularios. Si todos los elementos usan esos valores globales, cambiar el color corporativo en un solo sitio lo cambia en toda la web. Es la diferencia entre una web mantenible y una que no lo es.

### Plantillas y template kits

- **Plantilla**: diseño guardado de una página, una sección o un bloque para reutilizarlo. Se puede exportar e importar como archivo JSON entre webs.
- **Template kit**: conjunto completo y coherente de plantillas (páginas y estilos globales) para montar una web entera. La biblioteca de Elementor ofrece kits gratuitos, que facilitan mucho el trabajo a quien no tiene perfil de diseño.
- **Bloques reutilizables**: una franja que se repite (por ejemplo, “Pídenos presupuesto”) se guarda como plantilla y se inserta en varias páginas desde la biblioteca; cada copia se edita por separado.

### Addons

Son plugins de terceros que añaden widgets a Elementor. Se eligen con los mismos criterios que cualquier plugin (unidad 7) y sin abusar: cada paquete de widgets añade peso a la web.

**Recomendación del autor.** Elementor se usa para la estructura y las páginas, pero el contenido de los artículos del blog se escribe con el editor de WordPress. Si los artículos se maquetan con Elementor, cambiar de constructor en el futuro obliga a rehacerlos todos.

## Unidades 10 y 11. Crear una web y un blog con Elementor

Una web se construye en un orden fijo: primero se prepara el sitio y su estructura, después se maquetan los elementos comunes (cabecera y pie) y por último las páginas una a una. El blog llega al final, cuando ya hay entradas de prueba con las que ver el diseño.

### Flujo de trabajo

1. **Planificar**: qué páginas tendrá la web y qué contendrá cada una (mapa del sitio).
2. **Preparar el sitio**: activar el **modo mantenimiento** o “próximamente” (Elementor lo incluye en la versión gratuita), para que los visitantes vean un aviso mientras se trabaja; instalar el editor clásico si se va a usar; importar un template kit si se parte de uno.
3. **Identidad del sitio**: subir el logo y el icono del sitio (*favicon*) y definir colores y fuentes globales.
4. **Crear la estructura de páginas** vacías: Inicio, Servicios, Quiénes somos, Blog, Contacto y las páginas legales (aviso legal, privacidad, cookies). En *Ajustes → Lectura* se asigna la portada y la página del blog.
5. **Maquetar los elementos comunes**: cabecera y pie.
6. **Maquetar las páginas**, empezando por la de inicio.
7. **Crear las plantillas del blog**.
8. **Revisar en móvil y tableta**, y desactivar el modo mantenimiento (unidad 12).

### Elementos comunes: cabecera y pie

- **Cabecera**: logo, menú principal y, a menudo, un botón de llamada a la acción (“Contacta”). En móvil, el menú se convierte en un icono de hamburguesa.
- **Pie**: datos de contacto, enlaces a redes sociales, menú secundario y enlaces a las páginas legales.

Hay tres formas gratuitas de crearlos:

- Con el plugin [Ultimate Addons for Elementor](https://wordpress.org/plugins/header-footer-elementor/) (antes llamado *Elementor Header & Footer Builder*): la cabecera y el pie se diseñan con Elementor y se asignan a todo el sitio.
- Con el constructor de cabecera y pie del tema, como el que incluye Astra en su versión gratuita.
- Con el editor del sitio, si se usa un tema de bloques.

### Las páginas

- **Inicio**: la página más importante. Suele seguir una estructura de franjas: portada o *hero* (titular, frase y botón), servicios, ventajas, testimonios, últimas entradas del blog y llamada final a la acción.
- **Contacto**: formulario (con un plugin gratuito como Contact Form 7 o WPForms Lite), datos de contacto y mapa. Todo formulario necesita una casilla de aceptación de la política de privacidad y protección contra spam.
- **Resto de páginas**: se agilizan reutilizando plantillas de secciones guardadas.

### Otros elementos

- **Pop-ups** o ventanas emergentes (con un plugin gratuito como Popup Maker): avisos, suscripción a boletín u ofertas. Se configuran con **condiciones** (dónde aparecen), **disparadores** (cuándo: al cargar, al hacer scroll, al intentar salir) y **frecuencia** (cada cuánto se repiten). Usarlos con moderación: molestan y perjudican la experiencia en móvil.
- **Página de error 404**: la que aparece cuando una URL no existe. Una buena 404 explica el problema y ofrece un buscador o enlaces para seguir navegando. La aporta el tema; en un tema de bloques se edita desde el editor del sitio.
- **Shortcodes**: códigos entre corchetes que insertan un contenido en cualquier lugar. Muchos plugins gratuitos los usan: Contact Form 7, por ejemplo, da un shortcode para cada formulario, que se pega en la página con el widget Shortcode de Elementor.

### El blog

El sistema de blog viene activo en WordPress: no hay que instalar nada. Antes de maquetarlo se crean **tres o cuatro entradas de prueba**, cada una con título, un par de párrafos e **imagen destacada**, porque sin contenido no se puede ver cómo queda el diseño. El texto de prueba puede ser *lorem ipsum*, generado con IA o creado con un plugin de contenido de ejemplo.

Un blog necesita cuatro plantillas:

| Plantilla | Qué muestra | Elementos típicos |
| --- | --- | --- |
| Listado de artículos (archivo) | Todas las entradas, de la más reciente a la más antigua | Rejilla de tarjetas con imagen, título, fecha y extracto; paginación |
| Artículo individual | Una entrada completa | Título, imagen destacada, autor, fecha, categorías, contenido, entradas relacionadas, comentarios |
| Listado por categoría | Las entradas de una categoría | Igual que el archivo, con el nombre y la descripción de la categoría |
| Resultados de búsqueda | Las entradas que coinciden con lo buscado | Texto buscado, resultados y mensaje si no hay ninguno |

Estas plantillas usan **contenido dinámico**: en lugar de escribir un título concreto, se coloca un bloque “Título de la entrada” que muestra automáticamente el de cada artículo. Se diseña una vez y sirve para todas las entradas.

Estas plantillas se crean de dos formas gratuitas: con un tema de bloques, desde el editor del sitio (plantillas *Índice*, *Entrada individual*, *Archivo* y *Resultados de búsqueda*); o con un tema clásico como Astra, ajustando el diseño del blog desde *Apariencia → Personalizar*.

## Unidad 12. Plugins y últimos detalles: puesta en producción

Una web terminada no está lista hasta que es rápida, segura, tiene copias de seguridad y los buscadores pueden encontrarla. Estos cuatro aspectos se resuelven con buenas prácticas y unos pocos plugins bien elegidos.

### Abrir la web al público

- Desactivar el **modo mantenimiento**.
- Desmarcar en *Ajustes → Lectura* la opción que pide a los buscadores no indexar el sitio.

### Velocidad de carga

Una web lenta pierde visitas y posiciones en Google, que mide la experiencia de usuario con las métricas **Core Web Vitals**. Se puede medir con herramientas como PageSpeed Insights.

- **Caché de página**: WordPress genera cada página con PHP y consultas a la base de datos en cada visita. Un sistema de caché guarda la página ya generada en HTML y la sirve directamente, mucho más rápido. Puede venir del hosting o de un plugin (LiteSpeed Cache, WP Super Cache, W3 Total Cache…). Solo debe haber un sistema de caché de página activo.
- **Otras cachés**: la del navegador (guarda archivos en el equipo del visitante), la de objetos (guarda consultas a la base de datos) y la CDN (copias de la web en servidores repartidos por el mundo).
- **Imágenes**: suelen ser lo que más pesa. Hay que subirlas al tamaño en que se van a mostrar, comprimirlas y usar formatos modernos como **WebP** o **AVIF**. Hay plugins que lo hacen automáticamente al subirlas. WordPress ya aplica **carga diferida** (*lazy loading*): las imágenes que no se ven se cargan al hacer scroll.
- **Menos es más**: cada plugin, fuente o script extra añade peso.

### Seguridad

WordPress es seguro si se mantiene; la mayoría de ataques aprovechan plugins o temas desactualizados y contraseñas débiles.

| Medida | Qué protege | Cómo |
| --- | --- | --- |
| Mantener todo actualizado | Vulnerabilidades conocidas | Actualizar núcleo, temas y plugins; activar actualizaciones automáticas donde sea seguro; hacer copia antes de actualizar |
| Protección contra fuerza bruta | Ataques que prueban contraseñas una y otra vez | Limitar intentos de acceso, contraseñas robustas, no usar `admin`, verificación en dos pasos (2FA) |
| Cortafuegos de aplicaciones web (WAF) | Peticiones maliciosas antes de que lleguen a WordPress | Desde el hosting, un servicio externo o un plugin de seguridad |
| Antispam en formularios | Envíos automáticos de bots | CAPTCHA (reCAPTCHA, Cloudflare Turnstile), campos trampa (*honeypot*), Akismet para comentarios |
| HTTPS | Datos que viajan entre navegador y servidor | Certificado SSL activo y redirección de `http` a `https` |

### Copias de seguridad

Una copia completa incluye **los archivos** (sobre todo `wp-content`) y **la base de datos**. Las tres reglas básicas:

- **Automáticas y periódicas**: la frecuencia depende de cuánto cambia la web.
- **Fuera del servidor**: guardadas en otro lugar (almacenamiento en la nube, otro servidor). Si el servidor cae, las copias que están en él caen con él. La regla **3-2-1** lo resume: 3 copias, en 2 soportes distintos, 1 fuera del sitio.
- **Probadas**: una copia que nunca se ha restaurado no garantiza nada.

Pueden hacerlas el hosting o un plugin como UpdraftPlus.

### SEO básico

El SEO (optimización para buscadores) busca que la web aparezca en buenos puestos en Google sin pagar anuncios. Lo básico:

- **Enlaces permanentes** legibles (unidad 5).
- **Título SEO y meta descripción** de cada página y entrada: es lo que se ve en los resultados de búsqueda.
- **Estructura de encabezados**: un solo H1 por página y H2, H3… ordenados.
- **Texto alternativo** en las imágenes.
- **Mapa del sitio XML** enviado a Google Search Console.
- Contenido útil, original y actualizado, y una web rápida y adaptada a móvil.

Plugins como Yoast SEO o Rank Math ayudan a gestionar títulos, descripciones, mapas del sitio y redirecciones.

### Lista de comprobación antes de publicar

- [ ] Modo mantenimiento desactivado
- [ ] Indexación en buscadores permitida
- [ ] HTTPS activo y sin avisos de contenido mixto
- [ ] Caché activa e imágenes optimizadas
- [ ] Todo actualizado y plugins o temas sin uso eliminados
- [ ] Usuario administrador con contraseña robusta y 2FA
- [ ] Copias de seguridad automáticas fuera del servidor, con una restauración probada
- [ ] Formularios con antispam y casilla de privacidad
- [ ] Aviso legal, política de privacidad y de cookies publicados
- [ ] Títulos y meta descripciones revisados; mapa del sitio enviado a Search Console
- [ ] Web revisada en móvil, tableta y escritorio

## Unidad 13. Tienda online con WooCommerce

Para que WordPress funcione como tienda online se instala **WooCommerce**, un plugin gratuito y de código abierto que añade catálogo de productos, carrito, proceso de pago y gestión de pedidos. El plugin no cuesta nada, pero la tienda sí tiene costes: las pasarelas de pago cobran una comisión por venta y el hosting debe tener más recursos que el de una web sencilla.

### Antes de empezar

- **HTTPS obligatorio**: la tienda maneja datos personales y pagos.
- **Hosting con recursos suficientes**: una tienda hace más consultas a la base de datos que un blog.
- **Tema compatible**: el tema diseña las páginas de tienda, producto, carrito y pago. Astra, Kadence y Storefront son gratuitos y están preparados para WooCommerce; en un tema de bloques, las plantillas de la tienda se editan desde el editor del sitio.
- **Plan de negocio claro**: qué se vende, a quién, cómo se cobra y cómo se envía.

### Instalación y asistente

Se instala desde *Plugins → Añadir plugin* y, al activarlo, un asistente pide la dirección de la tienda, el sector, el tipo de productos y la moneda. WooCommerce crea automáticamente cuatro páginas:

| Página | Para qué sirve |
| --- | --- |
| Tienda | Catálogo con todos los productos |
| Carrito | Productos elegidos, cantidades y total |
| Finalizar compra | Datos del cliente, envío y pago |
| Mi cuenta | Pedidos, direcciones y datos del cliente registrado |

En el panel aparecen nuevos menús: **WooCommerce** (pedidos, clientes, ajustes y estado del sistema), **Productos**, **Análisis** (ventas e informes) y **Marketing** (cupones).

### Productos

Cada producto tiene nombre, descripción larga y corta, imagen principal y galería, categorías y etiquetas de producto, y estos datos clave:

- **Precio normal** y, si hay oferta, **precio rebajado** (se puede programar por fechas).
- **SKU**: código de referencia único del producto.
- **Inventario**: control de stock, cantidad disponible y si se admiten reservas cuando se agota.
- **Envío**: peso, dimensiones y clase de envío.
- **Productos enlazados**: *ventas dirigidas* (alternativas mejores, en la ficha) y *ventas cruzadas* (complementos, en el carrito).

| Tipo de producto | Ejemplo |
| --- | --- |
| Simple | Un libro, una taza |
| Variable | Una camiseta con tallas y colores; cada combinación (variación) tiene su precio, stock e imagen |
| Agrupado | Un pack formado por varios productos que se venden también por separado |
| Externo o de afiliado | Un producto que se compra en otra web |
| Virtual o descargable | Un curso online, un e-book: sin envío y, si es descargable, con archivo para el cliente |

Las variaciones se crean a partir de **atributos** (talla, color, material), que se pueden definir una vez para toda la tienda en *Productos → Atributos*.

### Pagos

WooCommerce incluye de serie tres métodos que no necesitan ningún servicio externo: **transferencia bancaria**, **cheque** y **contra reembolso**. Para cobrar con tarjeta u otros medios se añade una **pasarela de pago**, cada una con su plugin gratuito:

- Tarjeta mediante servicios como Stripe o WooPayments.
- PayPal.
- El **TPV virtual** de los bancos españoles (Redsys), con el que también se puede ofrecer Bizum.

El plugin de la pasarela es gratuito, pero la pasarela cobra una comisión por cada venta. Todas tienen un **modo de prueba** (sandbox) para simular pagos con tarjetas ficticias.

### Envíos

Los envíos se organizan en **zonas** (por ejemplo, Península, Baleares, Canarias, Unión Europea) y cada zona tiene sus **métodos**:

- **Precio fijo**: una tarifa por pedido, por producto o por clase de envío.
- **Envío gratuito**: siempre, a partir de un importe mínimo o con cupón.
- **Recogida en tienda**.

Las **clases de envío** agrupan productos con costes distintos (por ejemplo, “voluminoso”).

### Impuestos

En *WooCommerce → Ajustes → Impuestos* se activa el cálculo, se decide si los precios se introducen con IVA incluido o sin él y se crean las tasas. En España, el IVA tiene un tipo general del 21 %, uno reducido del 10 % y uno superreducido del 4 %, según el producto. Canarias, Ceuta y Melilla no aplican IVA, así que necesitan su propia configuración.

### Pedidos

Cada compra genera un pedido que pasa por distintos **estados**:

| Estado | Significado |
| --- | --- |
| Pendiente de pago | Pedido creado, pago no recibido |
| En espera | Pendiente de confirmar el pago (por ejemplo, una transferencia) |
| Procesando | Pago recibido; hay que preparar y enviar el pedido |
| Completado | Pedido enviado o entregado |
| Cancelado | Anulado por la tienda o el cliente |
| Reembolsado | Dinero devuelto |
| Fallido | El pago no se completó o fue rechazado |

El cliente recibe un **correo automático** en cada cambio importante. Los textos y el aspecto de esos correos se ajustan en *WooCommerce → Ajustes → Correos electrónicos*.

### Cuentas de cliente y privacidad

En *Ajustes → Cuentas y privacidad* se decide si se puede comprar sin registrarse (como invitado), si se crea una cuenta durante la compra y cuánto tiempo se conservan los datos de clientes y pedidos. Permitir la compra como invitado reduce los abandonos del carrito.

### Obligaciones legales en España

Una tienda online necesita, además del aviso legal y las políticas de privacidad y cookies (unidad 5):

- **Condiciones generales de contratación**: precios, formas de pago, plazos y costes de envío, garantías y devoluciones.
- **Derecho de desistimiento**: el consumidor puede devolver la compra en un plazo de 14 días naturales sin dar explicaciones, con algunas excepciones (productos personalizados, perecederos, contenido digital ya descargado…).
- **Facturas**: hay plugins gratuitos que generan facturas en PDF a partir de los pedidos.
- Una **casilla de aceptación** de condiciones y privacidad en la página de finalizar compra.

### Rendimiento y seguridad

- La caché de página debe **excluir** *Carrito*, *Finalizar compra* y *Mi cuenta*: son páginas distintas para cada cliente. La mayoría de plugins de caché lo hacen solos, pero hay que comprobarlo.
- Las **copias de seguridad** deben ser más frecuentes, porque cada día entran pedidos nuevos.
- Las **actualizaciones** de WooCommerce se prueban antes en una copia de la web (entorno de pruebas o *staging*), porque un fallo detiene las ventas.

### Lista de comprobación antes de abrir la tienda

- [ ] HTTPS activo en toda la web
- [ ] Productos con precio, stock, fotos y descripción
- [ ] Pasarelas configuradas y probadas en modo de prueba, y después pasadas a modo real
- [ ] Zonas y métodos de envío revisados
- [ ] Impuestos configurados y precios mostrados correctamente
- [ ] Correos automáticos revisados
- [ ] Condiciones de contratación, desistimiento, privacidad y cookies publicadas
- [ ] Compra completa de prueba hecha de principio a fin
- [ ] Caché excluyendo carrito, pago y cuenta; copias de seguridad programadas

**Nota para el aula.** El alumnado puede montar una tienda completa en su instalación de prácticas usando solo transferencia, contra reembolso y pasarelas en modo de prueba. Así recorre todo el ciclo (producto, carrito, pago, pedido, correo) sin cobrar nada real ni usar datos reales de clientes.

## Glosario

| Término | También llamado | Significado |
| --- | --- | --- |
| Addon | Complemento | Plugin que amplía otro plugin, por ejemplo, widgets extra para Elementor |
| Caché | — | Copia guardada de una página o dato para servirlo más rápido |
| Categoría | — | Taxonomía jerárquica para agrupar entradas por temas |
| CDN | Red de distribución de contenidos | Servidores repartidos por el mundo que sirven copias de la web |
| CMS | Gestor de contenidos | Software para crear y administrar una web sin programar |
| Constructor visual | Pagebuilder, maquetador | Herramienta para diseñar páginas arrastrando elementos |
| Contenedor | Container | Caja de Elementor que agrupa y organiza elementos |
| Contenido dinámico | — | Elemento de una plantilla que muestra datos de cada entrada (título, fecha, autor) |
| CPD | Centro de datos | Instalación donde están los servidores, con energía y conexiones redundantes |
| DNS | Sistema de nombres de dominio | Sistema que traduce nombres de dominio a direcciones IP |
| Dominio | Nombre de dominio | Dirección de la web en Internet (`miweb.es`) |
| Entrada | Post, artículo | Contenido con fecha que forma parte del blog |
| Escritorio | Dashboard, panel de administración | Zona privada desde la que se gestiona WordPress (`/wp-admin/`) |
| Etiqueta | Tag | Palabra clave opcional, sin jerarquía, para clasificar entradas |
| Hosting | Alojamiento web | Espacio en un servidor donde se aloja la web |
| Imagen destacada | Featured image | Imagen principal de una entrada, usada en listados y redes sociales |
| Kit de plantillas | Template kit | Conjunto de plantillas para montar una web completa |
| Medios | Biblioteca multimedia | Archivos subidos a WordPress (imágenes, PDF, vídeo) |
| Mobile first | — | Diseñar primero para móvil y después para pantallas grandes |
| Nulled | Pirateado | Tema o plugin de pago distribuido ilegalmente; suele llevar malware |
| Página | — | Contenido fijo, sin fecha (Inicio, Contacto, Aviso legal) |
| Pasarela de pago | Payment gateway, TPV virtual | Servicio que cobra los pagos con tarjeta u otros medios por cuenta de la tienda |
| Plantilla | Template | Diseño reutilizable de una página, sección o parte del sitio |
| Plugin | Extensión | Complemento que añade funciones a WordPress |
| Producto variable | — | Producto con variaciones (talla, color) que tienen su propio precio y stock |
| Repositorio | — | Directorio oficial de temas y plugins gratuitos en wordpress.org |
| Responsive | Adaptable | Web que se adapta a cualquier tamaño de pantalla |
| Rol | — | Conjunto de permisos de un usuario (administrador, editor, autor…) |
| SEO | Posicionamiento orgánico | Técnicas para aparecer en buenos puestos en los buscadores |
| Shortcode | Código corto | Código entre corchetes que inserta un contenido en cualquier lugar |
| SKU | Referencia | Código único que identifica un producto en la tienda |
| SSL / HTTPS | Certificado de seguridad | Cifrado de la comunicación entre navegador y servidor |
| Tema | Theme, plantilla visual | Paquete que define el aspecto de la web |
| Tema hijo | Child theme | Tema que hereda otro y guarda solo las personalizaciones |
| WAF | Cortafuegos de aplicaciones web | Filtro que bloquea peticiones maliciosas |
| Widget | — | Elemento de contenido que se coloca en una zona del tema o en el editor de Elementor |
| WooCommerce | — | Plugin gratuito que convierte WordPress en una tienda online |

## Preguntas de repaso

Dos o tres preguntas por unidad para comprobar la comprensión al final de cada sesión.

**Unidad 1**

1. ¿Qué diferencia hay entre un tema, un plugin y un constructor visual? Pon un ejemplo de cada uno.
2. ¿Por qué no es práctico alojar una web pública en un servidor en casa?
3. Explica con tus palabras qué hace el DNS cuando escribes un dominio en el navegador.

**Unidad 2**

1. ¿Qué tipo de hosting recomendarías para el blog de una peluquería? ¿Y para una tienda online con mucho tráfico? Justifícalo.
2. ¿Para qué sirven los registros A y MX?
3. ¿Qué pasa si no renuevas un dominio?

**Unidad 3**

1. ¿Qué diferencia hay entre WordPress.org y WordPress.com?
2. ¿Qué información guarda `wp-config.php` y por qué es un archivo delicado?
3. Ordena los pasos de una instalación manual de WordPress.

**Unidad 4**

1. Una empresa quiere publicar su horario de apertura y sus noticias semanales. ¿Qué sería página y qué sería entrada?
2. ¿Qué diferencia hay entre una categoría y una etiqueta?
3. Un becario va a escribir artículos que revisará su responsable antes de publicarlos. ¿Qué rol le asignas?

**Unidad 5**

1. ¿Por qué conviene elegir la estructura de enlaces permanentes antes de publicar contenido?
2. ¿Qué ocurre si se olvida desmarcar la opción de visibilidad en buscadores al publicar la web?

**Unidad 6**

1. ¿Por qué no se deben editar directamente los archivos del tema? ¿Qué alternativa hay?
2. ¿Qué riesgos tiene instalar un tema *nulled*?
3. ¿Qué diferencia hay entre un menú y un widget?

**Unidad 7**

1. Enumera los cinco criterios para elegir un plugin.
2. ¿Es suficiente desactivar un plugin que no se usa? Explica por qué.

**Unidades 8 y 9**

1. ¿Qué partes de la web diseña Elementor y cuáles aporta el tema o un plugin?
2. Explica la relación entre contenedor y widget.
3. ¿Por qué es importante definir colores y fuentes globales antes de maquetar?
4. ¿Qué diferencia hay entre una plantilla y un template kit?

**Unidades 10 y 11**

1. ¿En qué orden se construye una web y por qué la cabecera y el pie van antes que las páginas?
2. ¿Por qué hay que crear entradas de prueba antes de maquetar el blog?
3. ¿Qué es el contenido dinámico y para qué sirve en una plantilla de entrada?

**Unidad 12**

1. Explica cómo funciona la caché de página y por qué acelera la web.
2. ¿Qué es la regla 3-2-1 de las copias de seguridad?
3. Nombra tres medidas contra los ataques de fuerza bruta.
4. ¿Qué es la meta descripción y dónde se ve?

**Unidad 13**

1. ¿Qué cuatro páginas crea WooCommerce al instalarse y para qué sirve cada una?
2. Una tienda vende camisetas en tres tallas y dos colores. ¿Qué tipo de producto usarías y cuántas variaciones tendría?
3. ¿Qué diferencia hay entre los estados de pedido *En espera* y *Procesando*?
4. ¿Por qué la caché no debe guardar las páginas *Carrito* y *Finalizar compra*?
5. ¿Qué es el derecho de desistimiento y qué plazo tiene?
