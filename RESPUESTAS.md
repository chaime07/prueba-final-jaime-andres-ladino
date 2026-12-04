# Respuestas - Prueba práctica individual

## a. ¿Qué diferencia hay entre fork, clone y rama?
- **Fork:** Es una copia completa de un repositorio ajeno que se crea en tu propia cuenta de GitHub, lo que te permite hacer cambios sin afectar el proyecto original y luego proponer mejoras mediante un pull request.
- **Clone:** Es descargar una copia local de un repositorio remoto a tu computador para poder trabajar en él con Git.
- **Rama (branch):** Es una línea de desarrollo independiente dentro del mismo repositorio que permite trabajar en nuevas funcionalidades o correcciones sin alterar la rama principal (`main`).

## b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
- **`git revert`:** Se usa cuando el commit ya se subió a un repositorio remoto compartido (`push`). Crea un nuevo commit que deshace los cambios del commit anterior sin reescribir el historial.
- **`git reset --soft`:** Se usa en commits locales que aún no se han subido al remoto, cuando quieres deshacer el commit pero mantener los cambios preparados (en el área de *staging*) para corregirlos o volver a hacer el commit.

## c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?
Siguiendo el versionado semántico (`MAYOR.MENOR.PARCHE`):
- Si se agrega una nueva funcionalidad compatible hacia atrás, sigue la versión **1.3.0** (sube el número menor y el parche vuelve a 0).
- Si se corrige un error compatible hacia atrás, sigue la versión **1.2.1** (sube el número de parche).

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
Un **pull request (PR)** sirve para proponer e integrar los cambios de una rama hacia otra (por ejemplo, hacia `main`) de forma controlada. Debe revisarlo otra persona para detectar errores o bugs a tiempo, verificar la calidad y legibilidad del código, evitar conflictos o fallos en producción y compartir conocimiento dentro del equipo.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
No se deben subir archivos con información sensible o credenciales (como archivos `.env`, contraseñas, tokens o llaves privadas), archivos temporales, dependencias pesadas (`node_modules`, entornos virtuales) ni archivos generados por compilación o del sistema operativo. Se evita configurando el archivo `.gitignore` con los patrones de los archivos o carpetas que Git debe ignorar antes de hacer `git add` y `git commit`.
