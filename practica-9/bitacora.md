# Práctica 9 · Bitácora de una sesión agéntica

- **Autora:** Alejandra Bueso
- **Herramienta:** Claude (modo agente: clona el repo, ejecuta código y corre los tests en su propio entorno)
- **Periodo:** 16 de noviembre – 7 de diciembre de 2026
- **Repo:** https://github.com/AleBueso/isw2_-practicas
- **Cómo trabajamos:** la IA no tenía permiso para hacer push a mi GitHub. Ella generaba y probaba los archivos; yo los revisaba y los subía a mano desde la web de GitHub, uno por uno, con mi propio commit.

---

## 1. Mis prompts y lo que propuso la IA

| # | Mi prompt (textual) | Qué hizo / propuso la IA | Qué hice yo con eso |
|---|---|---|---|
| 1 | *"ayudame https://github.com/AleBueso/isw2_-practicas.git este es mi repo"* + captura de la Práctica 5 | Clonó el repo, vio que ya tenía 11 commits y que faltaba `practica-5/`. Escribió `enfermo.js`, `sano.js`, 6 tests y `DIAGNOSTICO.md`, corrió los tests y me dio un `.zip`. | El zip no me servía: yo trabajo desde la web de GitHub. Le pedí otra forma. |
| 2 | *"tengo que hacerlo paso por paso en github, ayudame"* | Cambió de estrategia: me dio cada archivo por separado para crearlo con **Add file → Create new file**. | Creé los 4 archivos, un commit por archivo. |
| 3 | *"necesito que me ayudes con eso"* + captura de la Práctica 6 (C4) | Revisó mi repo del proyecto `casa-aurora` (código, `pom.xml`, `vercel.json`, workflow) y armó el C4 nivel 1 y 2 en Mermaid. Antes de dármelo, generó los diagramas para comprobar que no tuvieran errores de sintaxis. | Le reclamé: *"pero eso no es de casa aurora"*. Me explicó que sí lo era y por qué convenía ese sistema. Lo acepté: *"ah okay, entonces si va conforme a CASA-AURORA"*. |
| 4 | *"ahota necesito esta"* + captura de la Práctica 7 (ADR) | Escribió el ADR-001 comparando monolito modular, microservicios y serverless, y eligió el monolito modular con argumentos del contexto real (una sola usuaria, poco tráfico, plan gratis, transacción al asignar botellas). | Lo revisé y lo subí en `feature/practica-7`. |
| 5 | *"ayudame con esta parte"* + captura de la Práctica 8 (pipeline) | Escribió `.github/workflows/ci.yml`, simuló cada paso contra mi repo antes de dármelo y validó el YAML. | Lo subí, el run salió en verde y tomé la captura para la evidencia. |
| 6 | *"por partes, estoy aqui"* + capturas de mi pantalla | Me guio paso por paso y revisó mi rama después de cada commit para confirmar qué había quedado realmente en GitHub. | Me detectó varios errores míos antes del merge (ver sección 3). |

---

## 2. Crítica del diff (`enfermo.js` → `sano.js`)

El diff más importante de la sesión fue el refactor de la Práctica 5. Estas son mis observaciones.

### Observación 1 · La primera versión del refactor **cambiaba el resultado**
La IA primero escribió el descuento y el impuesto así:

```js
return monto * (1 - descuento);   // versión 1 de la IA
```

y el original hacía:

```js
r = r - r * d;                    // enfermo.js
```

En matemáticas son iguales; en punto flotante (IEEE 754) **no**. Con el pedido de prueba, la versión 1 daba **244.37** para un cliente frecuente en Honduras y el original daba **244.38**. Pasó lo mismo en 4 de las 16 combinaciones (por ejemplo, mayorista en Honduras: 215.62 contra 215.63). El test *"el código sano da el mismo resultado que el enfermo"* falló, y la IA tuvo que cambiar la fórmula a `monto - monto * descuento`.

**Por qué importa:** en un sistema de cobro, un centavo de diferencia por pedido es un bug real. Un refactor promete *no cambiar el comportamiento*, y sin el test de equivalencia este error habría pasado sin que nadie lo notara. **Conclusión:** a la IA no se le cree "porque compila"; el test de caracterización fue lo que la frenó.

### Observación 2 · El refactor **conserva un bug en silencio** (valores por defecto con `?? 0`)
```js
const impuesto = IMPUESTO_POR_PAIS[codigoPais] ?? 0;
```
Si alguien escribe el país en minúscula, `aplicarImpuesto(100, "hn")` devuelve **100**: no cobra el 15 % de ISV y **no avisa nada**. Lo mismo pasa con un tipo de cliente inexistente: no tiene descuento y no da error. El código enfermo tenía exactamente el mismo problema. La IA lo copió para mantener la equivalencia, pero no lo señaló como riesgo en el diagnóstico.

**Lo que yo haría:** normalizar la entrada con `codigoPais.toUpperCase()` y lanzar un error si el país o el tipo de cliente no existen. Es mejor que el sistema falle con un mensaje claro a que cobre mal sin decir nada.

### Observación 3 · Se eliminó un efecto secundario **sin test que lo cubra**
`enfermo.js` imprimía `console.log("pedido grande!!")` cuando el total pasaba de 1000. `sano.js` lo quitó. El `DIAGNOSTICO.md` lo justifica (una función de cálculo solo debe calcular) y estoy de acuerdo, **pero es un cambio de comportamiento**, y el refactor decía no cambiar ninguno. Además, ningún test cubre un pedido de más de 1000.

**Lo que yo haría:** dejarlo explícito como una decisión y no como una limpieza. Si ese aviso se usaba para algo, moverlo a una función aparte (`esPedidoGrande(total)`) con su propio test.

### Observación 4 · La cobertura de los tests es **estrecha**
El test de equivalencia recorre 4 tipos de cliente × 4 países, pero **siempre con el mismo pedido** de 250. No prueba un pedido vacío a nivel de total, ni cantidades decimales, ni montos grandes donde el redondeo se comporta distinto. 6 tests en verde dan una falsa sensación de seguridad.

**Lo que yo haría:** agregar varios pedidos de prueba (vacío, uno solo, más de 1000 y con precios como 0.1 y 0.2, que son típicos del error de flotantes).

---

## 3. Otras observaciones de la sesión

- **La IA verificó antes de proponer, y eso evitó errores.** En la Práctica 8, su primer comando para el pipeline (`node --test practica-5/tests/`, pasando la carpeta) **falló** en su entorno. Lo cambió por la ruta del archivo antes de dármelo. En la Práctica 6 generó los diagramas Mermaid para comprobar que no tuvieran errores de sintaxis.
- **Los errores de la sesión fueron más míos que de la IA, y ella los detectó revisando mi repo:** dos veces escribí `feature/practica-N` en la casilla de *nombre de archivo* en vez de crear una rama, una vez pegué el token en `arquitectura.md` en vez de en el `README.md`, y una vez creé `.github/workflows/` dentro de `practica-5/`, donde GitHub no lo habría ejecutado.
- **La documentación de la IA envejece.** El C4 y el ADR dicen que la base de datos es "H2 hoy, SQL Server después", porque eso era lo que había en el repo cuando la IA lo leyó. Después decidí usar **Postgres en Neon** para Casa Aurora, así que hay que actualizar esa parte. La IA trabaja con una foto del momento.
- **Advertencia que la IA no anticipó:** el run en verde muestra un aviso de que las acciones `checkout@v4` y `setup-node@v4` usan Node 20, que está obsoleto. No rompe nada hoy, pero es deuda técnica para el pipeline.
- **El primer formato no se ajustaba a mi forma de trabajar:** me dio un `.zip` cuando yo edito desde la web. Aprendí que conviene decirle desde el inicio cómo voy a trabajar.

---

## 4. Reflexión

La IA me ahorró mucho tiempo de escritura, pero lo que **hizo confiable** el resultado no fue la IA, sino tres controles: los **tests** (que encontraron el error de centavos), el **pipeline de CI** (que vuelve a correr esos tests en cada push) y el **pull request** (que me obliga a mirar el diff antes de mezclarlo a `main`). Mi trabajo no fue copiar y pegar, sino **revisar**: decidir sobre qué sistema hacer el C4, detectar que la documentación ya no coincide con mi base de datos actual y señalar lo que el refactor dejó pasar (los valores por defecto silenciosos y el efecto secundario eliminado).
