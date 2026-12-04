# Documentación de spi-core-api

**Repositorio** `spi-core-api` · **Commit** `584f1185befb265369a8a2eb8047c3f0a1e09932` · **Fecha** `2026-12-04` · **Verificación** `VERIFIED_STATIC` · **Componentes** repositorio completo.

**Fuentes** [E01](audit/evidence-register.md#e01), [E04](audit/evidence-register.md#e04), [E05](audit/evidence-register.md#e05), [E06](audit/evidence-register.md#e06), [E07](audit/evidence-register.md#e07), [E08](audit/evidence-register.md#e08), [E09](audit/evidence-register.md#e09), [E10](audit/evidence-register.md#e10), [E17](audit/evidence-register.md#e17).

**Auditoría COMPLETE** · Alcance AS-IS del backend en main. El [resumen](audit/executive-summary.md) sintetiza las capacidades y riesgos. Para onboarding, empiece por [desarrollo local](operations/local-development.md) y las [peticiones de ejemplo](api/endpoints.md).

## Funcional

- [Actores y roles](functional/actors-and-roles.md)
- [Reglas de negocio](functional/business-rules.md)
- [Catálogo funcional](functional/feature-catalog.md)
- [Límites funcionales](functional/functional-limitations.md)
- [Visión funcional](functional/overview.md)
- [Casos de uso](functional/use-cases.md)
- [Flujos de usuario e interfaz](functional/user-flows.md)

## Arquitectura

- [C4 · Componentes y código crítico](architecture/components.md)
- [C4 · Contenedores](architecture/containers.md)
- [Flujos de datos y estados](architecture/data-flows.md)
- [Decisiones y divergencias](architecture/decisions.md)
- [Arquitectura de despliegue](architecture/deployment-architecture.md)
- [Integraciones de la suite](architecture/integrations.md)
- [Visión de arquitectura](architecture/overview.md)
- [Secuencias críticas](architecture/sequence-diagrams.md)
- [C4 · Contexto del sistema](architecture/system-context.md)

## Técnica

- [Configuración de aplicación](technical/configuration.md)
- [Dependencias](technical/dependencies.md)
- [Manejo de errores](technical/error-handling.md)
- [Implementación y ciclo de vida](technical/implementation.md)
- [Observabilidad de aplicación](technical/observability.md)
- [Rendimiento](technical/performance.md)
- [Mapa del repositorio](technical/repository-map.md)
- [Stack tecnológico](technical/technology-stack.md)

## API

- [Contratos, etiquetas y compatibilidad](api/contracts.md)
- [Endpoints HTTP](api/endpoints.md)
- [OpenAPI 3.0.3](api/openapi.yaml)
- [Visión de la API](api/overview.md)

## Datos

- [Diccionario de datos](data/data-dictionary.md)
- [Ciclo de vida de los datos](data/data-lifecycle.md)
- [Modelo de dominio](data/domain-model.md)
- [Relaciones y restricciones](data/entity-relationship.md)
- [Esquema, migraciones y datos iniciales](data/migrations.md)
- [Visión del modelo de datos](data/overview.md)

## Seguridad y privacidad

- [Autenticación](security/authentication.md)
- [Autorización y aislamiento](security/authorization.md)
- [Revisión de seguridad](security/overview.md)
- [Privacidad y datos personales](security/privacy.md)
- [Hallazgos de seguridad](security/security-findings.md)
- [Modelo simplificado de amenazas](security/threat-model.md)

## Testing

- [Cobertura pendiente](testing/coverage-gaps.md)
- [Resultados de ejecución](testing/execution-results.md)
- [Inventario de pruebas](testing/inventory.md)
- [Estrategia de pruebas](testing/strategy.md)
- [Matriz de trazabilidad](testing/traceability-matrix.md)

## Operaciones

- [Backup y recuperación](operations/backup-and-recovery.md)
- [Despliegue](operations/deployment.md)
- [Variables de entorno](operations/environment-variables.md)
- [Instalación](operations/installation.md)
- [Desarrollo local](operations/local-development.md)
- [Monitorización](operations/monitoring.md)
- [Rollback operativo](operations/rollback.md)
- [Diagnóstico de incidencias](operations/troubleshooting.md)

## Auditoría y artefactos para agentes

- [Propuesta de actualización de AGENTS.md](audit/agents-proposal.md)
- [Catálogo de capacidades JSON](audit/capabilities.json)
- [Registro de cobertura](audit/coverage-register.md)
- [Registro de evidencias](audit/evidence-register.md)
- [Resumen ejecutivo](audit/executive-summary.md)
- [Registro de hallazgos JSON](audit/findings.json)
- [Registro consolidado de hallazgos](audit/findings.md)
- [Catálogo de integraciones JSON](audit/integrations.json)
- [Manifiesto de la auditoría](audit/manifest.json)
- [Madurez del producto](audit/maturity-assessment.md)
- [Progreso de la auditoría](audit/progress.md)
- [Recomendaciones priorizadas](audit/recommendations.md)
- [Alcance y método](audit/scope.md)
- [Deuda técnica](audit/technical-debt.md)
- [Preguntas abiertas](audit/unresolved-questions.md)

## Mantenimiento

Actualice la sección afectada y el contrato cuando cambien rutas, formas de respuesta, reglas o persistencia. En una nueva auditoría actualice procedencia, manifiesto, evidencias y verificaciones. Conserve los IDs de capacidades, integraciones y hallazgos.

La [guía histórica](../README.md) y las [instrucciones activas del proyecto](../AGENTS.md) quedan disponibles. La [propuesta](audit/agents-proposal.md) describe una adopción opcional sin reemplazarlas.
