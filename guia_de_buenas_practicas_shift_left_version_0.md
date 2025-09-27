# Guía de Buenas Prácticas Shift Left

**Documento independiente – Borrador v0.1**  
**Autoría:** Proyecto de Graduación – Lineamientos para la implementación de estrategias Shift Left en equipos de desarrollo  
**Fecha:** 31 de agosto de 2025

---

## 0. Cómo usar esta guía
Esta guía es un **manual práctico y extenso** para adoptar **Shift Left** en equipos de desarrollo de software. Está diseñada para:
- **Profesionales** (Dev, QA, Sec, DevOps, PM/PO, Arquitectura) que necesitan **lineamientos accionables**.  
- **Académicos** que requieren **estructura, fundamentos y referencias**.  

Cada sección incluye **principios**, **lineamientos**, **listas de verificación**, **métricas**, **herramientas recomendadas** y **plantillas**. Se adjuntan **anexos** listos para imprimir y **plantillas editables**.

> **Nota:** Esta guía es **independiente** del documento del proyecto. Puede implementarse por sí misma como estándar interno.

---

## 1. Propósito, Alcance y Audiencia
### 1.1 Propósito
Establecer **lineamientos de buenas prácticas** para que la **calidad, seguridad y confiabilidad** se construyan **desde las fases iniciales** del ciclo de vida del software, reduciendo costos de corrección, acelerando la entrega y elevando la satisfacción del usuario.

### 1.2 Alcance
Cubre: requerimientos, diseño, codificación, pruebas, seguridad (DevSecOps), CI/CD, datos de prueba, observabilidad, documentación, gobierno y métricas.  
No cubre en detalle: gestión financiera, contratos comerciales, soporte posproducción (se referencian prácticas *Shift Right* como complemento).

### 1.3 Audiencia
- **Equipos de producto**: PO/PM, UX, BA.  
- **Equipos técnicos**: Dev, QA/QAe, Sec/AppSec, DevOps/Plataforma, Arquitectura.  
- **Liderazgo**: Dirección de Tecnología, Ingeniería, Compliance.

---

## 2. Principios y Filosofía Shift Left
1. **Prevenir > Detectar > Corregir**: el costo de corregir defectos crece con el tiempo; prevenimos con diseño, estándares y automatización.  
2. **Evidencia temprana**: cada historia genera artefactos verificables (criterios de aceptación, pruebas automatizadas, análisis estático limpio, ADR).  
3. **Automatización como política**: todo lo repetible se automatiza (pruebas, escaneo, formateo, chequeos de calidad).  
4. **Puertas de calidad** en cada *commit* y *merge*: políticas objetivas, visibles y no negociables.  
5. **Seguridad integrada** (*DevSecOps*): modelado de amenazas desde el diseño, escaneo continuo de código, dependencias, contenedores e IaC.  
6. **Colaboración y responsabilidad compartida**: calidad no es un rol; es una **propiedad del equipo**.  
7. **Evolución guiada por métricas**: medimos, mejoramos, repetimos.  
8. **Documentación viva**: ADR, diagramas C4 y readme por servicio, siempre actualizados en el repo.

---

## 3. Modelo de Madurez Shift Left (M0–M4)
**Objetivo:** proporcionar un mapa de adopción incremental.

| Nivel | Enfoque | Rasgos clave |
|---|---|---|
| **M0 – Inicial** | Reactivo | Pruebas manuales tardías, sin análisis estático, sin políticas de PR. |
| **M1 – Básico** | Fundacional | Convenciones de código, *pre-commit hooks*, pruebas unitarias mínimas, linters en CI, DoR/DoD. |
| **M2 – Intermedio** | Integrado | Pirámide de pruebas, análisis estático con *quality gate*, SCA de dependencias, *branch protection*. |
| **M3 – Avanzado** | Optimo | TDD/BDD, *contract testing*, *mutation testing*, SAST + secretos + IaC + contenedores, *trunk-based*, *feature flags*. |
| **M4 – Líder** | Data-driven | *Quality gates* multivariantes, *policy-as-code*, SBOM, métricas DORA/defect-escape < 5%, *flaky rate* < 2%. |

**Criterios por dominio** (resumen):
- **Código**: Lint/format → Reglas de *quality gate* → *Mutation score* objetivo.  
- **Pruebas**: Unitarias → Integración/Contratos → E2E selectivas/Canary.  
- **Seguridad**: SCA → SAST/Secretos → IaC/Contenedores/Políticas → SBOM/firmas.  
- **CI/CD**: Pipelines → Gates → *Trunk-based* + Despliegue continuo.  
- **Observabilidad**: Logs estructurados → *Tracing* distribuido → *Synthetics* preventivos.

---

## 4. Proceso de Adopción y Gobierno
### 4.1 Diagnóstico inicial (4–6 semanas)
- **Assessment** por dominio (checklist M0–M4).  
- Mapa de riesgos: deuda técnica, vulnerabilidades, *flaky tests*, *hotspots*.

### 4.2 Roadmap 90/180/365 días
- **90 días**: linters obligatorios, cobertura base, SCA, *branch protection*, DoR/DoD y PR template.  
- **180 días**: SAST + secretos + IaC + contenedores en CI, *contract testing* en servicios críticos, *feature flags*.  
- **365 días**: *mutation testing* en módulos core, SBOM y firmas, *quality gates* multivariantes, *error budgets*.

### 4.3 RACI y *policy-as-code*
- Responsables por dominio (Dev, QA, Sec, DevOps, Arquitectura).  
- Políticas codificadas (p.ej., Open Policy Agent/Conftest para IaC, Sonar Quality Gates para código).

---

## 5. Lineamientos por Dominio
### 5.1 Requerimientos y Diseño
- **Definition of Ready (DoR)** con criterios verificables.  
- **BDD/Gherkin** y *Specification by Example* para criterios automáticos.  
- **ADRs** por decisión arquitectónica (plantilla en anexos).  
- Diagramas **C4** (Contexto/Contenedores/Componentes) en el repo.

### 5.2 Gestión de Código y PRs
- Estandarizar *branching* (preferir **trunk-based**).  
- **PR template** con checklist (pruebas, riesgos, seguridad, docs).  
- Reglas mínimas: 2 revisores, *status checks* verdes, *no force-push* a `main`.

### 5.3 Calidad de Código y Análisis Estático
- Linters/formatters obligatorios vía *pre-commit* y CI.  
- **Quality Gate**: sin *blockers/criticals*, deuda técnica controlada, *coverage* mínima por módulo.  
- Revisar **code smells** y complejidad ciclomatica con objetivos trimestrales.

### 5.4 Estrategia de Pruebas (Pirámide)
- **Unitarias (70–80%)** rápido y aislado.  
- **Integración/Contratos** para servicios y APIs.  
- **E2E** sólo para caminos críticos.  
- **Mutation testing** en módulos core (umbral inicial 30–40%).

### 5.5 Seguridad (DevSecOps)
- **Modelado de amenazas** (STRIDE/LINDDUN) en el diseño.  
- **SCA** (dependencias), **SAST**, **detección de secretos**, **IaC scanning**, **container scanning** en cada PR.  
- **SBOM** y firmas de artefactos en releases.  
- Gestión de vulnerabilidades con SLA por severidad.

### 5.6 Datos de Prueba y Ambientes
- **Datos sintéticos** y anonimización; prohibido usar datos reales sin enmascaramiento.  
- *Test containers* y ambientes efímeros por PR.

### 5.7 CI/CD y *Feature Delivery*
- *Pipelines* declarativos.  
- Gates: linters, pruebas, seguridad, *artifact signing*.  
- **Feature flags** para desacoplar *deploy* de *release*.

### 5.8 Observabilidad Temprana
- Logs estructurados, **métricas RED/USE** y *tracing* distribuido desde desarrollo.  
- **Pruebas sintéticas** previas a release.

### 5.9 Documentación Viva
- Repos con `README`, ADRs, diagramas y *runbooks*.  
- *Docs-as-code* (MkDocs/Docusaurus) ligados a CI.

### 5.10 Riesgos, Cumplimiento y Privacidad
- Mapear normas aplicables (p. ej., ISO 27001, OWASP ASVS, GDPR/ley local).  
- *Privacy by design*: minimización de datos, retención y monitoreo de acceso.

---

## 6. Métricas e Indicadores (con objetivos iniciales)
- **DORA**: *Lead Time*, *Deployment Frequency*, *MTTR*, *Change Failure Rate*.  
- **Defect Escape Rate** (< 5% a 12 meses).  
- **Cobertura** por módulo (≥ 70% unit, ≥ 50% integración en core).  
- **Mutation Score** en módulos core (≥ 30% inicial, 60% objetivo anual).  
- **Security posture**: vulnerabilidades **High/Critical = 0** en `main`.  
- **Flaky test rate** < 2%.  
- **SLOs** por servicio con *error budgets*.

---

## 7. Catálogo de Herramientas Recomendadas
> **Criterios de selección**: integración con CI, cobertura de lenguajes, madurez de comunidad, costo total, trazabilidad y facilidad de adopción.

**Análisis estático / calidad de código**  
- SonarQube / SonarCloud, ESLint, Pylint, Flake8, Checkstyle/PMD, Detekt, SwiftLint.

**Pruebas (unit/integración/contrato/E2E)**  
- JUnit 5, NUnit/xUnit, pytest, Jest/Vitest, Mocha, Go test, REST Assured, Pact, Postman/Newman, Cypress/Playwright.

**Mutation testing**  
- PIT (Java), Stryker (JS/TS/.NET), mutmut (Python).

**Cobertura**  
- JaCoCo, Coverage.py, Istanbul/nyc, Coverlet.

**Seguridad (DevSecOps)**  
- SCA: OWASP Dependency-Check, Dependabot, Renovate, Snyk.  
- SAST: Semgrep, CodeQL, Snyk Code.  
- Secretos: Gitleaks, TruffleHog.  
- IaC: Checkov, tfsec, Terrascan, OPA/Conftest.  
- Contenedores: Trivy, Grype.  
- SBOM: Syft, CycloneDX.

**CI/CD**  
- GitHub Actions, GitLab CI, Jenkins, Azure DevOps, Argo CD, Flux.

**Feature flags**  
- LaunchDarkly, Unleash, OpenFeature.

**Observabilidad**  
- OpenTelemetry, Prometheus, Grafana, Loki, Jaeger, k6 (carga), Synthetic monitors.

**Documentación**  
- ADR Tools, Structurizr/C4, PlantUML, Mermaid, MkDocs/Docusaurus.

---

## 8. Playbooks y Checklists por Rol
### 8.1 Product/BA
- DoR con criterios verificables, *story mapping*, BDD.

### 8.2 Desarrollo
- Antes de codificar: ADR + pruebas de unidad esqueleto (TDD) + *feature toggle*.  
- Antes de PR: linters, pruebas locales, *pre-commit*, actualización de docs.

### 8.3 QA/QAe
- Diseño de pruebas por riesgo, *test charter*, automatización prioritaria (unit/integración/contrato).  
- Gestión de flakiness y *test data*.

### 8.4 Seguridad
- Revisión de modelado de amenazas, políticas SAST/SCA/secrets/IaC/containers y SLAs.  
- Gestión de vulnerabilidades y *security champion* por equipo.

### 8.5 DevOps/Plataforma
- Pipelines declarativos, *gates* y firmas de artefactos.  
- Ambientes efímeros, *trunk-based*, *progressive delivery*.

> **Checklist generales**: ver Anexo A (imprimible)

---

## 9. Casos de Uso y Ejemplos
- Servicio REST con *contract testing* + *quality gates*.  
- Módulo core con *mutation testing* y ejemplo de *feature flag*.

---

## 10. Riesgos y Mitigaciones de Adopción
- **Cultural**: resistencia → *security/testing champions*, *pairing*, métricas visibles.  
- **Técnico**: deuda alta → *strangler pattern*, *toggle-driven refactors*.  
- **Herramientas**: costos → priorización por impacto y *quick wins*.

---

## 11. Glosario
Breve glosario de términos clave (Shift Left, BDD, ADR, SAST, SCA, SBOM, etc.).

---

## 12. Referencias Bibliográficas (compilación)
> Esta sección consolidará **todas las fuentes académicas y prácticas** (incluyendo *Shift Right* como contexto). Se entregará con enlaces completos y DOI donde aplique.

---

## 13. Anexos (Plantillas y Artefactos)
- **Anexo A**: Checklists imprimibles (DoR, DoD, PR, Seguridad, Lanzamiento).  
- **Anexo B**: Plantilla ADR (Architecture Decision Record).  
- **Anexo C**: Plantilla de Modelado de Amenazas (STRIDE).  
- **Anexo D**: Política de *Quality Gates* por lenguaje.  
- **Anexo E**: *Runbooks* de pruebas y CI/CD.  

---

# Contenido desarrollado (borrador)

## Introducción extendida
**Shift Left** traslada actividades de calidad y seguridad a las **primeras etapas** del ciclo, cambiando la cultura de “probar al final” por “**prevenir y verificar desde el inicio**”. Su adopción reduce **defectos en producción**, acelera la entrega y mejora la previsibilidad. Esta guía sistematiza **buenas prácticas** y **herramientas** para implementarlo en equipos de distintos tamaños y niveles de madurez.

## Lineamientos esenciales (resumen ejecutivo)
- **Política mínima**: linters + pruebas unitarias + SCA + SAST + secretos + IaC + contenedores en cada PR.  
- **Puertas**: *quality gate* sin críticos, cobertura mínima por módulo, *status checks* obligatorios.  
- **Métricas**: DORA + *defect escape* + *flaky rate* + postura de seguridad.  
- **Entrega**: *trunk-based*, *feature flags*, SBOM y firmas en releases.  
- **Cultura**: *pair reviews*, champions de calidad/seguridad, docs vivas.

## Anexo A – Checklists (borrador)
**Checklist PR (resumen)**
- [ ] Linters/formatters OK  
- [ ] Pruebas unitarias/integración verdes  
- [ ] Cobertura ≥ umbral  
- [ ] SAST/SCA/Secretos/IaC/Contenedores sin hallazgos críticos  
- [ ] ADR/README actualizado  
- [ ] Riesgos y *roll-back plan* documentados

**Checklist Historia lista (DoR)**
- [ ] Criterios de aceptación en Gherkin  
- [ ] Riesgos mapeados  
- [ ] Datos/privacidad definidos  
- [ ] Impacto arquitectónico evaluado

**Checklist Definición de Hecho (DoD)**
- [ ] Pruebas automatizadas  
- [ ] *Quality gate* aprobado  
- [ ] Documentación actualizada  
- [ ] Telemetría y alertas instrumentadas

