# ADR-001 · Estilo de arquitectura de Casa Aurora

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Autora:** Alejandra Bueso
- **Sistema:** Casa Aurora — control de lotes, botellas y pedidos de un emprendimiento de vino de flor de Jamaica (Danlí, Honduras)

---

## Contexto

Casa Aurora es una app web que usa **una sola persona**: la dueña del negocio. Con ella registra los lotes de vino, ve cuántas botellas hay disponibles y asigna los pedidos por orden de llegada. Los pedidos le llegan por WhatsApp, Instagram y Facebook.

Las condiciones que pesan en la decisión son estas:

- **Equipo pequeño:** una sola desarrolladora, que también es estudiante.
- **Poco tráfico:** decenas de pedidos al mes, no miles.
- **Presupuesto casi cero:** se usa el plan gratuito de Render y de Vercel.
- **Datos muy relacionados:** un lote usa insumos y abastece pedidos. Asignar botellas a un pedido tiene que ser una sola **transacción**, para no vender dos veces la misma botella.
- **Stack ya elegido:** Java 17 + Spring Boot, con base de datos relacional (H2 hoy, SQL Server después).
- Tiene que ser **fácil de mantener**, porque el negocio puede crecer y alguien más podría heredar el código.

**Pregunta:** ¿qué estilo de arquitectura usamos para construir y desplegar Casa Aurora?

---

## Opciones consideradas

### Opción 1 · Monolito modular

Una sola aplicación Spring Boot, dividida por dentro en módulos con límites claros (`negocio`, `seguridad`, `panel`, `health`). Se compila y se despliega como un solo contenedor Docker y usa una sola base de datos.

| A favor ✅ | En contra ❌ |
|---|---|
| Un solo proyecto que construir, probar y desplegar | Si un módulo falla, puede tumbar toda la app |
| Las transacciones entre lotes y pedidos son simples (`@Transactional`) | Todo escala junto, no por partes |
| Corre gratis en un solo servicio de Render | Los módulos necesitan disciplina para que no se mezclen |
| Depurar es fácil: un solo log, un solo proceso | |

### Opción 2 · Microservicios

Separar el sistema en servicios independientes (por ejemplo, servicio de lotes, servicio de pedidos y servicio de autenticación), cada uno con su propia base de datos, comunicándose por HTTP o mensajes.

| A favor ✅ | En contra ❌ |
|---|---|
| Cada servicio escala y se despliega por separado | Varios servicios que desplegar, monitorear y pagar |
| Un fallo queda aislado en un servicio | Asignar botellas entre "lotes" y "pedidos" se vuelve una **transacción distribuida** (difícil) |
| Permite equipos independientes | Hace falta API gateway, descubrimiento de servicios y trazas |
| | Mucha complejidad para una sola desarrolladora y poco tráfico |

### Opción 3 · Serverless

Funciones sueltas (por ejemplo, AWS Lambda o Vercel Functions), una por operación, con una base de datos administrada.

| A favor ✅ | En contra ❌ |
|---|---|
| No hay servidor que administrar | Habría que reescribir la app: Spring Boot no encaja bien en funciones |
| Se paga solo por uso; con poco tráfico es casi gratis | **Arranque en frío** lento con Java |
| Escala solo | Las sesiones y la seguridad con CSRF se complican sin estado |
| | Te ata al proveedor (vendor lock-in) y es más difícil probar en local |

---

## Decisión

**Elegimos la Opción 1: monolito modular.**

Casa Aurora se construye como **una sola aplicación Spring Boot**, organizada en paquetes por módulo de negocio, desplegada como **un solo contenedor Docker en Render** y con **una sola base de datos relacional**. Vercel solo funciona como dominio público que reenvía las peticiones a Render.

**Por qué:** es la única opción que se ajusta al tamaño del equipo (una persona), al tráfico (bajo) y al presupuesto (gratis), y que mantiene simple lo más delicado del sistema: asignar botellas a pedidos dentro de una transacción. Los microservicios y el serverless resuelven problemas de escala que Casa Aurora no tiene, a cambio de una complejidad que sí le haría daño.

### Diagrama de la decisión

```mermaid
flowchart LR
    Ruth([Ruth - dueña]) -->|HTTPS| Vercel[Vercel<br/>dominio público]
    Vercel -->|reenvía| App

    subgraph Render["Render - un solo contenedor Docker"]
        App[Casa Aurora<br/>Spring Boot]
        subgraph Modulos["Módulos internos"]
            Seg[seguridad<br/>login y CSRF]
            Neg[negocio<br/>lotes y pedidos]
            Pan[panel<br/>admin web]
            Hea[health<br/>monitoreo]
        end
        App --- Seg
        App --- Neg
        App --- Pan
        App --- Hea
    end

    Neg -->|JPA / JDBC<br/>una transacción| DB[(Base de datos<br/>H2 / SQL Server)]
```

---

## Consecuencias

### Positivas ✅
- **Despliegue simple:** un `Dockerfile`, un servicio en Render y un pipeline de CI en GitHub Actions.
- **Costo cero** mientras el negocio sea pequeño.
- **Consistencia de datos garantizada:** la asignación de botellas a pedidos es una sola transacción de base de datos.
- **Fácil de aprender y depurar** para quien herede el proyecto.

### Negativas ❌
- **Un solo punto de falla:** si la app se cae, se cae todo. Se mitiga con `/api/health` y el reinicio automático de Render.
- **Escala completa, no por partes:** si algún día crece mucho, hay que escalar toda la app.
- **Riesgo de "bola de lodo":** si los módulos empiezan a llamarse entre sí sin orden, el código se enreda. Se mitiga con paquetes separados y con controladores que no acceden a repositorios de otro módulo.

### Qué haría cambiar esta decisión
Si Casa Aurora pasa a tener **clientes que compran directamente en la app** (miles de visitas) o **varias personas desarrollando** al mismo tiempo, se puede separar primero el módulo con más carga como un servicio aparte. Como el monolito ya está dividido en módulos, ese paso es más fácil.

---

## Relacionado
- C4 del sistema: [`practica-6/arquitectura.md`](../practica-6/arquitectura.md)
- Próximo ADR: **ADR-002 · Autenticación** (sesión con un solo usuario ADMIN vs. JWT)
