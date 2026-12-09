# Contrato API: Certificados Médicos Digitales (CU37)

Base: `/api/v1`

## POST /certificados (MEDICO, Idempotency-Key requerido)
Body: `{id_consulta,tipo,fecha_inicio,dias_reposo,observaciones?}`
Tipos: `REPOSO_MEDICO|BAJA_LABORAL|CONSTANCIA_ATENCION`.
Respuesta 201: certificado emitido (folio `CERT-YYYY-XXXXXX`, estado VIGENTE, hash_pdf, firma, urls/ids). Reintento misma key+mismo payload => 200/201 con mismo recurso.

## POST /certificados/{id}/anular (MEDICO emisor)
Body: `{motivo_anulacion}` (obligatorio). Respuesta 200 certificado ANULADO.

## GET /certificados (MEDICO/RECEPCION/ADMIN)
Query: `estado,id_paciente,fecha_desde,fecha_hasta`.

## GET /certificados/mios (PACIENTE)
Lista certificados propios del tenant.

## GET /certificados/{id}/pdf (roles autorizados, paciente solo propio)
Descarga/stream PDF.

## GET /public/certificados/{folio}/validar (público, rate limit)
Respuesta: `{estado,folio,entidad,nombre_medico,matricula_profesional,fecha_inicio,fecha_fin,paciente_enmascarado}`. Sin diagnóstico ni nombre completo.
