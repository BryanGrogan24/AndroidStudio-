# Primera aplicación Android

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

Registro local de personas con búsqueda por ID, edición, eliminación y consulta del listado.

## Equipo de trabajo

- [Bryan Grogan](https://github.com/BryanGrogan24)

## Capturas / Demo

![Primera aplicación Android · vista principal](docs/screenshots/main.png)

**Demostración propuesta.** Registrar una persona ficticia, buscarla por ID, cambiar el apellido y volver a abrir la app. Verificar el listado y eliminar el registro.

## Funcionalidad

- [x] Definir el contrato de la base de datos y la tabla dinámica. [Commit 3424791](https://github.com/BryanGrogan24/AndroidStudio-/commit/3424791016ba4624a4b444d352c99e2968460861)
- [x] Conectar la actividad principal con la pantalla de listado. [Commit b49b71a](https://github.com/BryanGrogan24/AndroidStudio-/commit/b49b71a8595159eec23f082a37ac792c28d8c4d6)
- [x] Integrar la versión final de la pantalla de registro. [Commit 6933f4d](https://github.com/BryanGrogan24/AndroidStudio-/commit/6933f4d80988a778896692af9cc3d1f289c21f21)

## Tecnologías

`Java` | `Android Studio` | `XML` | `SQLite` | `Gradle`

## Ejecución

Con Git instalado y acceso al repositorio, partir de un directorio nuevo.

```bash
git clone https://github.com/BryanGrogan24/AndroidStudio-.git proyecto
cd proyecto
```

Instalar Android Studio y Android SDK 37. Abrir la raíz que contiene `settings.gradle.kts`, sincronizar Gradle y seleccionar un dispositivo o emulador API 26 o superior. Ejecutar el módulo `app` con Run. Para compilar desde Windows usar `./gradlew.bat assembleDebug`.

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 3 |
| Issues / PRs fusionados | 0 / 0 |
| Cobertura de pruebas | Sin porcentaje verificado |
| Última actualización | 2026-11-12 |

Corte del 17 de diciembre de 2026 sobre [`main` · 6933f4d](https://github.com/BryanGrogan24/AndroidStudio-/commit/6933f4d80988a778896692af9cc3d1f289c21f21). El recuento incluye los commits alcanzables desde esa revisión, incluidos los del equipo. Las incidencias y los PR corresponden al repositorio completo.

## Reflexión y Aprendizajes

**Habilidad y conceptos aplicados.** El contrato de SQLite mantiene alineados los nombres de columnas entre la escritura y la lectura. Separar el listado simplifica la interfaz, pero puede dejar datos antiguos al regresar si no se repite la consulta.

**Qué funcionó bien.** El contrato de datos permite reutilizar la definición de las columnas en distintas pantallas.

**Qué se podría mejorar.** Automatizar el ciclo de alta, actualización y baja, incluyendo un ID duplicado y una tabla vacía.
