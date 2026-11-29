# Estrategia de Branching (GitFlow) y Semantic Versioning

Este repositorio implementa **GitFlow** combinado con **Conventional Commits** y **Semantic Versioning (SemVer)** para garantizar trazabilidad, trabajo colaborativo en pareja y despliegues seguros.

---

## 1. Propósito y Uso de Cada Branch

| Rama | Origen | Destino (Merge vía PR) | Propósito y reglas de uso |
|---|---|---|---|
| **`main`** | Inicial | — | **Rama productiva.** Contiene exclusivamente código estable, probado, auditado y listo para despliegue. Protegida mediante *Branch Protection Rules* (exige Pull Request, mínimo 1 aprobación de un compañero y checks de CI/CD en verde). Cada versión liberada se etiqueta con un tag SemVer (`v1.0.0`, `v1.1.0`, `v1.1.1`). |
| **`develop`** | `main` | `release/*` → `main` | **Rama de integración continua.** Reúne las nuevas funcionalidades aprobadas por ambos integrantes antes de preparar un release. Cada `push` dispara compilación Docker, pruebas unitarias en contenedor, pruebas de integración/estrés/regresión/aceptación, Docker Scout y publicación en Docker Hub (`:develop`). |
| **`feature/*`** | `develop` | `develop` (PR) | **Desarrollo de funcionalidades.** Cada tarea o historia técnica se desarrolla en una rama aislada (ej. `feat/docker-ci`, `feat/security-quality-gates`, `feature/acceptance-and-cd`, `feature/gitflow-docs`) y se integra a `develop` mediante Pull Request con revisión cruzada. |
| **`release/*`** | `develop` | `main` y back-merge a `develop` | **Estabilización y empaquetado de versión.** Congela nuevas features, actualiza la versión en `package.json` (`1.1.0`), valida el pipeline completo en PR hacia `main` (incluyendo SonarCloud, Snyk, GHAS, Docker Scout y aceptación) y genera el tag correspondiente (`v1.1.0`) tras el merge. |
| **`hotfix/*`** | `main` | `main` y back-merge a `develop` | **Corrección urgente en producción.** Nace directamente desde `main` ante un defecto o vulnerabilidad crítica en producción, incrementa el número `PATCH` (`1.1.1`), pasa por Pull Request protegido con revisión + pipeline completo, dispara el despliegue simulado tras aprobación humana y se reintegra a `develop` para no perder el parche. |

---

## 2. Flujo GitFlow del Proyecto

```text
feature/* ──(PR + Review)──► develop ──► release/v1.1.0 ──(PR + CI/CD + Review)──► main (v1.1.0)
                                 ▲                                                   │
                                 └──────────(back-merge)─────────────────────────────┤
                                                                                     ▼
                                               hotfix/v1.1.1 ──(PR + CI/CD + Review)──► main (v1.1.1)
```

---

## 3. Semantic Versioning (`MAJOR.MINOR.PATCH`)

Seguimos la especificación **SemVer 2.0.0** (`vMAJOR.MINOR.PATCH`) apoyada en *Conventional Commits* (`commitlint.config.js` y `.releaserc`):

- **`MAJOR` (`X.0.0`):** Cambios incompatibles en la API o arquitectura (`BREAKING CHANGE`).
- **`MINOR` (`1.X.0`):** Nuevas funcionalidades compatibles hacia atrás (`feat:` — ej. paso de `v1.0.0` a **`v1.1.0`** al incorporar el servicio HTTP `/health`, `/api/validate`, pirámide de 5 pruebas y CD simulado).
- **`PATCH` (`1.1.X`):** Correcciones de errores o parches de seguridad compatibles hacia atrás (`fix:` — ej. paso de `v1.1.0` a **`v1.1.1`** en `hotfix/v1.1.1`).

---

## 4. Acciones de Versionamiento Utilizadas

- `git clone` / `git fork`: obtención del repositorio base del docente y trabajo distribuido.
- `git checkout -b` / `git switch`: aislamiento de ramas `feature/*`, `release/*` y `hotfix/*`.
- `git commit`: commits atómicos siguiendo Conventional Commits con cuerpo explicativo detallado.
- `git pull` / `git fetch`: sincronización previa para evitar conflictos antes de abrir PRs.
- `git push`: publicación de ramas y etiquetas (`--tags`) hacia el remoto.
- **Pull Request + Code Review**: revisión cruzada entre `isidro-benitez` y `raheneche` exigida por Branch Protection.
- `git merge`: integración controlada tras checks en verde y aprobación.
- `git tag -a`: etiquetado anotado de versiones (`v1.0.0`, `v1.1.0`, `v1.1.1`).
