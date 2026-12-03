# Tests

All automated tests of the repository live in this folder.

```
Tests/
  SkillMonitor.Tests/   xUnit tests for the app and the SkillMonitor.Controls library
  Install/              Pester tests for the install scripts (Deploy prompt 1)
  ManualValidation.md   visual checklist run by a person
```

The `SkillMonitor.Tests` project is created by [`Prompts/Initial/01-core-app.md`](../Prompts/Initial/01-core-app.md) and extended by every later prompt.

## Run

```
dotnet test Tests\SkillMonitor.Tests\SkillMonitor.Tests.csproj
```

## Rules

- xUnit. Test services and pure logic; do not instantiate real windows or forms.
- Use temporary folders and temporary SQLite databases. Delete them when the test ends.
- Never touch the real `C:\SkillMonitor`, the real Downloads folder, the real Start Menu, or the real registry.
- No network. Use a fake `HttpMessageHandler`. No real sound. Use a fake clock and a fake sound player.
- Never put a secret or an API key in a test.
- Tests that need a junction or symbolic link create it themselves. If the environment does not allow it, use the fake attribute source and record why.
- Every test must fail if the logic under test is inverted.
- Drawing code (GDI+) and window procedures are checked by hand with `ManualValidation.md`.

The agent that builds this project never runs the application. A person runs the manual checklist.
