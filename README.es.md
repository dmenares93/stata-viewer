<div align="right">
  <a href="README.md">English</a> | <b>Español</b>
</div>

# Stata Viewer

![Captura de Stata Viewer](https://raw.githubusercontent.com/dmenares93/stata-viewer/main/media/image.png)

Abre archivos `.dta` de Stata dentro de Visual Studio Code y revísalos como tabla, sin salir del editor.

## Por qué existe esta extensión

Trabajar con archivos `.dta` normalmente implica cambiarse a Stata solo para inspeccionar variables, revisar etiquetas, filtrar filas o hacer una tabulación rápida de una variable.

Esta extensión apunta justo a ese trabajo acotado:

- abrir el dataset,
- entender su estructura,
- inspeccionar filas,
- filtrar y ordenar rápidamente,
- revisar labels y value labels,
- obtener una tabulación o resumen rápido de una variable.

No intenta reemplazar Stata. Sirve para inspección rápida, exploración liviana y revisión de datos dentro de VS Code.

## Qué hace hoy

- Abre archivos `.dta` en una vista de tabla personalizada de solo lectura.
- Carga las filas mostrando progreso.
- Usa paginación para datasets grandes.
- Filtra filas con expresiones booleanas estilo Stata.
- Ordena por una o varias columnas.
- Muestra variable labels y value labels.
- Permite ocultar o mostrar columnas desde la barra lateral.
- Incluye un explorador de variables con tabulación y estadísticas resumen.
- Se refresca cuando el archivo cambia.

## Qué no hace

- No es un editor de datos.
- No escribe cambios de vuelta al archivo `.dta`.
- No pretende reemplazar a Stata para estimación, scripting o gestión completa de datos.

## Instalación

1. Instala la extensión desde el Visual Studio Marketplace.
2. Abre cualquier archivo `.dta` en VS Code.
3. VS Code lo abrirá con el editor personalizado **Stata Data Viewer**.

## Cómo se usa

### Vista de tabla

- Haz clic en un archivo `.dta` para abrirlo.
- Usa la barra superior para filtrar filas.
- Haz clic en los encabezados para ordenar.
- Usa la barra lateral para buscar variables y ocultar o mostrar columnas.
- Activa o desactiva las etiquetas según cómo quieras inspeccionar el archivo.

### Filtros

La caja de filtro acepta expresiones booleanas sobre variables.

Ejemplos:

- `edad > 30`
- `treatment == 1`
- `edad > 30 & treatment == 1`
- `sexo == "M"`
- `ingreso >= 500000`

Si la expresión es inválida, el visor muestra el error en vez de fallar de forma silenciosa.

### Orden

- Un clic ordena ascendente.
- Otro clic ordena descendente.
- Se puede combinar orden en múltiples columnas.

### Explorador de variables

Para cada variable, el explorador puede mostrar:

- tablas de frecuencia para variables categóricas o con etiquetas,
- estadísticas resumen para variables numéricas,
- un filtro adicional solo para esa tabulación,
- la opción de combinar ese filtro con el filtro general activo en la tabla.

## Casos de uso

- Revisar un dataset en un repo de investigación sin abrir Stata.
- Verificar si un `.dta` generado quedó bien.
- Inspeccionar labels, variables codificadas y value labels.
- Hacer QA rápido sobre exportaciones de datos.
- Explorar un archivo mientras escribes código o documentación en VS Code.

## Notas de rendimiento

- Los archivos grandes están soportados, pero el tiempo de carga depende del tamaño del archivo y de la memoria disponible.
- El visor está optimizado para inspección, por eso pagina las filas en vez de renderizar todo de una sola vez.

