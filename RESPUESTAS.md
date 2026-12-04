# Respuestas - Prueba Final

## 19a. ¿Qué diferencia hay entre fork, clone y rama?

- **Fork**: es hacer una copia de un repositorio ajeno en tu propia cuenta de GitHub (queda en la nube, bajo tu usuario). Te permite experimentar sin afectar el proyecto original.
- **Clone**: es descargar una copia completa de un repositorio a tu computadora local, incluyendo todo su historial de commits.
- **Rama (branch)**: es una línea de desarrollo paralela dentro del mismo repositorio. Te permite trabajar en una funcionalidad o arreglo sin tocar el código principal hasta que esté listo.

---

## 19b. ¿Cuándo se usa git revert y cuándo git reset --soft?

- **git revert**: se usa para deshacer un commit que ya fue subido a un repositorio remoto/compartido. Crea un nuevo commit que aplica los cambios opuestos, por lo que es seguro y no reescribe el historial ajeno.
- **git reset --soft**: se usa para deshacer commits locales (que aún no se han subido) manteniendo los cambios en el área de staging. No debe usarse en ramas ya compartidas porque reescribe el historial y puede romper el trabajo de otros.

---

## 19c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?

Siguiendo versionado semántico (SemVer):

- **Agregar una funcionalidad** (nueva feature sin romper compatibilidad): la versión siguiente es **1.3.0** (se incrementa el número medio, *minor*).
- **Corregir un error** (bug fix): la versión siguiente es **1.2.1** (se incrementa el último número, *patch*).

---

## 19d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

Un **pull request (PR)** sirve para proponer que los cambios de una rama se integren en otra (por ejemplo, de una rama de funcionalidad a `main`). Permite ver qué cambió, discutirlo y decidir si se acepta.

Debe revisarlo otra persona para:
- Detectar errores o bugs antes de que lleguen al código principal.
- Asegurar que el código siga los estándares del equipo.
- Compartir conocimiento y evitar que solo una persona entienda cierta parte del proyecto.
- Evitar que se suba código roto o inseguro al repositorio.

---

## 19e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

No se deben subir:
- Contraseñas, tokens, claves privadas o secretos.
- Archivos de configuración con datos sensibles (por ejemplo `.env`).
- Dependencias instaladas (como `node_modules/`).
- Archivos compilados o binarios (`.exe`, `.class`, `.o`, etc.).
- Logs y archivos temporales del sistema (`.DS_Store`, `Thumbs.db`, etc.).

Se evita creando un archivo **`.gitignore`** en la raíz del repositorio y listando allí los nombres o patrones de archivos que Git debe ignorar (por ejemplo: `node_modules/`, `.env`, `*.log`).
