# YSM to Bedrock Converter

**No mod. No PC. Works with Actions & Stuff.**

YSM to Bedrock Converter is a free web tool that turns a [Yes Steve Model](https://modrinth.com/mod/yes-steve-model) (YSM) into a pack for Minecraft Bedrock Edition: the model, its textures and its animations, with no mod needed. It runs in your browser, on a computer or a phone, and your models stay on your device.

👉 **Use it here: [asakiyuki.com/ysm-converter](https://www.asakiyuki.com/ysm-converter)** ([Tiếng Việt](https://www.asakiyuki.com/vi/ysm-converter))

> [!NOTE]
> This repository is only used for issue tracking. The converter is closed source, so no source code lives here and pull requests are not accepted.

> [!WARNING]
> Everything is still in testing: packs for one player, multiplayer add-ons, NPCs, totems, and playing next to Actions & Stuff. Some of it may look wrong or not work, so make a copy of your world before you add a pack, and [tell me what goes wrong](#reporting-issues).

## Features

- **Open `.zip` YSM projects in, Bedrock packs out.** You get a `.mcpack` (resource pack), or a `.mcaddon` (resource pack and behavior pack in one file) when the pack needs one.
- **Model, textures and animations.** The model, all its textures, the first-person arms, held items and the main animations: standing, walking, running, sneaking, jumping, swimming, flying, climbing, gliding, riding, sleeping, swinging and using items, with the poses made for a single item. Anything a model lacks comes from YSM's own animations.
- **Emotes and model menus in game.** The model's own menus (size, glasses, hats...) and its emotes move to the pack settings in game. Pick an emote there, then use any emote of the game to play it, or search your inventory for "emote". Dyes, crafting materials like feathers or paper, pottery sherds and candles each say which emote they play: hold one, or keep it in hotbar slot 9, and use any emote.
- **Extras from the model.** Its sounds, arrow, trident, fishing bobber, boat and minecart come along too.
- **Works with Actions & Stuff.** Your model keeps its own animations, and the 3D items of Actions & Stuff sit in its hands, in first person too. See [Actions & Stuff](#actions--stuff).
- **Multiplayer.** Turn on **Multiplayer: everyone chooses their own model** to get an add-on where every player chooses a model and everyone sees it.
- **NPCs (beta).** Any model can be an NPC: a character with a spawn egg, its own menu, moods, gifts, emotes and commands. It follows its friends and does not spawn by itself in nature.
- **Several models in one pack.** One pack holds up to 10 models, for you and for NPCs.
- **Translate Chinese to English.** Emote names, menus and names can be translated for you (see [Privacy](#privacy)).
- **Recent models.** The last models you converted stay in your browser, so you can open them again. You can clear them there.

Want a 3D totem of your model? Try the [YSM Totem Generator](https://www.asakiyuki.com/ysm-totem) on the same site.

## How to use it

1. Open the [converter](https://www.asakiyuki.com/ysm-converter), press **Add models** and choose your Yes Steve Model files, as open `.zip` projects.
2. If the menus and emote names are in Chinese, turn on **Translate Chinese to English**.
3. Under **Who wears it**, choose who gets each model: you, or an **NPC** with a name, a behavior and lines that you choose.
4. Pick the texture the model starts with, read its license, then tick **I have the right to use this model and will follow its license**.
5. Press **Download .mcpack**. With an NPC it says **Download .mcaddon**: a resource pack and a behavior pack in one file.
6. Import the file:
   - **Windows:** double-click it.
   - **Android:** open it from your downloads or a file manager and pick Minecraft.
   - **iPhone / iPad:** tap and hold it in the Files app, choose Share, then Minecraft.
7. Turn it on under **Settings > Global Resources**. A `.mcaddon` is turned on in the world's settings instead, under Resource Packs and Behavior Packs.

### Supported platforms

| Platform | Supported |
| --- | --- |
| Windows | ✅ |
| Android | ✅ |
| iPhone / iPad | ✅ |
| Consoles | ❌ Consoles have no way to import a pack file |
| Java Edition | ❌ On Java, use the Yes Steve Model mod itself |

The packs are made for an up-to-date Minecraft Bedrock.

## Actions & Stuff

Converted packs work next to Actions & Stuff, for the most part:

- Put the YSM pack **above** Actions & Stuff in the pack list. Below it, the face of your own skin can show through the model.
- This is still being tested, and a new version of Actions & Stuff can put items a little out of place.
- If you converted your model a while ago, convert it again to get this.

## What is left out

- Other vehicles and custom functions are not converted.
- Particles look like the closest ones of Bedrock.
- Your armor, elytra and cape are hidden, because they are cut for the vanilla body.
- Flying starts with a moment of the jump animation: Bedrock does not tell packs about it, so the pack works it out from how you move.
- The boat stands still, because the game does not animate boats.
- A long song keeps playing when the emote is over.
- Arrows and vehicles change for everyone, mobs included.
- Without Multiplayer, a `.mcpack` only changes how you look on your own screen. Other players keep their skins and armor.

## Privacy

Models are converted on your own device and are never uploaded to a server. The only exception is **Translate Chinese to English**: when you turn it on, your browser sends the model's labels (emotes, menus and names) to MyMemory, an online translation service.

## Models, licenses and responsibility

- **Open models only.** The converter only accepts open `.zip` YSM projects. Encrypted `.ysm` files are refused, even when renamed to `.zip`, to protect the paid work of YSM creators. The converter does not decrypt models.
- **All Rights Reserved models are refused.** I don't want to get into trouble over somebody else's work, so please don't ask for an exception. Ask the author for a version with an open license instead.
- **The models belong to their authors.** This tool only converts the format, like a translation layer, and is not affiliated with any model author. When you share a converted model, credit its author, not this tool.
- **You are responsible for what you convert and share.** Before you download a pack, confirm that you have the right to use the model and that you follow its license.

If you are a model author and have a concern, please [open an issue](https://github.com/ysm-bedrock/ysm-to-bedrock/issues/new).

## When a model fails

- **Refused for its license:** All Rights Reserved models are never converted. Ask the author for a version with an open license.
- **"Encrypted .ysm model":** ask the author for the open `.zip` project.
- **Warnings on the model's card:** they list what Bedrock cannot do, like particles. "No main animations found" means the model will stand still.
- **Nothing changes in game:** check that the pack is active and near the top of the list. Every download is a new pack, so remove older copies.
- **Translation stops:** MyMemory translates a limited amount of text per day, and ad or DNS blockers can stop it.

## Reporting issues

- 🐛 **Bug reports:** a model doesn't convert correctly, the tool errors out, or the pack looks wrong in game.
- 💡 **Feature requests:** ideas or improvements for the converter.
- ❓ **Questions** about using the tool.

👉 [Open a new issue](https://github.com/ysm-bedrock/ysm-to-bedrock/issues/new). Before you do, please [search existing issues](https://github.com/ysm-bedrock/ysm-to-bedrock/issues?q=is%3Aissue) to avoid duplicates.

When reporting a bug, please include:

- Your Minecraft Bedrock version and platform (Windows, Android, iPhone or iPad)
- The name of the model (or a link to it), if you can share it
- Whether you used Multiplayer, an NPC or Actions & Stuff
- What you expected to happen and what actually happened
- Screenshots or error messages, if any

## FAQ

**Is it free?**

Yes. The converter is completely free to use.

**Can I convert a `.ysm` file?**

No. Only open `.zip` projects are accepted. Ask the model's author for an open version.

**Where can I find YSM models?**

Many are shared in the [YSM community Discord](https://discord.gg/ysm-team).

**Does it work on Minecraft PE (Android or iOS)?**

Yes. The pack works in Bedrock on Android, iPhone, iPad and Windows, and the converter runs in a phone browser too.

**Can other players see my model?**

Not with a `.mcpack`: it only changes your own screen. Turn on **Multiplayer** to get an add-on where every player chooses a model and everyone sees it. An NPC's packs belong to the world too, so everyone who plays there gets them.

**Does it work with Actions & Stuff?**

Yes, for the most part. See [Actions & Stuff](#actions--stuff).

**Can I make a YSM model an NPC?**

Yes, as a beta feature: pick **NPC** under **Who wears it**.

**Is my model uploaded anywhere?**

No. See [Privacy](#privacy).

**Does it work on Java Edition?**

No. On Java, use the Yes Steve Model mod itself.

**Is it open source? Can I send a pull request?**

No. The source code is kept in a private repository, and this repository only holds this README, so pull requests are not accepted. Please open an issue instead.

## License

YSM to Bedrock Converter is closed source. The source code is not publicly available.

## Acknowledgements

Thanks to the creators of [Yes Steve Model](https://modrinth.com/mod/yes-steve-model) for the mod and model format this tool works with.
