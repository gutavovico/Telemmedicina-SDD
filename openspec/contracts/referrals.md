# Contrato API: Derivaciones e Interconsultas (CU38)

Base: `/api/v1`

## POST /derivaciones (MEDICO)
Body: `{id_consulta_origen,id_especialidad_destino,id_medico_destino?,prioridad?,motivo_clinico,resumen_hce?}`
Crea estado `PENDIENTE`, vencimiento +30 días. Duplicado pendiente mismo paciente/especialidad/tenant => 409.

## GET /derivaciones (MEDICO/RECEPCION/ADMIN)
Filtros: `estado,id_especialidad_destino,id_paciente,tipo=emitidas|recibidas`.

## GET /derivaciones/mias (PACIENTE)
Derivaciones propias (vigentes y pasadas).

## PATCH /derivaciones/{id}/estado (MEDICO receptor/ autorizado)
Body: `{estado:"ATENDIDA"}` (o transición permitida). Registra auditoría.

## Integración CU25
`POST /api/v1/citas` acepta `id_derivacion` opcional. Al crear/confirmar cita válida: derivación -> `AGENDADA`, guarda `id_cita_destino`. Si cita vinculada se cancela/elimina y derivación vigente/no atendida: -> `PENDIENTE`, limpia `id_cita_destino`.
