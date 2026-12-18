# Biblioteca Universitaria: Préstamo a Domicilio

Proyecto semestral de Desarrollo de Software V (8400) · II semestre de 2026.
Universidad Tecnológica de Panamá, Centro Regional de Veraguas · Profesor José Peralta B.

## Descripción

Sitio web que explica el servicio de préstamo a domicilio, muestra los ejemplares disponibles y permite consultar y renovar los préstamos de una cuenta. Incluye un formulario de solicitud y una página de créditos.

La solución utiliza HTML5, CSS3 y JavaScript nativos. Los datos del catálogo y de la cuenta se cargan desde archivos JSON mediante HTTP. El sitio es estático: las renovaciones se mantienen en memoria hasta recargar la página y el formulario valida los datos sin registrarlos en un servidor.

## Equipo 03 · Grupo 4GS121

| Integrante | Código | Aporte |
| --- | --- | --- |
| Noriel Barrios | 4GS121-03 | RC1: página de créditos |
| Victorio Cibala | 4GS121-04 | RC2: fecha de actualización del catálogo |
| Hector Uribe | 4GS121-15 | RC3: aviso de renovación legible |

## Cómo abrir el proyecto

- Sitio publicado: https://noriel-barrios.github.io/2026ii-dsv-proyecto-4gs121-eq03/
- Repositorio: https://github.com/noriel-barrios/2026ii-dsv-proyecto-4gs121-eq03

Para ejecutarlo localmente, descarga o clona el repositorio y abre la carpeta `docs/` con Live Server. También puedes ejecutar desde esa carpeta:

```bash
python -m http.server 8000
```

Abre http://localhost:8000/ en el navegador. Es necesario un servidor HTTP para que el menú y los datos JSON se carguen correctamente.

## Estructura

- `index.html`: descripción del servicio y reglas de préstamo.
- `catalogo.html`: colección general, fecha de actualización y préstamos activos.
- `prestamo.html`: formulario de solicitud.
- `creditos.html`: equipo, proyecto, fuentes y licencias.
- `menu.html`: menú compartido.
- `data/`: archivos JSON del catálogo y la cuenta.
- `assets/`: hojas de estilo, scripts, fuente tipográfica y logotipo.

## Fuentes y licencias

Reglamento de Servicios Bibliotecarios del Sistema de Bibliotecas de la UTP, citado en el sitio. La fuente Lora se distribuye bajo la SIL Open Font License, incluida en `assets/fonts/OFL.txt`.
