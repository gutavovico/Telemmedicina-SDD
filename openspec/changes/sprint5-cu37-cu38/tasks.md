# Tareas Sprint 5 (CU37/CU38)

## 1. Especificación
- [x] proposal/design/spec/contracts/tasks creados.

## 2. Base de datos
- [ ] Migración Alembic `certificados_medicos` y `derivaciones_medicas`.
- [ ] Modelos SQLAlchemy.

## 3. Backend CU37
- [ ] Módulo certificates (models/schemas/service/router/pdf_qr).
- [ ] Endpoints emitir/anular/listar/mios/pdf/validación pública.
- [ ] Idempotencia, firma Ed25519, QR/hash, documento clínico, notificación, auditoría.
- [ ] Tests PR-501/502/503.

## 4. Backend CU38
- [ ] Módulo referrals (models/schemas/service/router).
- [ ] Endpoints crear/listar/mias/cambiar estado.
- [ ] Integración CU25 id_derivacion + reversión por cancelación/eliminación.
- [ ] Tests PR-504/505/506.

## 5. Frontend Angular
- [ ] CU37: form/list/verify-public, rutas y servicios.
- [ ] CU38: form/list, integración agendar cita, rutas.

## 6. Móvil Flutter
- [ ] CU37: MisDocumentos filtra/descarga CERTIFICADO_MEDICO.
- [ ] CU38: MisDerivaciones + navegación a agendar cita.
