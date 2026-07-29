# Alcance y presupuesto — Ecosistema WordPress Multisite

> ⚠️ **Versión superada.** Este archivo corresponde a la REV 03 (284 h · USD 8.520).
> La versión vigente es la **REV 04 (312 h · USD 9.360)** y vive en `index.html`.
> Los cambios y su justificación están en `report.md`. No usar estas cifras.

### Grupo Cyes · 5 dominios · Sistema centralizado de noticias · Bilingüe ES/EN

---

## Resumen ejecutivo

Desarrollo de un ecosistema de cinco webs corporativas sobre una **única instalación de WordPress Multisite**, con dominios independientes, maquetación con **tema Hello + Elementor**, un **sistema centralizado de gestión y distribución de noticias** (Distributor), gestión **bilingüe español/inglés** (WPML), SEO diferenciado entre publicación principal y copias distribuidas (Yoast + automatización propia), migración de las tres webs existentes y cumplimiento normativo RGPD en los cinco sitios.

Las cinco webs del ecosistema son: **Grupo Cyes**, **Cyes Infraestructuras**, **Vareser**, **Aristaria** y **Triturados El Cano**.

El proyecto se ejecuta con **dos perfiles diferenciados**: diseño y maquetación por un lado, y desarrollo, integración y sistemas por el otro. Este documento detalla el alcance completo del proyecto y presupuesta **el perfil de desarrollo, integración y sistemas**.

---

## 1. Reparto de responsabilidades

### 1.1 Diseño y maquetación — perfil de diseño

A cargo del diseñador/maquetador, con plantillas ya seleccionadas por el cliente.

- Desarrollo visual de las plantillas con **tema Hello + Elementor**.
- Maquetación de las páginas de cada uno de los cinco sitios (home, corporativas, servicios, contacto).
- Construcción de las plantillas de **listado** y **detalle de noticia** mediante Elementor Theme Builder.
- Responsividad y adaptación del diseño a los distintos dispositivos.
- Traducción de las plantillas Elementor dentro del editor visual (capa de maquetación de WPML).
- Coherencia de marca entre los cinco sitios.

**Esta partida se presupuesta por separado, por el perfil de diseño, y no está incluida en el importe de este documento.**

### 1.2 Desarrollo, integración y sistemas — perfil de desarrollo

Alcance presupuestado en este documento.

- Configuración de WordPress Multisite, red y mapping de los cinco dominios.
- Estructura base, tema hijo y componentes comunes reutilizables entre sitios.
- Integración y montaje de los cinco sitios sobre la maquetación entregada.
- Sistema centralizado de gestión y distribución de noticias.
- Configuración de Distributor y lógica de sincronización entre sitios.
- Desarrollo del mu-plugin de automatización SEO (noindex, sitemaps, web principal).
- Configuración multidioma WPML a nivel de sistema: hreflang, URLs, taxonomías, menús.
- Migración de las tres webs existentes, redirecciones 301 y validación SEO.
- RGPD: gestor de consentimiento, cookies, formularios y antispam en los cinco dominios.
- Analítica y etiquetado (GA4 + Google Tag Manager con respeto de consentimiento).
- Entorno de staging, procedimiento de sincronización y despliegue.
- Formación al equipo editorial y garantía posterior al lanzamiento.

---

## 2. Alcance funcional detallado

### 2.1 Arquitectura Multisite

- Una única instalación de WordPress Multisite con cinco sitios.
- Cinco dominios independientes mapeados a la red.
- Actualización centralizada de core, temas y plugins.
- Gestión unificada de usuarios y permisos en toda la red.
- Estructura preparada para incorporar nuevos sitios a futuro.

### 2.2 Sistema centralizado de noticias

- Creación de la noticia **desde un único punto de gestión** (previsiblemente la web del Grupo Cyes).
- Asociación de la noticia a una o varias empresas del grupo.
- Selección de las webs de destino donde debe publicarse.
- Selección de la **web principal para SEO**, variable noticia por noticia.
- Distribución del contenido completo a las webs seleccionadas.
- Sincronización automática de las actualizaciones realizadas sobre la publicación original.
- Sincronización de imagen destacada, imágenes insertadas, categorías, etiquetas, taxonomías y campos personalizados.
- Adaptación de las URLs de los archivos al dominio de destino.
- Vínculo trazable entre publicación principal y copias distribuidas.
- Consulta del estado de distribución y sincronización desde el backoffice.
- **La web del Grupo Cyes agrega automáticamente** todas las noticias del ecosistema.
- **Cada web corporativa muestra únicamente** las noticias asociadas a su empresa más las corporativas transversales seleccionadas para ella.
- Sin necesidad de que el equipo entre en cada dominio a crear o actualizar manualmente.

### 2.3 Configuración SEO

**Publicación principal**
- Indexable.
- Incluida en el sitemap de su dominio.
- Canonical autorreferente.
- Gestionada mediante Yoast SEO.

**Copias distribuidas**
- Accesibles y navegables para los usuarios.
- Configuradas como `noindex`.
- Excluidas del sitemap de su dominio.
- Sin canonical cruzado adicional.
- Vinculadas internamente con la publicación principal para gestión y sincronización.

**Automatización mediante mu-plugin**
- Se apoya exclusivamente en hooks y filtros documentados.
- No modifica el código de Distributor, Yoast ni WordPress.
- Mantiene la configuración cuando se actualiza la noticia.
- Actualiza correctamente los sitemaps de los cinco dominios.
- Permite cambiar posteriormente la web principal para SEO.
- Permite revisar el estado desde el backoffice.

### 2.4 Gestión bilingüe ES/EN

- Las cinco webs disponibles en español e inglés.
- Plugin recomendado: **WPML** (compatible con Multisite, Distributor, Yoast y Elementor).
- Gestión de hreflang entre las versiones principales ES/EN.
- Traducción de menús, taxonomías, formularios y URLs.
- Las versiones ES/EN de una noticia se gestionan de forma relacionada.
- **No se publica automáticamente** una versión traducida si el contenido correspondiente no está disponible.
- Contenidos y traducciones aportados o validados por el cliente. No se contempla traducción automática.

### 2.5 Usuarios y permisos

**Administrador de las webs**
- Acceso a la administración de red, los cinco sitios, configuración, plugins, usuarios y herramientas técnicas.
- Cambiar la web principal para SEO.
- Desvincular una publicación.
- Resolver incidencias de sincronización y gestionar excepciones.

**Gestores de contenido** (perfil transversal del equipo de comunicación)
- Crear y editar noticias.
- Asociarlas a una o varias empresas.
- Seleccionar webs de destino y web principal para SEO.
- Actualizar el contenido original y consultar el estado de distribución.
- Sin acceso a plugins, temas, configuración de red ni ajustes técnicos críticos.

Técnicamente estos usuarios se dan de alta como miembros de los cinco sitios con un **rol personalizado replicado en la red**. A nivel funcional siguen siendo un único perfil.

### 2.6 Protocolo de desvinculación

- Acción excepcional, disponible **solo para el administrador de las webs**.
- Al desvincular, la copia deja de recibir actualizaciones del original.
- Mantiene el estado `noindex` por defecto.
- No se convierte automáticamente en publicación indexable.
- Indicación clara en el backoffice de que la noticia ya no está sincronizada.
- El administrador puede cambiar posteriormente su estado SEO.
- La valoración de si el contenido está suficientemente adaptado es **editorial y SEO**, no una validación automática.

### 2.7 Migración de contenidos

Aplica a las tres webs existentes: **Grupo Cyes**, **Vareser** y **Aristaria**. Cyes Infraestructuras y Triturados El Cano se desarrollan desde cero, sin migración.

- Auditoría de contenidos y URLs actuales.
- Migración de los contenidos que se decida conservar.
- Migración de archivos, imágenes y documentos necesarios.
- Conservación o mejora de los metadatos SEO.
- Mapa de redirecciones 301 para las URLs que cambien.
- Revisión de enlaces internos.
- Comprobación y corrección de errores 404.
- Validación posterior al lanzamiento.
- Configuración de Search Console y envío de sitemaps.

### 2.8 Gestión de medios

- Duplicación técnica de imágenes en los sitios de destino (opción confirmada por el cliente).
- Sin biblioteca multimedia compartida en esta fase.
- Prevención de duplicaciones innecesarias dentro de un mismo sitio al actualizar una publicación varias veces.
- Sincronización de imagen destacada e imágenes insertadas en el contenido.
- Adaptación de las URLs de archivos al dominio de destino.
- Optimización de peso y formatos.
- Dimensionamiento del almacenamiento necesario.

### 2.9 RGPD, cookies y formularios

- Gestor de consentimiento de cookies con configuración **por dominio**.
- Bloqueo previo de cookies no esenciales.
- Integración con GA4 y Google Tag Manager respetando el consentimiento.
- Formularios con aceptación de política de privacidad y enlaces a textos legales.
- Sistema antispam.
- Registro y envío adecuado de los formularios.
- Configuración de destinatarios por empresa o tipo de consulta.

Los textos legales los proporciona o valida el cliente. Se presupuesta la **implementación técnica**, no la redacción jurídica.

### 2.10 Entorno de staging

- Réplica del entorno de producción con las mismas versiones y recursos.
- Protegido mediante autenticación.
- Bloqueado para indexación de buscadores.
- Procedimiento documentado de actualización y sincronización staging ↔ producción.
- Permite probar: actualizaciones de core y plugins, cambios en el sistema de distribución, cambios en Yoast, nuevas funcionalidades, migraciones, comportamiento de los cinco dominios, formularios y analítica.

---

## 3. Presupuesto — perfil de desarrollo, integración y sistemas

Tarifa aplicada: **USD 30 / hora**.

| # | Partida | Horas | Importe (USD) |
|---|---|---|---|
| 1 | Configuración WordPress Multisite (mapping nativo de dominios) | 8 | 240 |
| 2 | Tema hijo y componentes comunes | 14 | 420 |
| 3 | Integración y montaje — Grupo Cyes | 10 | 300 |
| 4 | Integración y montaje — Cyes Infraestructuras | 10 | 300 |
| 5 | Integración y montaje — Vareser | 10 | 300 |
| 6 | Integración y montaje — Aristaria | 10 | 300 |
| 7 | Integración y montaje — Triturados El Cano | 10 | 300 |
| 8 | Configuración multidioma WPML (sistema, hreflang, URLs) | 24 | 720 |
| 9 | Sistema centralizado de noticias | 40 | 1.200 |
| 10 | Configuración de Distributor | 4 | 120 |
| 11 | Desarrollo del mu-plugin de automatización SEO | 20 | 600 |
| 12 | Migración — Grupo Cyes (6 págs, 0 noticias) | 8 | 240 |
| 13 | Migración — Vareser (10 págs, ~110 noticias) | 20 | 600 |
| 14 | Migración — Aristaria (14 págs, 0 noticias) | 10 | 300 |
| 15 | Redirecciones 301 y validación SEO | 14 | 420 |
| 16 | Formularios, RGPD y gestor de cookies | 24 | 720 |
| 17 | Analítica y etiquetado (GA4 + GTM) | 10 | 300 |
| 18 | Entorno de staging (creación y procedimiento) | 6 | 180 |
| 19 | Despliegue a producción | 8 | 240 |
| 20 | Formación al equipo editorial | 6 | 180 |
| 21 | Contingencia de integración (Distributor + WPML + Elementor) | 18 | 540 |
| 22 | Garantía posterior al lanzamiento (30 días) | — | Incluida |
| | **TOTAL** | **284 h** | **USD 8.520** |

### Partidas no incluidas en este total

| Concepto | Responsable | Notas |
|---|---|---|
| Diseño y maquetación (Hello + Elementor, 5 webs) | Perfil de diseño | Presupuesto aparte |
| Licencia WPML Multilingual Agency | Cliente | Anual, según plan vigente |
| Licencia Elementor Pro | Cliente | Según nº de sitios / plan agencia |
| Distributor (10up) | — | Gratuito |
| Mantenimiento preventivo y correctivo | Perfil de desarrollo | Partida mensual opcional, post-garantía |
| Hosting, dominios, DNS, SSL | IT del cliente | — |

---

## 4. Plan por fases

**Fase 0 — Arranque y validación técnica**
Validación de requisitos con el equipo de IT, provisión de entornos de producción y staging, inventario definitivo de contenidos a migrar, cierre de la arquitectura de plantillas con el perfil de diseño.

**Fase 1 — Base Multisite y sistema común**
Instalación de la red, mapping de los cinco dominios, tema hijo y componentes comunes, configuración de Distributor, WPML y Yoast, desarrollo del mu-plugin de automatización SEO.

**Fase 2 — Montaje de los cinco sitios**
Integración de la maquetación entregada por el perfil de diseño en cada sitio, en ambos idiomas.

**Fase 3 — Sistema de noticias y distribución**
Flujo editorial centralizado, agregación automática en la web del Grupo, distribución bilingüe y sincronización entre sitios.

**Fase 4 — Migración**
Migración de Grupo Cyes, Vareser y Aristaria, redirecciones 301, validación SEO, configuración de Search Console.

**Fase 5 — RGPD y analítica**
Gestor de cookies, formularios, GA4/GTM con consentimiento, configurados y validados en staging.

**Fase 6 — Despliegue, formación y garantía**
Puesta en producción, formación del equipo editorial, inicio del periodo de garantía de 30 días.

*Los plazos por fase se confirman según disponibilidad y fecha de inicio acordada.*

---

## 5. Supuestos utilizados para la estimación

Si alguno de estos supuestos no se cumple, el presupuesto o los plazos pueden verse afectados.

- El **hosting cumple** los requisitos de la ficha técnica adjunta y es compatible con Multisite, WPML, Elementor y Distributor.
- El equipo de **IT del cliente provee** accesos, dominios, SSL y entorno de staging durante la Fase 0.
- La **maquetación visual** (Hello + Elementor) la entrega el perfil de diseño. Este presupuesto cubre la **integración del sistema sobre las plantillas entregadas**; la calidad visual y la responsividad del diseño son responsabilidad del perfil de maquetación.
- Las **noticias se editan como contenido estándar** de WordPress, **no con Elementor**. Elementor se reserva para páginas del sitio y para las plantillas de listado y detalle de noticia vía Theme Builder. Ver limitación 6.1.
- Los **contenidos y traducciones ES/EN** los aporta o valida el cliente. No se contempla traducción automática ni redacción de contenidos.
- Los **textos legales** los proporciona o valida el cliente.
- El **hreflang** opera entre las versiones principales ES/EN de cada noticia. Las copias distribuidas en `noindex` no se anuncian vía hreflang.
- Las **copias distribuidas** son neutras a efectos de posicionamiento: al configurarse como `noindex` sin canonical cruzado, no compiten con el original pero tampoco le aportan señal de autoridad. Es coherente con el criterio elegido por el cliente.
- El número de **plantillas por sitio** es acotado y se acuerda en Fase 0.
- Las **licencias** de WPML, Elementor Pro y demás plugins acordados corren a cargo del cliente.

### Inventario verificado de las webs actuales

Las partidas de migración (12, 13 y 14) **no se calculan sobre una hipótesis**: se han dimensionado a partir de una revisión directa de los tres sitios en producción.

| Web | Páginas | Noticias | Documentos | Elementor | Permalinks |
|---|---|---|---|---|---|
| Grupo Cyes | ~6 | 0 | ~4 PDF | 4.2.0 | Limpios |
| Vareser | ~10 | **~110** | ~4 PDF | 4.2.0 | Limpios |
| Aristaria | ~14 | 0 | ~6 PDF y certificados | 3.14.1 | `?page_id=` |

**Observaciones relevantes detectadas en la revisión:**

- **El volumen de noticias está concentrado en Vareser** (~110 entradas, 11 páginas de paginación). Grupo Cyes y Aristaria no tienen sección de noticias activa. Esto explica la diferencia de horas entre las tres migraciones.
- **Aristaria no usa permalinks amigables** (`?page_id=`). Todas sus URLs cambiarán en la migración, por lo que requiere mapa de redirecciones completo aunque el volumen sea bajo.
- **Grupo Cyes muestra un shortcode `[selector_idioma]` sin renderizar** en portada, indicio de una implementación multidioma previa incompleta. Se revisará el estado de la base de datos antes de configurar WPML.
- **Ninguna de las tres webs tiene versión en inglés operativa.** No hay traducciones que migrar: todo el contenido EN es nuevo y lo aporta el cliente.
- **Las tres webs ya funcionan sobre Elementor**, lo que da continuidad al stack elegido para el nuevo desarrollo.
- Las noticias de Vareser contienen enlaces externos y contenido embebido de redes sociales que requieren verificación individual tras la importación.

Si al abordar la migración el volumen real difiere de este inventario, la diferencia se ajusta a la tarifa de USD 30/hora previa validación del cliente.

---

## 6. Limitaciones técnicas conocidas

Se documentan de forma explícita para evitar expectativas incorrectas.

### 6.1 Elementor y distribución de noticias

El contenido maquetado con Elementor se almacena como **metadatos propios del post** (no en el contenido estándar de WordPress). Distributor sincroniza el contenido del post, por lo que maquetar noticias individuales con Elementor compromete la fiabilidad de la distribución y la sincronización entre sitios.

**Criterio adoptado:** las noticias se editan con el editor estándar. Las plantillas de listado y de detalle de noticia se construyen una sola vez con Elementor Theme Builder y se aplican a todas las noticias. Elementor se usa libremente en las páginas del sitio.

Este criterio debe respetarse durante toda la vida del proyecto: maquetar una noticia individual con Elementor puede romper su distribución.

### 6.2 Integración Distributor + WPML + noindex

La combinación de distribución de noticias bilingües, sincronización en ambos idiomas, mantenimiento del `noindex` en copias y gestión correcta de hreflang es el **punto de mayor complejidad técnica del proyecto**. Esta partida está cubierta dentro de la contingencia de integración (partida 21).

### 6.3 hreflang y copias en noindex

El hreflang se declara entre las versiones **principales indexables** ES/EN. Una copia configurada como `noindex` no debe anunciarse en hreflang, por coherencia con las directrices de buscadores.

### 6.4 Sesión entre dominios mapeados

Por seguridad de cookies, la sesión de administración no se comparte automáticamente entre dominios distintos. El flujo diario del gestor de contenidos se centraliza en el backoffice principal, pero el acceso puntual a la administración de un subsitio concreto puede requerir inicio de sesión en ese dominio.

### 6.5 Duplicación de medios

La duplicación de imágenes por sitio (opción elegida por el cliente) multiplica el peso de los medios en proporción al número de webs donde se distribuya cada noticia. Debe contemplarse en el dimensionamiento del almacenamiento.

### 6.6 Caché por dominio

Cada dominio requiere su propia configuración de caché; no se comparte entre sitios de la red. La caché debe poder purgarse selectivamente al distribuir o actualizar una noticia.

---

## 7. Exclusiones

Quedan fuera del presupuesto salvo acuerdo adicional:

- Diseño y maquetación visual (partida del perfil de diseño).
- Redacción de contenidos y traducción de textos.
- Redacción de textos legales.
- Migración de contenidos por encima del inventario verificado en el punto 5.
- Gestión de hosting, DNS, servidores y certificados (corresponde a IT del cliente).
- Campañas de marketing, SEO de contenidos continuado o link building.
- Mantenimiento evolutivo posterior al periodo de garantía (se ofrece como partida aparte).
- Traducción automática de contenidos.

---

## 8. Dependencias del equipo de IT del cliente

El calendario del proyecto depende de que IT provea en tiempo:

- Entorno de producción y staging con los requisitos de la ficha técnica.
- Los cinco dominios, DNS y certificados SSL.
- Accesos SSH/SFTP, base de datos y panel de hosting.
- Credenciales o permisos de Google Search Console, GA4 y GTM.
- Configuración de cron real del sistema.
- Sistema de copias de seguridad operativo.

Retrasos en estas dependencias trasladan los plazos de las fases afectadas.

---

## 9. Checklist previo al despliegue

Verificaciones obligatorias antes de pasar a producción. Todas se validan primero en staging.

### 9.1 Infraestructura

- [ ] PHP 8.2+ activo en el entorno.
- [ ] `max_input_vars` en 5000 o superior (crítico para WPML y Elementor).
- [ ] `memory_limit` en 512 MB.
- [ ] Los cinco dominios resuelven correctamente al servidor.
- [ ] SSL válido y activo en los cinco dominios, con redirección forzada HTTPS.
- [ ] Cron real del sistema configurado y `DISABLE_WP_CRON` activo.
- [ ] Backups automáticos operativos con restauración probada.
- [ ] Caché configurada e independiente por dominio.
- [ ] Purga de caché funcionando al distribuir o actualizar una noticia.

### 9.2 Red Multisite

- [ ] Domain mapping correcto en los cinco sitios.
- [ ] Rol personalizado de gestor de contenidos replicado en los cinco sitios.
- [ ] Usuarios gestores dados de alta como miembros de los cinco sitios.
- [ ] Permisos verificados: los gestores no acceden a plugins, temas ni configuración de red.
- [ ] Acceso del administrador a la administración de red comprobado.

### 9.3 Sistema de noticias y distribución

- [ ] Creación de noticia desde el punto centralizado funcionando.
- [ ] Selección de webs de destino operativa.
- [ ] Selección de web principal para SEO operativa y variable por noticia.
- [ ] Distribución completa a los sitios seleccionados verificada.
- [ ] Sincronización de actualizaciones del original verificada.
- [ ] Imagen destacada sincronizada correctamente.
- [ ] Imágenes insertadas en el contenido sincronizadas con URLs adaptadas al dominio de destino.
- [ ] Categorías, etiquetas y taxonomías sincronizadas.
- [ ] Campos personalizados sincronizados.
- [ ] Vínculo trazable original ↔ copias visible en el backoffice.
- [ ] Función de desvinculación operativa y restringida al administrador.
- [ ] Copia desvinculada mantiene `noindex` por defecto.
- [ ] Estado de sincronización consultable.
- [ ] Web del Grupo agregando automáticamente todas las noticias del ecosistema.
- [ ] Cada web corporativa mostrando solo sus noticias más las transversales seleccionadas.
- [ ] **Verificado que ninguna noticia esté maquetada con Elementor** (ver limitación 6.1).

### 9.4 SEO

- [ ] Publicación principal indexable, en sitemap y con canonical autorreferente.
- [ ] Copias distribuidas en `noindex`.
- [ ] Copias excluidas de los sitemaps de sus dominios.
- [ ] Sitemaps de los cinco dominios generándose correctamente.
- [ ] Cambio de web principal para SEO funcionando y reflejándose en sitemaps y metaetiquetas.
- [ ] Configuración SEO persistente tras actualizar una noticia.
- [ ] hreflang declarado solo entre versiones principales ES/EN.
- [ ] Redirecciones 301 de las tres migraciones cargadas y probadas.
- [ ] Rastreo de 404 ejecutado sin errores pendientes.
- [ ] Enlaces internos revisados post-migración.
- [ ] Search Console configurado para los cinco dominios y sitemaps enviados.
- [ ] `robots.txt` correcto en los cinco dominios.

### 9.5 Bilingüe

- [ ] Versiones ES y EN accesibles en los cinco sitios.
- [ ] URLs traducidas funcionando.
- [ ] Menús traducidos en los cinco sitios.
- [ ] Taxonomías traducidas.
- [ ] Formularios traducidos.
- [ ] Plantillas Elementor traducidas.
- [ ] Verificado que no se publique una traducción sin su contenido disponible.
- [ ] Distribución de noticias probada en ambos idiomas.

### 9.6 RGPD y formularios

- [ ] Gestor de consentimiento activo en los cinco dominios.
- [ ] Cookies no esenciales bloqueadas antes del consentimiento.
- [ ] GA4 y GTM disparando solo con consentimiento otorgado.
- [ ] Formularios con checkbox de política de privacidad y enlace a textos legales.
- [ ] Antispam activo y probado.
- [ ] Envío y registro de formularios verificado.
- [ ] Destinatarios correctos por empresa y tipo de consulta.
- [ ] Textos legales publicados y enlazados en los cinco sitios.

### 9.7 Rendimiento y calidad

- [ ] Core Web Vitals medidos en las cinco webs.
- [ ] Imágenes optimizadas en peso y formato.
- [ ] Revisión de responsividad en los cinco sitios (coordinada con el perfil de diseño).
- [ ] Almacenamiento dimensionado contemplando la duplicación de medios.

### 9.8 Staging y despliegue

- [ ] Staging protegido con autenticación.
- [ ] Staging bloqueado para indexación (`noindex` global + `robots.txt`).
- [ ] Procedimiento de sincronización staging ↔ producción documentado.
- [ ] Backup completo realizado inmediatamente antes del despliegue.
- [ ] Plan de rollback definido.
- [ ] Formación al equipo editorial realizada.
- [ ] Documentación de uso entregada.

---

## 10. Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Incompatibilidad del hosting con Multisite / WPML / Distributor | Alto | Validación con IT en Fase 0 antes de desarrollar |
| Conflictos de integración Distributor + WPML + Elementor | Alto | Cubierto por la contingencia de integración (partida 21) |
| Maquetación de noticias con Elementor rompiendo la distribución | Alto | Criterio documentado (6.1) + verificación en checklist 9.3 |
| Volumen de migración superior al inventario verificado | Bajo | Inventario revisado directamente sobre los sitios en producción |
| Retraso en accesos o entornos de IT | Medio | Dependencias explícitas y calendario condicionado |
| Cambios de alcance en número de plantillas | Medio | Cierre de plantillas en Fase 0 |
| Contenidos o traducciones no disponibles a tiempo | Medio | Dependencia del cliente, documentada |
| Crecimiento del almacenamiento por duplicación de medios | Bajo | Dimensionamiento previo y monitorización |

---

## 11. Garantía y mantenimiento

**Garantía posterior al lanzamiento: 30 días.**
Corrección sin coste de errores sobre el alcance entregado. No cubre nuevas funcionalidades, cambios de alcance ni incidencias derivadas de modificaciones realizadas por terceros.

**Mantenimiento preventivo y correctivo (opcional, post-garantía).**
Partida mensual que cubre actualizaciones de core, plugins y temas validadas en staging antes de producción, monitorización de la red, backups verificados y corrección de incidencias. Se presupuesta por separado.

---

## Resumen económico

| Concepto | Importe |
|---|---|
| Desarrollo, integración y sistemas — **284 horas a USD 30/h** | **USD 8.520** |
| Diseño y maquetación (Hello + Elementor, 5 webs) | Presupuesto del perfil de diseño |
| Licencias (WPML, Elementor Pro) | A cargo del cliente |
| Mantenimiento mensual post-garantía | Opcional, a presupuestar |

---

*Documento sujeto a revisión conjunta. Las partidas de migración están dimensionadas sobre el inventario verificado de las webs en producción.*
