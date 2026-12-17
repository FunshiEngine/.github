# FunshiEngine

FunshiEngine es un proyecto de software libre enfocado en el desarrollo de motores gráficos y herramientas relacionadas con gráficos por computadora.
La organización reúne los proyectos, herramientas y recursos relacionados con el desarrollo de FunshiEngine.

## Qué hacemos

FunshiEngine es una organización de desarrollo de herramientas y motores para juegos. Mantenemos un motor escrito en C++17 cuyo núcleo no depende de ninguna API gráfica, junto con un generador de assets, una biblioteca de serialización de escenas, una terminal (CLI), un servidor MCP, un asistente de escritorio y un agente de código que operan sobre él. Funshi Hub instala y elige las versiones del motor y de sus apps, y el sitio del Workshop es el lugar para compartir mods y contenido de la comunidad.

## Repositorios

| Repositorio | Rol | Estado | Stack |
|-------------|-----|--------|-------|
| [FunshiEngineCore](https://github.com/FunshiEngine/FunshiEngineCore) | Núcleo del motor | Activo | C++17, CMake, Dear ImGui, Bullet, Assimp |
| [FunshiEngineOpenGL](https://github.com/FunshiEngine/FunshiEngineOpenGL) | Motor y editor sobre OpenGL (escritorio y Android) | Activo · v0.6.32 | C++17, OpenGL 3.3, OpenGL ES 3.0, CMake |
| [FunshiEngineVulkan](https://github.com/FunshiEngine/FunshiEngineVulkan) | Motor sobre Vulkan | Activo | C++17, Vulkan, CMake |
| [FunshiEngineDirectX](https://github.com/FunshiEngine/FunshiEngineDirectX) | Backend render DirectX | Inestable / en preparación | C++ |
| [FunshiEngineEditor](https://github.com/FunshiEngine/FunshiEngineEditor) | Editor gráfico independiente | Inestable / migrando y refactorizando | C++17, CMake, Dear ImGui, OpenGL |
| [FunshiEngineKromax](https://github.com/FunshiEngine/FunshiEngineKromax) | — | Inestable / en preparación | C++ |
| [FunshiEngineAssets](https://github.com/FunshiEngine/FunshiEngineAssets) | Generación e inspección de assets | Activo · v0.2.0 | C++17, CMake, nlohmann/json, miniz, stb |
| [FunshiEngineSceneSerialization](https://github.com/FunshiEngine/FunshiEngineSceneSerialization) | Lectura y escritura de escenas y prefabs | Activo · v0.0.02 | C++17, CMake, nlohmann/json |
| [FunshiEngineCLI](https://github.com/FunshiEngine/FunshiEngineCLI) | Terminal JSON + TUI | Activo · v0.6.2 | C++17, CMake, nlohmann/json, FTXUI |
| [FunshiEngineMCP](https://github.com/FunshiEngine/FunshiEngineMCP) | Servidor MCP (Model Context Protocol) | Activo · v0.1.1 | C++17, CMake, MCP, JSON-RPC |
| [FunshiEngineAI](https://github.com/FunshiEngine/FunshiEngineAI) | Asistente de escritorio | Activo · v1.1.2 | Kotlin, Compose Desktop, llama.cpp |
| [Silvy](https://github.com/FunshiEngine/Silvy) | Agente de código | Activo | C++17, llama.cpp, cpp-httplib |
| [FunshiEngineHub](https://github.com/FunshiEngine/FunshiEngineHub) | Launcher y administrador de versiones (Funshi Hub) | Experimental | Kotlin, Compose Desktop, C++17 |
| [FunshiEngineWorkshopWeb](https://github.com/FunshiEngine/FunshiEngineWorkshopWeb) | Sitio del Workshop | Experimental | Astro, Node.js, TypeScript |
| [WebSite](https://github.com/FunshiEngine/WebSite) | Sitio de la organización | Activo | Astro, Node.js |

## Tecnologías

- **Lenguajes**: C++17, Kotlin, Java, Rust (scripts del motor) y TypeScript.
- **Gráficos**: OpenGL 3.3, OpenGL ES 3.0 y Vulkan.
- **Interfaz**: Dear ImGui en el editor, Compose Desktop en el asistente y en Funshi Hub, y Astro en los sitios.
- **IA**: llama.cpp y el protocolo MCP.
- **Compilación y CI**: CMake, Gradle, GitHub Actions y Dependabot.

## Principios

Las contribuciones son bienvenidas. Antes de realizar cambios importantes, consulta CONTRIBUTING.md y revisa la documentación y arquitectura existente del proyecto.
- **Documentación junto al código** — cada afirmación se comprueba contra el repositorio del que procede.

## Cómo contribuir

1. Elige un repositorio y lee su `README.md` y `AGENTS.md`.
2. Crea una rama desde su rama por defecto (`main` o `develop`).
3. Envía un Pull Request describiendo tu cambio.

## Licencia

Los proyectos están bajo [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Consulta el archivo `LICENSE` de cada repositorio.

## Contacto

Dueño de la organización: [@XGGMasterX](https://github.com/XGGMasterX)

Sitio de la organización: [funshiengine.github.io/WebSite/](https://funshiengine.github.io/WebSite/)

YouTube: [youtube.com/@FunshiEngine](https://www.youtube.com/@FunshiEngine)
