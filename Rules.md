Hello! Here you will find a list of rules that we follow in order not to break anything. _**Please read them very carefully before starting work.**_

# General Rules:
1. **NEVER** commit directly to `master` except for in special circumstances. Anything that is in the `master` branch is ready for deployment. So, we must create separate branches and test them before implementing them into `master` or we may end up with an undeployable and broken `master`. For more, [Visit This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/wiki/How-to-Use-GitHub-Repositories).
2. **ALWAYS** add a list of changes (Changelog:) of your branch in the initial pull request comment. [Visit This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/pull/870) to see an example.
3. **ALWAYS** mention how to test your features/fixes. If you changed some event, explain how to fire it etc. Visit [This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/pull/948) and [This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/pull/856) to see an example.
4. **ALWAYS** describe commits clearly, so that the commit can be used to compile larger logs and patch notes. Visit [This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/commit/6470679c3b890da19690a9f4ee0df80f7834287e) and [This Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/commit/88b34a375aa910a0163e60766db1068138d3e278) to see an example. If you use _**TortoiseGit**_, the first line of the commit message is a commit's summary, it must be as short and clear as possible, keep it in mind.
5. If your pull request is currently a work in progress and requires more commits before review/finalization, **ALWAYS** write in "_**WIP**_" at the end of your pull request title. This will have GitHub mark it as a pull request that should not be merged yet.

# Flag Rules:
1. Make sure that your flag/CoA emblem **DOES NOT** go beyond these borders: `Warcraft-Guardians-of-Azeroth\artist_resources\flags`.

# Localization Rules:
1. **DO NOT** open `.csv` files in any program except [_**OpenOffice Calc**_](https://www.openoffice.org/download/index.html) using [These Settings](https://ck2.paradoxwikis.com/Localisation#OpenOffice_Calc.2FLibreOffice_Calc). If you open Russian localization files, use `Cyrillic (Windows-1251)` instead of `Western Europe (Windows-1252/WinLatin 1)`.