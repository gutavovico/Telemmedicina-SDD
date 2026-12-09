# Diseño: Sprint 5 CU37/CU38

## CU37 Certificados médicos digitales
- Tabla `certificados_medicos` (tenant `id_clinica`, FK consulta/paciente/médico/documento opcional). Folio único por clínica `CERT-YYYY-XXXXXX` correlativo.
- Emisión idempotente por `(id_clinica, id_medico_emisor, idempotency_key_hash)` reutilizando patrón CU16: misma key+misma request => devuelve existente; misma key+payload distinto => 409.
- PDF determinista con ReportLab + QR (URL pública `/validar-certificado/{folio}` / API pública). Hash SHA-256 del PDF se guarda en certificado y en `DocumentoClinico.hash_archivo`.
- Indexación automática en `documentos_clinicos` (`tipo_documento='CERTIFICADO'`, metadatos con folio/tipo/estado). Notificación CU20 y auditoría CU21 en emisión/anulación.
- Validación pública sin JWT ni datos sensibles: estado, folio, entidad, médico/matrícula, fechas, paciente enmascarado. Rate limit por IP/código.

## CU38 Derivaciones e interconsultas
- Tabla `derivaciones_medicas` con estado (`PENDIENTE/AGENDADA/ATENDIDA/VENCIDA`), vencimiento +30 días, unique parcial pendiente por (clínica,paciente,especialidad destino).
- Emisión por médico: valida consulta/paciente/clínica, evita duplicado pendiente (409), notifica paciente y audita.
- Integración CU25: `CitaCreate.id_derivacion` opcional. Al crear cita con derivación vigente del mismo tenant/paciente/especialidad, vincula `id_cita_destino` y pasa a `AGENDADA` en la misma transacción. Al cancelar/eliminar cita vinculada, si derivación no ATENDIDA y no vencida, vuelve a `PENDIENTE` y limpia vínculo (best-effort/hook transaccional seguro).
- Recepción: médico destino (o staff autorizado por regla) marca `ATENDIDA` vía PATCH.

## Seguridad/RBAC
- CU37 emisión/anulación: solo MEDICO (emisor para anular, vínculo activo). Listado/descarga staff autorizado por tenant; paciente solo propios. Público validar con rate limit.
- CU38: creación solo MEDICO; listado staff clínico; paciente solo propias; cambio estado médico receptor/staff autorizado según pertenencia tenant.
