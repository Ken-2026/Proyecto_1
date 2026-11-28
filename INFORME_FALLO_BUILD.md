# Informe del fallo del job `build`

**Repositorio:** `Ken-2026/Proyecto_1`  
**Ejecución:** [41476997094](https://github.com/Ken-2026/Proyecto_1/actions/runs/41476997094)  
**Job:** [build (125385098295)](https://github.com/Ken-2026/Proyecto_1/actions/runs/41476997094/job/125385098295)  
**Commit analizado:** `104c96b9f4914483e606681d5d6725491a538610`  
**Fecha de la ejecución:** 2 de noviembre de 2026

## Causa confirmada

La compilación terminó con el error `NETSDK1004`: no existía
`obj/project.assets.json` y MSBuild indicó que era necesario ejecutar una
restauración de paquetes NuGet.

El workflow compiló con:

```text
dotnet build MiOcrPotente.sln -c Release --no-restore
```

La opción `--no-restore` impide que `dotnet build` restaure las dependencias.
Como GitHub Actions prepara un checkout limpio y el workflow no había ejecutado
antes `dotnet restore`, no se había generado el archivo de dependencias que la
compilación necesita. Por eso el job falló antes de llegar al paso de
publicación.

## Qué funcionó y qué no

- El checkout del repositorio y la instalación de .NET finalizaron.
- El script descargó correctamente los modelos OCR `spa` y `eng`.
- **Falló el paso `Build`** por la ausencia de `obj/project.assets.json`.
- El paso `Publish` y la carga del artefacto no llegaron a ejecutarse.

## Mensajes que no fueron la causa

- La advertencia de `punycode` obsoleto y el aviso sobre Node.js 20 no detuvieron
  el job; el error fatal fue `NETSDK1004`.
- Que el runner tuviera el SDK .NET 10 disponible tampoco es lo que señala el
  error: el proyecto necesitaba restaurar sus paquetes antes de compilar.

## Corrección recomendada

Permitir que `dotnet build` y `dotnet publish` hagan la restauración automática,
quitando `--no-restore`; o añadir una restauración explícita antes de ambos
pasos. Si se conserva `--no-restore` en la publicación para `win-x64`, la
restauración debe incluir también ese identificador de runtime.

## Alcance

Este diagnóstico describe la ejecución y el commit indicados arriba. La rama
actual del entorno de trabajo no contiene el workflow ni el proyecto de ese
commit, por lo que este informe no afirma que la misma configuración exista en
la versión actual del repositorio.
