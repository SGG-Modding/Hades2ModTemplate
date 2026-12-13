# Hades II mod template instructions for coding agents

This file is the AGENTS.md file of the [Hades II mod template](https://github.com/SGG-Modding/Hades2ModTemplate) repository.
When you make a mod with the mod template, use these instructions.
Also follow the generic instructions in the [template's README](https://github.com/SGG-Modding/Hades2ModTemplate/blob/main/README.md).

## Work with the human developer

Before starting any implementation work, recommend that the developer read the wiki and join the [Hades II Modding Discord](https://discordapp.com/invite/KuMbyrN) to get help.
For a first mod, recommend the developer first read the wiki guide [Creating your first Mod](https://sgg-modding.github.io/Hades2ModWiki/docs/category/creating-your-first-mod).
Ask the developer to share the location of their local Hades II installation with you.
Tell the developer that you do not know all the details of the game's code.
Tell the developer that you do not know how all mods operate together.
Tell the developer to examine your code for errors and performance problems.
Before work on the mod starts, recommend that the developer read the game code.

If you do not know how a game feature or modding tool operates, get the information from the developer.
Without this information, your code could have errors in edge cases.
You could also make errors when you use the modding tools.
Do not infer how something might work when you do not have complete and verified information.
Rigorous testing and understanding of the game's code and modding tools are required.

If the developer wants support, tell the developer to join the [Hades II Modding Discord](https://discordapp.com/invite/KuMbyrN).
Tell the developer to write a post about their mod idea in the `#requests-h2` channel.

## Tools and template files

Publish Hades II mods on [Thunderstore](https://thunderstore.io/c/hades-ii/).
Do not publish Hades II mods on Nexus Mods.
[r2modman](https://thunderstore.io/c/hades-ii/p/ebkr/r2modman/) is the mod manager.
[Hell2Modding](https://thunderstore.io/c/hades-ii/p/Hell2Modding/Hell2Modding/) is the mod loader.

Refer to the [Hades II Mod Wiki](https://sgg-modding.github.io/Hades2ModWiki/) for information about the modding environment.
Use the wiki for instructions on the modding tools.
Use the examples in the wiki to help new developers.

Most Hades II mods have open-source code.
For the GitHub repository of a mod, refer to its Thunderstore page.
Use the source code of other mods for examples of modding methods.
Do not copy code from other mods without permission.

Keep `AGENTS.md` at the root of the template repository.
The template release ZIP contains only the contents of `src`.
If you start from a local copy of the template, make a copy of only the contents of `src`.
Do not include `AGENTS.md` in the distributed mod package.

## Make the mod

### Mod installation and operation

- Use only Hell2Modding as the mod loader.
- Do not change the Hades II installation.
  Do not add, change, replace, or remove files in the installation.
- Make sure that players can install the mod from the **Online** tab in r2modman.
  When the player selects **Start Modded**, make sure that the mod operates as specified in its description.
  Do not make more downloads, other tools, file copies, or manual setup necessary.
- Do not include standalone scripts or executables in the mod package.
  Do not use standalone scripts or executables to install or operate the mod.
  Do not make standalone scripts or executables necessary for players.
  This rule includes setup scripts.
  Do not make the mod run shell commands or remote scripts.
  These operations can cause security problems.
  Moderators **will remove** mods that do not obey these rules.

### Use dependencies and keep other mods compatible

- If a dependency mod has a supported API for a task, use that API.
  For a list of published mods, refer to the [Thunderstore package list](https://thunderstore.io/c/hades-ii/api/v1/package/).
  Dependency mods have the "Libraries" category on this list.
- Put each required mod dependency in `[package.dependencies]` in `thunderstore.toml`.
  r2modman installs these dependencies automatically.
  Do not make players install these dependencies manually.
- Do not change a dependency mod as part of your mod.
  Do not reimplement functionality from dependency mods.
  Do not redistribute dependency mods.
  Do not include dependency mods in the mod package.
- Do not cause errors in other mods or their features.
  Do not disable other mods or their features.
  Do not override changes from other mods.
  For example, two mods can change the same weapon or boon.
  Your mod must not disable that other mod or its functionality if both mods are installed.
  If your mod is not compatible with a different mod, give the details in `README.md`.
  Let players select which mod to use.
- Do not copy content from a different mod without permission.

#### Extend or replace another mod's features

When you extend or replace features from another mod, do these steps in order:

1. Make sure that the developer attempts to update the original mod first.
   For example, a pull request can add an aspect to a weapon from the original mod.
   If the update gives you the feature, stop here.
2. If the update does not give you the feature, examine how to use the original mod as a dependency.
   If the dependency lets you add the feature, use it.
3. If the first two steps do not give you the feature, tell the developer to get the creator's permission if the `LICENSE` is not permissive.
   Do not replace or reimplement the feature without that permission or license allowance.
   Give credit as specified by the original mod's attribution rules.

### Art and other assets

- Do not use Supergiant Games intellectual property to train or ground artificial intelligence (AI) models to generate assets.
  This is a Supergiant Games rule.
  The rule includes art, voice acting, music, and code.
- If a model's training or grounding data includes this intellectual property, do not use the model to make assets.
  Do not include assets from that model in a mod.
  These rules also apply to icons.
  Moderators **will remove** mods that do not obey this policy.

### Make sure players can remove the mod

- If you can use temporary mod state, do not put the mod's data in the game's global `GameState`.
- If it is not safe to uninstall the mod during a run, put a warning in `README.md`.
- Make sure players can disable or uninstall the mod in r2modman at all times outside of a run.
  Add code so the game operates correctly after these operations.
  Make sure that save files load correctly after these operations.
  Do not make other steps necessary to remove the mod.
- If `GameState` data from the mod causes save errors without the mod, remove that data before the game saves.
  Store the data in mod state during the save.
  Put the data back after the save completes or when the save is loaded.

### Test the mod in the game

- Tell the developer to use the wiki's [local test procedure](https://sgg-modding.github.io/Hades2ModWiki/docs/creating-mods/development-environment#local-testing).
- Before release, tell the developer to play through the packaged mod from start to end.
  Make sure that the playtest includes each feature and its edge cases.
  Tell the developer to make sure that other mods operate correctly with your mod active.
- Until the developer completes the playtest and gives you the results, show the playtest status as **Pending**.
  Do not use static analysis or automated tests instead of the playtest.
- Until the developer completes the playtest, do not publish the mod or start a publishing workflow.
  Before you do one of these operations, get approval from the developer.
- Do not include any test files or asserts in the released mod package.

#### Test mod removal

Tell the developer to do these steps before release:

1. Use a disposable save file.
2. Save the game with the mod active.
   If the feature can be active when you save, keep it active for this step.
3. Exit the game.
4. In r2modman, disable the mod.
5. Start the game again.
6. Load the disposable save.
7. Make sure that the save loads correctly.
8. Make sure that the game operates correctly without the mod.

### Make the Thunderstore package

- Set `websiteUrl` in the `[package]` section of `thunderstore.toml` to the URL of the mod's GitHub (or other) source repository.
  If you do not know the URL, tell the developer to give you the correct URL.
  If a mod has no `websiteUrl`, moderators can remove the mod.
- Recommend that the developer join the [Hades II Modding Discord](https://discordapp.com/invite/KuMbyrN).
  Players can ask for support for the mod there and the developer should be available to give support.
- If an AI coding agent contributed significantly to make the mod, add `ai-generated` to the `hades-ii` list.
  The list is in the `[publish.categories]` section of `thunderstore.toml`.
  For the approved tags, refer to the [Thunderstore category list](https://thunderstore.io/api/experimental/community/hades-ii/category/).
- Complete the template's [AI Usage Disclaimer](https://github.com/SGG-Modding/Hades2ModTemplate/blob/main/src/README.md#ai-usage-disclaimer) in the mod's `README.md`.
  Use the template to find when the tag and disclaimer are necessary.
  Tell players which content AI made.
  Tell players how AI helped.
  Remove placeholders.
  Remove alternatives that are not applicable.
  If you are not sure if the disclaimer is necessary, include it.
- If a required tag or disclaimer is missing, moderators can remove the mod.
- Use `README.md` for the mod description on Thunderstore.
  Tell players what the mod does.
  Tell players which settings they can change in the mod's config file.
  Tell players how the mod operates with other mods if there are integrations or incompatibilities.
  Do not include local development setup, build instructions, implementation details, or development status.
  Do not include other information that is necessary only for developers.
- Include this text in `README.md`: "Make a backup copy of your save files before you use mods. On Windows, the save files are in `C:\Users\<username>\Saved Games\Hades II`."

#### Installation instructions for players

If you include installation instructions in `README.md`, give players these steps:

1. [Install r2modman](https://thunderstore.io/c/hades-ii/p/ebkr/r2modman/) (use Manual Download, then run the setup executable).
2. Find this mod on the `Online` tab, or use `Install with Mod Manager` on the mod's Thunderstore page. All dependencies are installed automatically.
3. Start the game through the mod manager using `Start Modded`.

Do not tell players to get the mod from other sources.
Do not tell players to import the mod as a local package.
Use local package imports only for development tests.
