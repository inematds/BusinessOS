# BusinessOS

[![BusinessOS: tu empresa en una sola pantalla](guia/assets/banner-es.jpg)](https://inematds.github.io/BusinessOS/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Aviso de INEMA: esto es una base, no un sistema listo para usar.** Este es un fork del proyecto abierto [Miosa-osa/BusinessOS](https://github.com/Miosa-osa/BusinessOS), creado por Miosa (licencia Apache 2.0). **INEMA todavía no lo ha instalado ni probado.** Con respecto al original, solo agregamos este bloque inicial, los READMEs en inglés y español, la carpeta `guia/` y su publicación.

## Qué es

BusinessOS es un programa abierto que reúne clientes, proyectos, tareas y agentes de IA en un área de trabajo en tu computadora. Sirve para quien dirige una empresa y está cansado de buscar cada cosa en un lugar distinto. Viene vacío: la estructura está ahí, y tú registras los datos y creas las ventanas de tu negocio. Para instalarlo, necesitas tener experiencia en programación o contar con alguien técnico cerca. INEMA todavía no lo ha probado: lo que está escrito aquí proviene de la documentación y del código de Miosa.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/BusinessOS/guia/es/**

## Pídele a tu IA que lo haga contigo

```
Lee el repositorio https://github.com/inematds/BusinessOS (README.md, AGENTS.md y docs/development/DEVELOPER_QUICKSTART.md). Es una base abierta de Miosa que INEMA todavía no ha probado.
1. Explícame en lenguaje sencillo qué trae ya, qué viene vacío y qué no hace.
2. Ayúdame a planificar un solo módulo para mi empresa. Una pregunta a la vez: de qué trabajo se trata, quién participa, qué queda guardado, quién decide y qué herramientas ya uso. Después escribe la ficha.
3. Dime si esta computadora tiene lo que pide la instalación y qué falta. No instales ni cambies nada antes de que yo diga que sí.
4. Con mi aprobación: descárgalo en una carpeta de prueba, sigue la instalación del README y verifica que todo haya arrancado. Si algo falla, muéstrame el error real, sin decir que funcionó.
5. Confirma que la IA está configurada para ejecutarse en mi máquina y avísame antes de usar cualquier servicio de pago o clave.
Usa solo datos inventados. No registres clientes reales.
```

## Cuánto cuesta

La guía y el programa son gratis. Con la IA en tu máquina, no se cobra por uso, pero necesitas una computadora que lo soporte. Si eliges una IA de internet, el servicio puede cobrar por uso: consulta el precio en el sitio oficial. La instrucción lista para copiar usa tu plan de Claude o de ChatGPT.

- **🧠 IA por suscripción:** Claude Code o Codex lee, explica e instala con tu aprobación. Consume el límite de tu plan.
- **⚙️ Programa en tu máquina:** pantallas, registros, memoria y, si instalas Ollama, la IA local.
- **🔌 API de servicio (opcional):** Ollama Cloud, Anthropic o Groq, con tu propia clave. Elige en `AI_PROVIDER`, en el archivo `desktop/backend-go/.env`.

## Qué incluye el kit

Este kit sirve para que armes el sistema de tu empresa, con personas y agentes de IA en la misma pantalla. Para eso, recibes:

**El programa de Miosa**

- **Área de trabajo:** abre cada parte de la empresa en una ventana.
- **Módulos:** 38 en el código, 15 ya activados en un espacio nuevo.
- **Creador de módulos:** arma la ventana que le falta a tu negocio.
- **Memoria de la empresa (`optimal-engine/`):** guarda lo que se sabe, con su origen, para personas y agentes.
- **Personas y roles:** separa a quien administra de quien solo participa.

**Y lo que viene incluido**

- **Instalador guiado (`make onboard`):** verifica qué falta y prepara la primera apertura.
- **Instrucciones para agentes (`AGENTS.md`):** le dicen a tu IA qué leer antes de modificar algo.
- **Documentación y pruebas de Miosa:** en inglés, para quien vaya a modificar el código.
- **Guía e instrucción lista para copiar:** hechos por INEMA, en portugués, inglés y español.

---

## Instalación técnica

Resumen de la documentación de Miosa. **INEMA no ha ejecutado estos comandos.** Las instrucciones originales son para macOS; el código tiene ajustes para Linux.

| Necesitas tener | Versión requerida |
|---|---|
| Node.js | 22 o más reciente |
| pnpm | 9.15.4 |
| Go | 1.26.2 |
| PostgreSQL | 14 o más reciente |
| Redis | 7 o más reciente |
| Elixir y Mix | estable actual |
| Python | 3 |

La IA local usa Ollama, que se instala por separado. El instalador también pide `curl` y OpenSSL.

**Qué IA se está usando.** El servidor lee `AI_PROVIDER` primero del entorno y después de `desktop/backend-go/.env`. El archivo de ejemplo trae `ollama_local`, y la instalación conserva la elección de un `.env` que ya exista. Si falta en ambos lugares, el valor predeterminado es `ollama_cloud`. En cualquier caso, un proveedor sin la clave correspondiente vuelve a Ollama local.

## El proceso, de principio a fin

1. 🧠 Planifica un solo módulo, con el pedido de arriba. No necesitas instalar nada.
2. ⚙️ Descarga: `git clone https://github.com/inematds/BusinessOS.git && cd BusinessOS`
3. ⚙️ Primera instalación: `make onboard`
4. ⚙️ Verifica los servicios: `make dev-local-verify`
5. 🧠 Abre `http://localhost:5273/register` y crea la cuenta local.
6. 🧠 Confirma `AI_PROVIDER` en `desktop/backend-go/.env` antes de registrar a alguien.
7. ⚙️ En el día a día: `make dev-local` para abrir y `make dev-local-stop` para detener.

## Más en INEMA.CLUB

Guía: https://inematds.github.io/BusinessOS/guia/es/ · Portal: https://inema.club

El README original de Miosa está en inglés al final de [README.md](README.md).
