<a name="readme-top"></a>

<div align="center">


# Backline · Catálogo y cotizaciones

Sitio web que desarrollé para un cliente real, dedicado al alquiler de equipos musicales.

**Proyecto comercial · Código de producción privado.**

[Ver sitio web](https://backline.com.co/) · [Explorar catálogo](https://www.backline.com.co/carrito)

</div>

<details>
<summary>Tabla de contenidos</summary>

- [¿Por qué nació?](#por-qué-nació)
- [Características principales](#características-principales)
  - [Capturas de pantalla](#capturas-de-pantalla)
- [Arquitectura](#arquitectura)
- [Disponibilidad del código](#disponibilidad-del-código)
- [Stack tecnológico](#stack-tecnológico)

</details>

## ¿Por qué nació?

El cliente necesitaba mostrar sus instrumentos y equipos de alquiler de una manera clara y facilitar la preparación de una cotización por evento. Desarrollé la web con un catálogo navegable y un flujo que organiza las solicitudes según fechas, artistas y equipos.

## Características principales

- Catálogo, filtros, búsqueda y páginas de producto.
- Selección de equipos y asignación a artistas y días del evento.
- Sistema de solicitudes con número de cotización. La versión de producción integra la generación de documentos y el envío por correo mediante Resend.
- Interfaz adaptable a escritorio y móvil.

### Capturas de pantalla

#### Página principal

![Página principal de Backline](https://github.com/user-attachments/assets/a1e9801c-4aa2-45fb-afc4-641f47933ef0)

#### Catálogo

![Catálogo real de Backline con productos y filtros cargados](https://github.com/user-attachments/assets/406e0253-9603-472e-9e4b-0978fe4b3a2e)

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Arquitectura

El siguiente diagrama resume el flujo funcional de la plataforma, desde la selección de equipos hasta la solicitud de cotización.

```mermaid
flowchart TD
 A[Catálogo y filtros] --> B[Estado de cotización]
 B --> C[Solicitud por evento]
 C --> D[API de cotización]
 D --> E[Ticket y correo configurado]
```

1. El usuario navega por el catálogo, busca y filtra los equipos disponibles.
2. Los equipos seleccionados se mantienen en el estado de cotización y se organizan por artista y día del evento.
3. La solicitud recoge la información del evento y se envía al sistema de cotización.
4. La versión de producción gestiona el número de cotización, la generación de documentos y el envío por correo mediante Resend.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Disponibilidad del código

Backline es un proyecto comercial en producción. Su código fuente es privado y no se distribuye ni se ofrece para contribuciones públicas. Este repositorio público funciona exclusivamente como showcase: presenta la descripción del proyecto, sus funcionalidades, capturas de la web real, arquitectura a alto nivel y tecnologías empleadas. **No contiene el código fuente, una demo ejecutable, credenciales ni datos privados del cliente.** El sitio web y su catálogo pueden consultarse mediante los enlaces anteriores.

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| Next.js, React, TypeScript | Aplicación web |
| Tailwind CSS | Diseño |
| React Context | Estado de la cotización |
| Resend | Integración de correo configurable |

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>
