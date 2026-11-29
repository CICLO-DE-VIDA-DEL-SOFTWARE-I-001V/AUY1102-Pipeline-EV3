# Arquitectura CI/CD, Aseguramiento de Calidad y Estrategia de Pruebas

## 1. Arquitectura del Pipeline (`.github/workflows/ci-cd.yml`)

```text
[push: develop | push: main | push: v* | pull_request: main]
                           │
                           ▼
            1. docker-build-and-test
       (Docker target test -> npm run test:unit)
       (Docker target production -> node:22-alpine)
                           │
        ┌──────────────────┼──────────────────────┐
        ▼                  ▼                      ▼
  2. docker-scout   3. acceptance-tests    4. Gates en PR a main:
 (CVEs críticos)   (Integration, Stress,    - sonarcloud (SAST/Cobertura)
                    Regression, Acceptance  - snyk (SCA + Snyk Code)
                    + Smoke Test contenedor)- dependency-review (GHAS)
        └──────────────────┼──────────────────────┘
                           ▼
               5. docker-publish (Docker Hub)
        (Solo si TODAS las compuertas anteriores pasan)
                           │ (en push a main / tag v*)
                           ▼
           6. deploy-production-sim [env: production]
         (Exige aprobación manual de Required Reviewers)
         (Pull desde Docker Hub -> run -> check /health)
```

---

## 2. Pirámide de Pruebas Implementada (`package.json`)

| Tipo de Prueba | Script npm | Ubicación | Propósito técnico |
|---|---|---|---|
| **Pruebas Unitarias** | `npm run test:unit` | `test/value-object/`, `test/quality/`, `test/unit/` | Validan unidades aisladas (Value Objects, sanitización XSS, consultas parametrizadas, validación CSRF, `CandidateName`, `resolveRoute`, `startServer`) de forma rápida y determinista, ejecutándose además **dentro del contenedor Docker**. |
| **Pruebas Integradas** | `npm run test:integration` | `test/integration/` | Levantan el servidor HTTP real (`createAppServer`) en puerto efímero y verifican la interacción conjunta entre router HTTP, Value Objects y sanitización HTML sobre peticiones `GET`/`POST`. |
| **Pruebas de Regresión** | `npm run test:regression` | `test/regression/` | Garantizan que defectos corregidos anteriormente (como `StringValueObject.isEmpty('')`, igualdad de Value Objects y mitigaciones XSS/SQLi/CSRF) no vuelvan a introducirse en nuevos cambios. |
| **Pruebas de Estrés** | `npm run test:stress` | `test/stress/` | Evalúan el comportamiento bajo carga concurrente enviando **100 peticiones simultáneas** a `/health` y verificando 100% respuestas HTTP `200` dentro de umbral de tiempo (`< 5000 ms`). |
| **Pruebas de Aceptación** | `npm run test:acceptance` + smoke test contenedor | `test/acceptance/` + job `acceptance-tests` | Validan criterios de aceptación BDD (*Given-When-Then*) y prueban el contenedor Docker compilado en vivo (`GET /health`, `GET /api/validate`) como compuerta obligatoria **antes** del despliegue en producción. |

---

## 3. Seguridad, Calidad y Consideraciones Éticas

- **Gestión ética de secretos:** Credenciales externas (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SONAR_TOKEN`, `SNYK_TOKEN`) resguardadas exclusivamente en **GitHub Secrets** e inyectadas por variables de entorno (`env:`), sin secretos en código ni en historial.
- **Análisis estático y de dependencias:**
  - **SonarCloud:** Quality Gate obligatorio (`-Dsonar.qualitygate.wait=true`), cobertura `>= 80%` en código nuevo, `0` issues abiertos y calificación de seguridad `A`.
  - **Snyk:** `snyk test --severity-threshold=high` (SCA) y `snyk code test --severity-threshold=high` (SAST).
  - **GitHub Advanced Security (GHAS):** Dependency Review en PRs, alertas de Dependabot, análisis CodeQL y Secret Scanning / Push Protection.
  - **Docker Scout:** Escaneo de CVEs sobre la imagen final (`node:22-alpine` sin `npm`/`corepack` en runtime y usuario no-root `USER node`).
- **Políticas de gobernanza y aprobación:**
  - *Branch Protection Rules* en `main`: exige Pull Request, revisión aprobada por compañero y checks en verde.
  - *GitHub Environment `production`*: exige **Required Reviewers** antes de ejecutar el despliegue simulado a producción.
