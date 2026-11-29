# SIBEA — Sistema de Información de Beneficios y Apoyos

Aplicación web para gestionar los beneficios (alimentación, plan de datos, cívica) de los aprendices
del SENA, Centro Textil y de Gestión Industrial. Proyecto formativo ADSO, ficha 3425429.

## En resumen

- **Tecnologías:** PHP 8.2 (MVC por capas, sin framework), MySQL / MariaDB, Bootstrap, Composer.
- **Qué hace:** el aprendiz se postula a las convocatorias de beneficios, sube sus documentos y
  sigue su proceso; el administrador crea las convocatorias, carga los usuarios desde Excel, revisa
  las postulaciones y descarga la información en Excel. (El registro de pagos es la fase 2.)
- **Base de datos:** 23 tablas, 55 triggers y 5 procedimientos que protegen las reglas del negocio
  (roles, bloqueo de cuenta tras 3 intentos fallidos, auditoría de cambios).
- **Calidad:** más de 500 pruebas automáticas (PHPUnit) y análisis estático con PHPStan.
- **Pantallas:** catálogo en [`documentacion/entregables/Pantallas_SIBEA.pdf`](documentacion/entregables/Pantallas_SIBEA.pdf).
- **Autor:** Samuel David Hurtado Arango, líder técnico del equipo.

El proyecto está dividido en dos partes:

## `codigo/`: lo que hace funcionar la app (lo que se expone)

| Carpeta | Qué tiene | Por dónde empezar |
|---|---|---|
| `codigo/aplicacion/` | La app: el código PHP, las pantallas y las pruebas automáticas. | `codigo/aplicacion/LEEME.md`: cómo instalarla, cómo funciona por dentro y cómo correr las pruebas. |
| `codigo/base-de-datos/` | El script que crea la base de datos (`sibea.sql`), los datos iniciales, el usuario de la app y las pruebas de la base. | `codigo/base-de-datos/README.md` |

## `documentacion/`: los documentos del proyecto

| Carpeta | Qué tiene |
|---|---|
| `documentacion/entregables/` | Ficha del proyecto, matriz de requisitos y catálogo de pantallas (PDF). |
| `documentacion/specs/` | Qué se acordó construir: `001` (base de datos), `003` (la app) y `005` (el nombre SIBEA). |
| `documentacion/decisiones/` | Por qué la app se hizo en PHP puro por capas y no con Laravel. |

## Para ver la app funcionando

1. Crea la base de datos (paso 1.2 de `codigo/aplicacion/LEEME.md`).
2. Configura `codigo/aplicacion/config/config.local.php` (paso 1.4).
3. Desde la carpeta `codigo/aplicacion`, ejecuta `php -S 127.0.0.1:8080 -t public` y abre <http://127.0.0.1:8080>.
