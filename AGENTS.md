# Notes for AI Assistants

This repository is the Modbus Generic Binding for openHAB: a `modbus:generic` Thing whose channels are Modbus registers, plus YAML device templates.
Read [README.md](README.md) for the user view and [BUILDING.md](BUILDING.md) for the build.

## Layout

| Path                                   | Content                                                              |
|----------------------------------------|----------------------------------------------------------------------|
| `src/main/java/.../internal/`          | Handler (`GenericDeviceHandler`), block planning, value codec, configs |
| `src/main/resources/OH-INF/`           | Thing and channel types, `config/config.xml`, `i18n/generic.properties` |
| `src/test/java/`                       | JUnit 5 and Mockito tests                                            |
| `templates/`                           | Device templates (`.yaml`), notes (`.md`), rules (`.js`)             |
| `schema/template.schema.json`          | JSON Schema of the templates; `schema/validate.py` checks them        |
| `docs/`                                | Guides: [writing templates](docs/writing-templates.md), [porting Home Assistant configurations](docs/home-assistant-modbus.md) |

## Commands

```bash
mvn -f pom-local.xml package          # build and run all tests, jar in target/
mvn -f pom-local.xml spotless:apply   # format like openhab-addons
python3 schema/validate.py            # check templates and that schema and config.xml agree
```

## Conventions

- Code follows the openhab-addons rules: `@NonNullByDefault`, no new dependencies, logging via SLF4J, author tag `Robert Danzmayr - Initial contribution` in new files.
- A new channel parameter needs all of: the field in `RegisterConfig` (or `DeviceConfig`), `config.xml`, `generic.properties`, the parameter table in `README.md`, `schema/template.schema.json`, and a test. `schema/validate.py` fails if schema and `config.xml` differ.
- Parameter names follow the Home Assistant Modbus integration in `camelCase` where one exists (`inputType`, `dataType`, `nanValue`, ...).
- Behaviour changes need a test in `GenericDeviceHandlerTest` that drives the handler through its recorded polls and writes.
- One feature per pull request. Commit messages: imperative subject, a short body that says why.
- Documentation is English, short sentences, one sentence per line in Markdown.

## Templates

Follow [docs/writing-templates.md](docs/writing-templates.md). In short: real sources only, a header with sources and test device, `expect` or `expectAvailable` for the fitting check, no writable reset or restart registers, limits on every writable set value.
