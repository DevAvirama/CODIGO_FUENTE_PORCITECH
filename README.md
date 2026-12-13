# PorciTech

Plataforma de gestión porcina hecha en equipo como proyecto productivo del SENA (ADSO), para la unidad porcícola del CTPI Regional Cauca: control de peso, trazabilidad sanitaria, reproducción, alimentación e inventario.

Este repositorio reúne la orquestación con Docker Compose y la documentación. El código de cada módulo está en su propio repositorio.

## Módulos

| Módulo | Repositorio | Tecnologías |
| --- | --- | --- |
| Web | [porcitech-nextjs](https://github.com/DevAvirama/porcitech-nextjs) | Next.js, React, Tailwind CSS |
| API | [api_porcitech](https://github.com/DevAvirama/api_porcitech) | FastAPI, PostgreSQL, TimescaleDB |
| Visión artificial | [Vision_Artificial](https://github.com/DevAvirama/Vision_Artificial) | YOLOv8n-seg, OpenCV, ArUco |
| App móvil | [porcitech_mobile](https://github.com/DevAvirama/porcitech_mobile) | Flutter, Riverpod |

## Documentación

- [Manual de usuario](MANUAL_DE_USUARIO.md)
- [Manual de diseño técnico](MANUAL_DISENO_TECNICO.md)
- Capturas en [`docs/assets/screenshots`](docs/assets/screenshots)

## Despliegue

`docker-compose.yml` es para desarrollo y `docker-compose.prod.yml` para producción. `docker-compose.yml` construye desde las subcarpetas `porcitech-nextjs`, `porcitech-backend` (el repo `api_porcitech`) y `vision-artificial` (`Vision_Artificial`). Las variables de entorno van en un archivo `.env`, que no se versiona.

## Demo

La demo en [porcitech.me](https://porcitech.me) corre en Microsoft Azure y se enciende solo para demostraciones. El caso de estudio está en [santiagoavirama.dev/proyectos/porcitech](https://santiagoavirama.dev/proyectos/porcitech).
