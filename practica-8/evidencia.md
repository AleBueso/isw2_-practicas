# Práctica 8 · Pipeline verde + URL viva

## 1. Run en verde

Captura del run de GitHub Actions en verde:
<img width="886" height="449" alt="image" src="https://github.com/user-attachments/assets/b6d26eec-5e71-4156-9b0d-c6ff3fa34152" />

Todos los runs: https://github.com/AleBueso/isw2_-practicas/actions

## 2. URL pública

**Casa Aurora:** https://casa-aurora-s104.onrender.com

- Responde con **HTTPS** en un dominio público (no localhost ni una IP).
- Backend Spring Boot desplegado en **Render** como contenedor Docker.
- Health check: https://casa-aurora-s104.onrender.com/api/health

## 3. Qué corre mi pipeline

Archivo: `.github/workflows/ci.yml`

Se ejecuta en cada **push**, en cada **pull request** y también a mano (`workflow_dispatch`).

| Paso | Qué hace |
|---|---|
| 1. Descargar el código | `actions/checkout` baja el repo a una máquina Ubuntu de GitHub |
| 2. Instalar Node.js 22 | `actions/setup-node` prepara el entorno |
| 3. Correr los tests | `node --test` ejecuta los 6 tests de la práctica 5 (código sano vs. enfermo) |
| 4. Revisar entregables | Comprueba que existan el diagnóstico, el C4 y el ADR |
| 5. Revisar el token | Verifica que el README tenga el token de propiedad |

Si cualquier paso falla, el run sale en rojo ❌ y el pull request avisa antes del merge. Así no entra a `main` código que rompe los tests.
