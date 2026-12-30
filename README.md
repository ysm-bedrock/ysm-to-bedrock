# YSM to Bedrock Converter

YSM to Bedrock Converter is a web tool that takes a [Yes Steve Model](https://modrinth.com/mod/yes-steve-model) (YSM) model and turns it into a resource pack you can use in Minecraft Bedrock Edition. **The tool is completely free to use, and everything runs on your own device.**

**Note: This repository is only used for issue tracking. YSM to Bedrock Converter is closed source, so no source code lives here and pull requests are not accepted.**

## Why does it exist?

Yes Steve Model is a mod for Minecraft Java Edition that lets players use custom player models with their own animations. Bedrock Edition can't run Java mods, so those models can't be used there directly. This tool exists to bring them to Bedrock players by converting them into a normal Bedrock resource pack, with no mods needed.

## Privacy

Everything is processed locally on your own device. Your models and files are never uploaded to a server, and no personal data is collected.

## Models, licenses and responsibility

- **Open models only.** The converter only accepts open `.zip` YSM projects. Encrypted `.ysm` files are no longer accepted, to protect the paid work of YSM creators. Models marked **All Rights Reserved** are refused too: please don't ask for an exception, ask the author instead.
- **The models belong to their authors.** This tool only converts the format, like a translation layer. It is not affiliated with any model author. When you share a converted model, credit its author, not this tool.
- **You are responsible for what you convert and share.** Before you convert a model, make sure you have the right to use it and that you follow its license. Even an open `.zip` can be misused, since anyone can edit its license, and no tool that runs in a browser can stop that. Whoever converts and shares a model is responsible for it.

## About model protection

This tool does not crack models, and it cannot protect them either. Cracking is something people do: the converter is closed source and only converts open projects, but no tool that runs in a browser can fully stop misuse.

Any model that is shared or sold ends up on players' devices. Encryption only slows cracking down, it cannot stop it, and many cracking tools already exist that I have no way to stop.

Once a model is cracked, it is already open and out of anyone's control, this tool included, before anyone converts it to Bedrock. **Converting the format is not what leaks a model: whoever cracks and shares it is responsible for it.**

## Known Issues

1. **Not compatible with Actions & Stuff**: _Converted packs don't work together with the Actions & Stuff add-on._
2. **No multiplayer model support**: _The output is a resource pack, and resource packs are only processed on the client side, so your model can't be synced to other players in multiplayer._

Please don't open new issues for these; they are known limitations.

## Reporting Issues

- 🐛 **Bug reports**: something doesn't convert correctly, the tool errors out, or the output pack doesn't work in Bedrock.
- 💡 **Feature requests**: ideas or improvements for the converter.
- ❓ **Questions** about using the tool.

👉 [Open a new issue](https://github.com/AsakiYuki/ysm-to-bedrock-converter/issues/new). Before you do, please [search existing issues](https://github.com/AsakiYuki/ysm-to-bedrock-converter/issues?q=is%3Aissue) to avoid duplicates.

When reporting a bug, please include:

- Your Minecraft Bedrock version and platform (Windows, Android, iOS, console…)
- The model you tried to convert (or a link to it), if you can share it
- What you expected to happen and what actually happened
- Screenshots or error messages, if any

## FAQ

**1. Is YSM to Bedrock Converter free?**

Yes. The website is completely free to use. You don't need to pay for anything to convert your models.

**2. Is YSM to Bedrock Converter open source?**

No. The source code is kept in a private repository and is not publicly available.

**3. Are my models uploaded anywhere?**

No. The conversion runs entirely on your device, so your files never leave it. No data about you or your models is collected.

**4. Can I convert an encrypted `.ysm` file?**

No. Only open `.zip` projects are accepted (see [Models, licenses and responsibility](#models-licenses-and-responsibility)). Ask the model's author for an open version.

**5. My model was leaked. Was it this converter?**

No. The converter doesn't accept encrypted models, and a model can only reach it after someone has already cracked it or shared it openly. See [About model protection](#about-model-protection).

**6. Can I send a pull request?**

No. This repository only contains this README, so pull requests are not accepted. Please open an issue instead.

**7. Does it work with Actions & Stuff?**

(See Known Issues above)

**8. Will other players see my model in multiplayer?**

(See Known Issues above)

## License

YSM to Bedrock Converter is closed source. The source code is not publicly available.

## Acknowledgements

Thanks to the creators of [Yes Steve Model](https://modrinth.com/mod/yes-steve-model) for the mod and model format this tool works with.
