# Spec delta: CU37 Certificados Médicos Digitales / CU38 Derivaciones

## ADDED Requirements

### Requirement: CU37 emisión idempotente de certificado médico
The system SHALL emitir certificados médicos digitales por tenant con folio único, firma Ed25519, hash SHA-256, PDF+QR e indexación en documentos clínicos.
#### Scenario: Reintento con misma Idempotency-Key
- **WHEN** un médico autenticado repite POST /api/v1/certificados con la misma Idempotency-Key y mismo payload
- **THEN** el sistema retorna el mismo certificado sin duplicar folio ni registro.

### Requirement: CU37 validación pública sin datos sensibles
The system SHALL exponer validación pública por folio sin JWT con datos mínimos y rate limiting.
#### Scenario: Consulta pública de certificado
- **WHEN** un cliente consulta GET /api/v1/public/certificados/{folio}/validar
- **THEN** responde estado/folio/entidad/médico/matrícula/fechas/paciente enmascarado y no expone diagnóstico ni nombre completo.

### Requirement: CU37 control de acceso
The system SHALL restringir emisión/anulación a médico autorizado y listado/descarga a roles clínicos del tenant.
#### Scenario: Recepción intenta emitir
- **WHEN** un usuario RECEPCION llama POST /api/v1/certificados
- **THEN** responde 403.

### Requirement: CU38 unicidad de derivación pendiente
The system SHALL evitar derivaciones pendientes duplicadas por paciente/especialidad dentro de la clínica.
#### Scenario: Duplicado pendiente
- **WHEN** se crea una derivación pendiente para mismo paciente y especialidad destino
- **THEN** responde 409.

### Requirement: CU38 vínculo con agendamiento CU25
The system SHALL vincular derivaciones a citas y mantener consistencia de estado.
#### Scenario: Agendar desde derivación vigente
- **WHEN** se crea cita con id_derivacion vigente
- **THEN** la derivación pasa a AGENDADA y guarda id_cita_destino.
#### Scenario: Cancelar cita vinculada
- **WHEN** se cancela/elimina una cita vinculada a derivación vigente
- **THEN** la derivación vuelve a PENDIENTE y limpia id_cita_destino.
