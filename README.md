# .github

El repositorio especial de la organización **Kitsune-Architecture**. No tiene código de Kitsune:
tiene lo que GitHub muestra y comparte para toda la organización.

| Ruta | Qué es |
|---|---|
| `profile/README.md` | La portada de la organización |
| `.github/workflows/` | Workflows reutilizables: Dart CI y Flutter CI, con la versión fijada |
| `CONTRIBUTING.md` | Cómo contribuir a cualquier repositorio: la firma de los commits (DCO) y qué no puede hacer un agente |
| `.github/workflows/dco.yml` | La comprobación de esa firma, que llama cada repositorio |
| `ISSUE_TEMPLATE/spec-change.yml` | La plantilla *Spec change*, la de por defecto en todos los repositorios |
| `ISSUE_TEMPLATE/open-case.yml` | La plantilla *Open case*: un caso que ninguna regla cubre y cómo lo resolvió un proyecto |

La especificación, sus versiones y su sitio están en
[kitsune-architecture](https://github.com/Kitsune-Architecture/kitsune-architecture). Las normas
para cambiar este repositorio, en [AGENTS.md](AGENTS.md).

## Usar los workflows reutilizables

GitHub exige que un *reusable workflow* viva en `.github/workflows/`, sea cual sea el repositorio.
Como este se llama `.github`, la ruta repite la carpeta, y es correcta:

```yaml
jobs:
  ci:
    uses: Kitsune-Architecture/.github/.github/workflows/flutter-ci.yml@main
    with:
      working-directory: .
      flutter-version: "3.44.7"   # la del proyecto; sin ella, la fijada aquí
```

`dart-ci.yml` funciona igual, con `sdk` en lugar de `flutter-version`. Las versiones por defecto
están fijadas: una versión nueva de Dart o de Flutter no rompe un build por sí sola.
