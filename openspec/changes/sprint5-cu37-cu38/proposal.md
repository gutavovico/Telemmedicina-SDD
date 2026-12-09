# Propuesta: Sprint 5 - CU37 Certificados Médicos Digitales y CU38 Derivaciones/Interconsultas

## Contexto
Se amplía la plataforma multitenant con dos capacidades clínicas: emisión/validación de certificados médicos digitales (CU37) y gestión de derivaciones/interconsultas entre especialistas (CU38), reutilizando infraestructura existente de recetas (firma Ed25519, PDF+QR, hash SHA-256, idempotencia), documentos clínicos (CU12), notificaciones (CU20) y auditoría (CU21).

## Impacto arquitectónico
- **Backend (FastAPI)**: nuevos módulos `app/modules/medical_records/certificates` y `app/modules/appointments/referrals`; migración Alembic aditiva; integración con citas CU25 y notificaciones/auditoría.
- **Frontend Web (Angular)**: componentes standalone en `medical-records/certificates` y `appointments/referrals`, rutas protegidas y ruta pública de validación QR.
- **Móvil (Flutter)**: filtro/descarga de certificados en `MisDocumentosScreen` (CU12) y nueva pantalla `MisDerivacionesScreen` con enlace al flujo CU06/CU25.
- **Aislamiento**: toda operación clínica filtra por `id_clinica/tenant`; la validación pública solo expone datos mínimos por folio.

## Mapeo de casos de uso
- **CU37**: `certificados_medicos` + PDF firmado + QR + indexación en `documentos_clinicos` + notificación/auditoría.
- **CU38**: `derivaciones_medicas` + vínculo opcional con cita (`id_derivacion`) + transición automática AGENDADA/PENDIENTE/ATENDIDA.

## Dependencias
- Reutiliza CU16 (`prescriptions/crypto.py`, `qrcodegen.py`, patrón PDF/hash/idempotencia), CU12 (`DocumentoClinico`, storage), CU20 (`NotificacionService`), CU21 (`registrar_auditoria`), CU06/CU25 (citas/agendamiento).
