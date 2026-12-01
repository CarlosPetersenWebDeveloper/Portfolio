# Carlos Petersen Calderón — Portfolio

<p align="center">
  <strong>Desarrollador Web | Desarrollo de Software | Soluciones Digitales</strong>
  <br>
  Costa Rica 🇨🇷
  <br><br>
  <a href="https://carlospetersenwebdeveloper.github.io/Portfolio/">Ver portafolio</a> ·
  <a href="https://github.com/CarlosPetersenWebDeveloper">GitHub</a>
</p>

---

## 📌 Descripción del proyecto

Este repositorio contiene el portafolio profesional de **Carlos Petersen Calderón**, un espacio digital diseñado para presentar proyectos de desarrollo de software, experiencia, conocimientos técnicos y soluciones desarrolladas para clientes y proyectos independientes.

El portafolio funciona como una carta de presentación profesional, permitiendo conocer el trabajo realizado, las tecnologías utilizadas y la participación en cada uno de los proyectos.

Su implementación prioriza una experiencia visual moderna, una navegación sencilla, accesibilidad y compatibilidad con diferentes dispositivos.

**Sitio web:**  
https://carlospetersenwebdeveloper.github.io/Portfolio/

**Repositorio:**  
https://github.com/CarlosPetersenWebDeveloper/Portfolio

---

## 🎯 Objetivos

- Presentar proyectos de desarrollo web y aplicaciones móviles.
- Documentar las tecnologías y herramientas utilizadas.
- Mostrar experiencia práctica en el desarrollo de soluciones digitales.
- Facilitar el acceso a proyectos publicados y demostraciones.
- Servir como carta de presentación para oportunidades laborales y colaboraciones.
- Centralizar información profesional y técnica en un único sitio.

---

## 🏗️ Arquitectura y organización

El proyecto utiliza una arquitectura estática, desarrollada directamente con HTML, CSS y JavaScript, sin depender de frameworks de frontend ni de un proceso de compilación.

La estructura actual del repositorio es:

```text
Portfolio/
│
├── .nojekyll
├── LICENSE
├── README.md
├── index.html
│
└── proyectos/
    ├── beestore.md
    ├── feeloop.md
    ├── fichakape.md
    └── plazakape.md
```

### Descripción de los archivos

| Archivo / Directorio | Responsabilidad |
|---|---|
| `index.html` | Página principal del portafolio. Contiene la interfaz, estilos y lógica de interacción. |
| `.nojekyll` | Evita el procesamiento del sitio mediante Jekyll en GitHub Pages. |
| `LICENSE` | Archivo de licencia del repositorio. |
| `proyectos/` | Directorio que contiene la documentación individual de los proyectos. |
| `beestore.md` | Documentación del proyecto BeestoreCR. |
| `feeloop.md` | Documentación de FeeLoop. |
| `fichakape.md` | Documentación de FichaKape. |
| `plazakape.md` | Documentación de PlazaKape. |

### Organización interna de `index.html`

La página principal concentra la estructura visual, los estilos y el comportamiento del sitio.

Entre sus elementos técnicos destacan:

- Estructura semántica HTML5.
- Estilos CSS integrados en el documento.
- Variables CSS para colores, tipografía y elementos visuales.
- Diseño adaptable mediante media queries.
- Interacciones implementadas con JavaScript.
- Metadatos SEO y Open Graph.
- Configuración de seguridad mediante Content Security Policy.

Esta decisión permite mantener una implementación ligera y sencilla de desplegar, sin dependencias externas de ejecución.

---

## 🎨 Diseño e interfaz

El portafolio utiliza una identidad visual oscura con una estética editorial y minimalista.

### Características visuales

- Fondo oscuro y superficies diferenciadas.
- Tonalidades cálidas y acentos dorados.
- Tipografía serif para encabezados.
- Tipografía sans-serif para contenido general.
- Tarjetas para presentar proyectos.
- Transiciones y animaciones de entrada.
- Navegación adaptable a dispositivos móviles.
- Elementos interactivos con estados visuales.
- Diseño responsive.

### Efectos e interacciones

La implementación CSS contempla diferentes recursos de interacción:

- Navegación fija en la parte superior.
- Indicador de progreso de desplazamiento.
- Efectos hover en enlaces y tarjetas.
- Animaciones de aparición mediante clases de revelado.
- Menú adaptable para pantallas pequeñas.
- Presentación visual tipo blueprint en la sección principal.
- Efectos de exploración y revelado visual.
- Diálogos para presentar información adicional de proyectos.
- Animaciones de líneas de tiempo y elementos de contenido.

También se contemplan las preferencias de accesibilidad para usuarios que solicitan movimiento reducido mediante `prefers-reduced-motion`.

---

# 🚀 Proyectos documentados

El repositorio incluye cuatro fichas individuales que describen proyectos desarrollados para clientes o como productos independientes.

## 1. BeestoreCR

**Tipo:** Plataforma de comercio electrónico.

**Sitio web:** https://beestorecr.com

BeestoreCR es una plataforma de comercio electrónico desarrollada para un cliente, orientada a la comercialización y administración de productos mediante una tienda en línea.

### Funcionalidades documentadas

- Catálogo de productos.
- Gestión de productos.
- Visualización de información de productos.
- Navegación orientada al comercio electrónico.
- Funcionalidades de compra.
- Diseño responsive.
- Gestión de información mediante base de datos.

### Tecnologías

| Área | Tecnologías |
|---|---|
| Frontend | React, HTML, CSS, JavaScript |
| Backend | PHP |
| Base de datos | MySQL, SQL |

### Participación

- Análisis de requerimientos.
- Diseño de interfaces.
- Desarrollo frontend.
- Implementación de funcionalidades comerciales.
- Desarrollo de lógica de negocio.
- Integración con la base de datos.
- Adaptación a las necesidades del cliente.

**Estado:** Proyecto desarrollado para un cliente.

---

## 2. FeeLoop

**Tipo:** Aplicación móvil de finanzas personales.

**Sitio web:** https://feeloop.kapedigital.com

FeeLoop es una aplicación orientada a la administración de finanzas personales. Su propósito es facilitar el registro, organización y seguimiento de ingresos y gastos.

La aplicación busca ofrecer una herramienta sencilla para comprender los hábitos financieros y mantener un mayor control sobre el dinero.

### Funcionalidades documentadas

- Registro de ingresos.
- Registro de gastos.
- Organización de movimientos financieros.
- Consulta del historial de transacciones.
- Gestión de información financiera personal.
- Almacenamiento local de información.
- Interfaz orientada al seguimiento financiero.
- Estructura preparada para futuras funcionalidades.

### Tecnologías

| Área | Tecnologías |
|---|---|
| Framework | Flutter |
| Lenguaje | Dart |
| Base de datos | SQLite |

### Participación

- Diseño de la estructura de la aplicación.
- Desarrollo de interfaces móviles.
- Modelado de datos.
- Implementación de almacenamiento local.
- Desarrollo de funcionalidades principales.
- Organización de la arquitectura.

**Estado:** Proyecto en desarrollo y evolución.

---

## 3. FichaKape

**Tipo:** Sistema web de gestión y cotización de recetas.

**Sitio web:** https://fichakape.kapedigital.com

FichaKape es una herramienta digital diseñada para panaderías, restaurantes y emprendimientos gastronómicos.

Su objetivo es centralizar la información de recetas e ingredientes, registrar costos de producción y facilitar la cotización de productos.

### Funcionalidades documentadas

- Gestión de recetas.
- Administración de ingredientes.
- Registro de costos.
- Administración de cantidades.
- Cálculo de costos de recetas.
- Cotización de productos.
- Organización de información.
- Consulta de recetas.
- Administración mediante interfaz web.
- Persistencia de información en base de datos.

### Tecnologías

| Área | Tecnologías |
|---|---|
| Frontend | TypeScript, Next.js, HTML, CSS, JavaScript |
| Backend | TypeScript, Node.js |
| Comunicación | REST APIs |
| Base de datos | PostgreSQL, SQL |

### Participación

- Diseño de arquitectura.
- Diseño y desarrollo de interfaces.
- Desarrollo frontend.
- Desarrollo backend.
- Implementación de lógica de negocio.
- Modelado de datos.
- Integración con la base de datos.
- Desarrollo de funcionalidades de gestión y cotización.

**Estado:** Proyecto en desarrollo y evolución.

---

## 4. PlazaKape

**Tipo:** Plataforma web SaaS / Multi-tenant.

**Sitio web:** https://plazakape.com

PlazaKape es una plataforma desarrollada para facilitar la digitalización de comercios locales.

Su propuesta consiste en proporcionar a diferentes negocios un espacio digital propio desde el cual puedan mostrar sus productos, administrar su información comercial y facilitar la comunicación con sus clientes.

### Funcionalidades documentadas

- Espacios web independientes para cada negocio.
- Catálogos digitales.
- Gestión de productos.
- Perfiles empresariales.
- Pedidos mediante WhatsApp.
- Panel de administración.
- Gestión de información comercial.
- Métricas de visitas.
- Configuración SEO.
- Diseño responsive.
- Soporte para dominios personalizados.
- Soporte para subdominios.
- Arquitectura orientada a múltiples comercios.

### Tecnologías

| Área | Tecnologías |
|---|---|
| Frontend | TypeScript, Next.js, HTML, CSS, JavaScript |
| Backend | TypeScript, Node.js |
| Comunicación | REST APIs |
| Base de datos | PostgreSQL, SQL |

### Participación

Proyecto independiente en el que se desarrolla integralmente la plataforma.

Responsabilidades:

- Diseño de arquitectura.
- Diseño y desarrollo de interfaces.
- Desarrollo frontend.
- Desarrollo backend.
- Diseño y administración de bases de datos.
- Implementación de APIs.
- Desarrollo del sistema administrativo.
- Configuración de dominios y subdominios.
- Despliegue y mantenimiento.
- Evolución continua del producto.

**Estado:** Proyecto activo y en evolución.

---

# 🛠️ Tecnologías y conocimientos representados

A partir de los proyectos documentados, el portafolio presenta experiencia práctica en diferentes áreas del desarrollo de software.

### Desarrollo frontend

- HTML5
- CSS3
- JavaScript
- TypeScript
- React
- Next.js

### Desarrollo backend

- PHP
- Node.js
- REST APIs

### Desarrollo móvil

- Flutter
- Dart

### Bases de datos

- MySQL
- PostgreSQL
- SQLite
- SQL

### Herramientas y tecnologías complementarias

- Git
- GitHub
- Diseño responsive
- Integración de sistemas
- Desarrollo de aplicaciones web
- Desarrollo de aplicaciones móviles
- Arquitectura de software
- Despliegue de aplicaciones

---

# ⚙️ Instalación y ejecución

Este proyecto es una página web estática. No necesita instalar dependencias ni configurar un servidor backend para visualizarse.

### Requisitos

- Navegador web moderno.
- Git (opcional).
- Editor de código (recomendado: Visual Studio Code).

### Clonar el repositorio

```bash
git clone https://github.com/CarlosPetersenWebDeveloper/Portfolio.git
```

### Acceder al directorio

```bash
cd Portfolio
```

### Ejecutar localmente

La forma más sencilla es abrir `index.html` directamente en el navegador.

También se puede utilizar la extensión Live Server de Visual Studio Code.

1. Abrir el proyecto en Visual Studio Code.
2. Instalar Live Server.
3. Seleccionar `index.html`.
4. Presionar **Open with Live Server**.

No es necesario ejecutar `npm install`, `npm run build` ni instalar frameworks.

---

# 🌐 Despliegue

El proyecto está preparado para funcionar mediante **GitHub Pages**.

Dirección pública:

https://carlospetersenwebdeveloper.github.io/Portfolio/

Para actualizar el sitio:

```bash
git add .
git commit -m "Actualización del portafolio"
git push origin main
```

GitHub Pages publica los cambios desde la rama configurada en los ajustes del repositorio.

---

# 🔐 Seguridad y buenas prácticas

La implementación de `index.html` incluye diferentes medidas orientadas a mejorar la seguridad y el comportamiento del sitio.

### Content Security Policy (CSP)

Se define una política de seguridad mediante el encabezado meta `Content-Security-Policy`.

La configuración inspeccionada contempla:

- Bloqueo de recursos por defecto mediante `default-src 'none'`.
- Restricción de imágenes a recursos locales y datos embebidos.
- Estilos autorizados mediante hash SHA-256.
- Scripts autorizados mediante hash SHA-256.
- Restricción de la etiqueta base mediante `base-uri 'none'`.
- Bloqueo de envíos de formularios mediante `form-action 'none'`.

### Otras medidas

- Configuración de `referrer` mediante `strict-origin-when-cross-origin`.
- Uso de `focus-visible` para navegación accesible.
- Diseño adaptable a dispositivos móviles.
- Consideración de preferencias de movimiento reducido.
- Metadatos para motores de búsqueda y redes sociales.

---

# 📂 Documentación de proyectos

Cada proyecto cuenta con un archivo Markdown independiente dentro de `proyectos/`.

| Documento | Contenido |
|---|---|
| [BeestoreCR](proyectos/beestore.md) | Descripción, funcionalidades, tecnologías y participación. |
| [FeeLoop](proyectos/feeloop.md) | Descripción de la aplicación financiera y su implementación. |
| [FichaKape](proyectos/fichakape.md) | Características del sistema de gestión de recetas. |
| [PlazaKape](proyectos/plazakape.md) | Descripción de la plataforma SaaS y sus funcionalidades. |

Esta organización permite mantener la información de cada proyecto separada de la implementación visual del portafolio.

---

# 👨‍💻 Autor

**Carlos Petersen Calderón**

Desarrollador web independiente y estudiante de Dirección de Empresas en la Universidad de Costa Rica.

Interesado en el desarrollo de software, la automatización de procesos, la creación de productos digitales y la aplicación de tecnología para resolver problemas reales.

### Enlaces

- **GitHub:** https://github.com/CarlosPetersenWebDeveloper
- **Portafolio:** https://carlospetersenwebdeveloper.github.io/Portfolio/
- **Kape Digital:** https://kapedigital.com

---

# 📄 Licencia

El repositorio incluye un archivo `LICENSE` en su directorio raíz. Para conocer las condiciones exactas de uso, distribución y modificación, consultar directamente ese archivo.

---

<p align="center">
  Desarrollado con dedicación en Costa Rica 🇨🇷
  <br>
  <strong>Carlos Petersen Calderón</strong>
</p>
