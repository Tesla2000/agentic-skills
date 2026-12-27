---
name: cli
description: CLI app pattern using pydantic-settings BaseSettings as a three-stage pipeline of service fields (getter, processor, tuple of output savers) with a minimal cli_cmd entry point
---

# CLI Apps

- Use pydantic-settings BaseSettings exclusively.
- Entry point is cli_cmd (sync or async). No other methods on the settings class.
- The settings class runs three stages, in this order. Each stage is a service held as a field:
  1. `getter`: fetches raw data from outside (API, file, database). Its entry method takes plain
     values from the settings fields and returns the fetched data.
  2. `processor`: turns the fetched data into a report model. Data in, data out, no I/O.
  3. `outputs`: a `tuple` of output services. Each one saves or prints the report (stdout, file, ...).
- Services are always fields. Never construct a service inside a method from raw arguments.
  A service's entry method receives plain values; it does not build other services.
- cli_cmd only calls the three stages in order. No branching and no data transformation in it.
- Errors are returned as values inside the data the getter returns, and handled by the processor
  or the output services. They are not raised.
- Use cli_kebab_case=True.

```python
class Main(BaseSettings):
    model_config: ClassVar[SettingsConfigDict] = SettingsConfigDict(
        cli_parse_args=True,
        cli_kebab_case=True,
    )

    getter: DataGetter
    processor: DataProcessor = DataProcessor()
    outputs: tuple[AnyOutput, ...] = (PrintOutput(),)

    async def cli_cmd(self) -> None:
        data = await self.getter.fetch()
        report = self.processor.process(data)
        for output in self.outputs:
            output.save(report)
```

The entry point is `__main__.py` in the package. It imports the settings class from its own
module and runs it through `CliApp`, which parses the arguments and calls `cli_cmd`. Do not put an
`if __name__` block in the settings module.

```python
# pkg/__main__.py
from pydantic_settings import CliApp

from pkg.main import Main

if __name__ == "__main__":
    CliApp.run(Main)
```

## Layout

- A service with a single implementation is one file in its own package directory, exported
  through `__init__.py`.
- A stage with 2+ implementations (such as `outputs`) is a directory with `types.py` (the type-tag
  StrEnum), one file per service, and `__init__.py`, which only re-exports the services. The settings
  field annotates the union inline, such as `tuple[PrintOutput | JsonFileOutput, ...]`, because an
  alias in `__init__.py` is non-empty code that the linter rejects.
- Data passed into a service entry method is a pydantic model when it has more than two values,
  such as an `OfferQuery`. Methods take at most two parameters.
- Report and data models are pydantic models in the models package. Services return them.
- Each service follows the services skill: frozen BaseModel, `extra="forbid"`, injected logger.

## Rules for the stages

- The settings class holds only the stage services. It has no raw config fields such as API keys,
  queries, or paths. Each service holds the values it needs as its own fields, so a getter that
  needs no API key (such as a file getter) has no such field. The entry methods take no config
  arguments. Tests replace a stage by passing a different service instance to the settings class.
- The output services take the report only. Each one decides what to print or write.
- Do not put an `if __name__` block in the settings module.
