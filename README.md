# Alcance y presupuesto · Ecosistema WordPress Multisite Grupo Cyes

Documento técnico de alcance, limitaciones, checklist de despliegue y presupuesto para el ecosistema de cinco webs de Grupo Cyes.

**REV 04** · 312 horas · USD 9.360 (perfil de desarrollo, integración y sistemas)

## Contenido

Una sola página (`index.html`), sin dependencias ni build. Solo carga tipografías desde Google Fonts.

- Reparto de responsabilidades entre perfil de diseño y perfil de desarrollo
- Alcance funcional completo
- Inventario verificado de las tres webs actuales
- Presupuesto desglosado en 22 partidas
- Plan por fases, supuestos, cláusula de ajuste, exclusiones y dependencias
- Ocho limitaciones técnicas documentadas
- Checklist de despliegue con 89 verificaciones y contador de avance
- Matriz de riesgos, garantía y mantenimiento

## Editar

Los números viven en cuatro lugares de `index.html`:

- Barra superior: `<span class="bar-tot">`
- Bloque de cifras del encabezado: `<div class="stats">`
- Tabla de presupuesto: sección `id="s04"`
- Resumen final: `<div class="fsum">`

Si cambia el total de horas, actualizá también los porcentajes del gráfico de distribución (`data-w` en cada `.br-f`).
