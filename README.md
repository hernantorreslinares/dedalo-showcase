# Dédalo — Sistema de gestión empresarial (showcase)

> Repositorio de muestra. El código fuente es privado por trabajar con datos e información de negocio de un cliente real; este README documenta la arquitectura, las decisiones técnicas y muestra capturas de pantalla con **datos ficticios de demostración**.

Aplicación web interna para la gestión de una empresa industrial: clientes, proveedores, cuentas corrientes de cobros y pagos, presupuestos comerciales y un dashboard financiero.

## Stack técnico

- **Frontend/Backend:** Next.js 16 (App Router), React 19, TypeScript
- **Autenticación:** Auth.js (credenciales + JWT), control de acceso en servidor
- **Base de datos:** PostgreSQL + Prisma ORM
- **UI:** Tailwind CSS 4, componentes adaptados de TailAdmin, Recharts
- **Despliegue:** Vercel

## Capturas de pantalla

Generadas localmente con datos 100% ficticios (ningún dato de cliente real).

### Inicio de sesión
![Login](screenshots/01-login.png)

### Dashboard financiero
Resumen de cobros, pagos, saldos pendientes y evolución por período, con desglose por categoría.
![Dashboard](screenshots/02-dashboard.png)

### Clientes — cuenta corriente
![Clientes](screenshots/03-clientes.png)

### Proveedores — cuenta corriente
![Proveedores](screenshots/04-proveedores.png)

### Presupuestador comercial
![Presupuestos](screenshots/05-presupuestos.png)

## Decisiones técnicas destacadas

- **Integridad financiera:** los montos se manejan con `Prisma.Decimal` en todo el flujo (nunca floats), con validación de rango y decimales antes de persistir.
- **Transacciones serializables:** operaciones que dependen de un saldo (cobros, pagos, anulaciones) corren en transacciones `Serializable` para evitar condiciones de carrera entre escrituras concurrentes.
- **Auditoría y trazabilidad:** anulaciones conservan el registro original, motivo, administrador y fecha; nunca se borra historial. Las ediciones de presupuestos guardan una revisión con los valores antes/después.
- **Control de acceso:** cada página y Server Action exige sesión autenticada en servidor (no solo en la navegación/UI). Un cambio de contraseña invalida automáticamente las sesiones activas anteriores.
- **Rendimiento en listados grandes:** los listados paginados (clientes, proveedores, presupuestos) y el dashboard resuelven filas y saldos con una sola sentencia SQL parametrizada por snapshot MVCC, evitando N+1 queries y recomputar históricos completos.
- **Dashboard financiero:** cuatro métricas centrales (cobrado, pagado, por cobrar, por pagar) más un balance calculado configurable por período, con evolución temporal reconstruida punto a punto (no acumulando saldos diarios, para evitar arrastre de error).

## Alcance funcional

- Autenticación y gestión de administradores
- Clientes y proveedores (alta, baja lógica, estado activo/inactivo)
- Cuentas corrientes: compromisos, cobros y pagos parciales/totales por proyecto o factura
- Presupuestador comercial con flujo de estados (pendiente → enviado/aceptado/rechazado) y generación de compromiso al aceptar
- Gastos fijos mensuales con programación, archivado y reactivación
- Dashboard con indicadores financieros y visualizaciones por categoría

---

*Proyecto desarrollado por [Hernán Torres Linares](https://github.com/hernantorreslinares). El repositorio completo no es público por contener documentación y lógica de negocio de un cliente real; disponible bajo pedido con el contexto adecuado.*
