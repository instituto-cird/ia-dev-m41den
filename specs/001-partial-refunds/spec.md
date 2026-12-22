# Feature Specification: Reembolsos parciales

**Feature Branch**: `001-partial-refunds` (nombre sugerido; no creada)

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "Reembolso parcial de una transacción aprobada en LegacyPay: el comercio recibe exactamente el monto pedido, nunca más que el saldo reembolsable (monto original menos lo ya reembolsado). Si el monto supera el saldo, se rechaza con AMOUNT_EXCEEDS_BALANCE. Si existe docs/spec/criterios_reembolso.md, úsalo como base. Fuera de alcance: notificaciones, interfaz web, reembolsos totales. No resuelvas con supuestos lo que no está definido: márcalo como pendiente."

## User Scenarios & Testing

### User Story 1 - Solicitar un reembolso parcial aprobado (Priority: P1)

Como comercio, quiero solicitar un reembolso parcial de una transacción aprobada y recibir
exactamente el monto solicitado, sin superar el saldo reembolsable.

**Why this priority**: Es el flujo principal que entrega el valor de la funcionalidad.

**Independent Test**: Para una transacción aprobada con reembolsos anteriores y un nuevo
importe positivo menor que el saldo reembolsable, verificar que el comercio recibe
exactamente el nuevo importe y que el saldo restante se calcula correctamente.

**Acceptance Scenarios**:

1. **Given** una transacción aprobada cuyo monto original es `O`, con reembolsos anteriores
   por un total `R`, y un saldo `B = O - R`, **When** el comercio solicita un importe `M`
   positivo y menor que `B`, **Then** el reembolso entrega exactamente `M` al comercio.
2. **Given** una solicitud parcial aceptada, **When** se determina el saldo reembolsable
   posterior, **Then** ese saldo es el monto original menos los reembolsos anteriores y el
   importe recién reembolsado.

### User Story 2 - Rechazar un importe superior al saldo (Priority: P1)

Como comercio, quiero que se rechace una solicitud que excede el saldo reembolsable para
que no se reembolse más de lo disponible y pueda identificar el motivo.

**Why this priority**: Evita exceder el monto de la transacción y define el rechazo
solicitado explícitamente.

**Independent Test**: Para una transacción aprobada con saldo reembolsable conocido, enviar
un importe superior y verificar el código de rechazo y que no se entregue dinero.

**Acceptance Scenarios**:

1. **Given** una transacción aprobada con saldo reembolsable `B`, **When** el comercio
   solicita un importe `M` mayor que `B`, **Then** la solicitud se rechaza con
   `AMOUNT_EXCEEDS_BALANCE` y no se entrega ningún importe.

### Edge Cases

- Una transacción puede tener varios reembolsos anteriores; todos se consideran al
  calcular el saldo reembolsable.
- Una solicitud que supera el saldo, incluso por una diferencia pequeña, se rechaza con
  `AMOUNT_EXCEEDS_BALANCE` y no entrega dinero.
- El tratamiento de una solicitud exactamente igual al saldo está pendiente: podría
  completar el reembolso de la transacción, que está fuera del alcance declarado.
- Las reglas para importes cero o negativos y para precisión/moneda están pendientes.
- El comportamiento frente a solicitudes simultáneas o repetidas está pendiente.

## Requirements

### Functional Requirements

- **FR-001**: La funcionalidad MUST procesar solicitudes de reembolso parcial únicamente
  para transacciones aprobadas.
- **FR-002**: El saldo reembolsable MUST ser el monto original de la transacción menos el
  monto ya reembolsado.
- **FR-003**: Para una solicitud parcial válida dentro del saldo reembolsable, la cantidad
  entregada al comercio MUST ser exactamente la solicitada, sin redondeo que la altere.
- **FR-004**: Una solicitud cuyo importe supere el saldo reembolsable MUST rechazarse con
  el código `AMOUNT_EXCEEDS_BALANCE` y MUST NOT entregar dinero.
- **FR-005**: La funcionalidad MUST NOT entregar al comercio más que el saldo
  reembolsable.
- **FR-006**: Esta funcionalidad MUST excluir notificaciones, interfaz web y el flujo de
  reembolsos totales. La regla para una solicitud igual al saldo queda pendiente porque
  podría completar el reembolso total de la transacción.

### Key Entities

- **Transacción aprobada**: transacción cuyo monto original y reembolsos anteriores
  determinan el saldo reembolsable.
- **Solicitud de reembolso**: petición asociada a una transacción aprobada que indica el
  importe solicitado.
- **Saldo reembolsable**: monto original de la transacción menos el monto ya reembolsado.
- **Resultado del reembolso**: resultado de la solicitud; para un exceso incluye el código
  `AMOUNT_EXCEEDS_BALANCE` y no entrega dinero.

## Success Criteria

### Measurable Outcomes

- **SC-001**: En el 100% de las solicitudes parciales válidas aceptadas, el importe
  entregado al comercio coincide exactamente con el importe solicitado.
- **SC-002**: El 100% de las solicitudes cuyo importe supera el saldo reembolsable se
  rechaza con `AMOUNT_EXCEEDS_BALANCE` y entrega cero dinero.
- **SC-003**: En el 100% de los casos verificados, el saldo reembolsable coincide con el
  monto original menos el total ya reembolsado.
- **SC-004**: Ante un importe superior al saldo, el comercio puede identificar el motivo
  del rechazo mediante el código `AMOUNT_EXCEEDS_BALANCE`.

## Assumptions

- No se adoptan supuestos para resolver comportamientos que no aparecen definidos en la
  descripción. Los puntos abiertos se enumeran a continuación y deben resolverse antes de
  planificar su implementación.

### Pending Decisions

1. **Límite exacto**: ¿se permite un importe igual al saldo cuando con ello la suma
   reembolsada alcanza el monto original, o debe rechazarse por quedar fuera del alcance
   de reembolsos totales?
2. **Validez del importe**: ¿qué límites se aplican a importes cero o negativos y qué
   moneda y precisión decimal se aceptan?
3. **Solicitudes simultáneas o repetidas**: ¿qué resultado e importe se esperan cuando
   varias solicitudes compiten por el mismo saldo o una solicitud se reintenta?
