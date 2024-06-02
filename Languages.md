## Description
As of "Last Death Location" version 2.0, languages other than **English** are no longer natively supported. To use another language, you can create a custom resource pack that utilizes translation keys.

## Translation Keys
The identifier for every translation key in "Last Death Location" starts with `ldl`. A template of all translation keys can be found [here](https://github.com/fixyldev/LastDeathLocation/blob/main/assets/lang/template_2.0.json).

## Custom Resource Pack
To build a custom resource pack, you first need a folder or zip archive. In the root directory, place your [`pack.mcmeta`](https://minecraft.wiki/w/Resource_pack#Contents) file. Create a subfolder sequence called `assets/minecraft/lang`. In there, place a file named `<lang>.json`, replacing `<lang>` with the in-game [locale code](https://minecraft.wiki/w/Language#Languages) of your language. Copy the template into the `.json` file and start editing the language to your liking. Once done, place your folder or zip archive into the resource packs folder of Minecraft Java Edition. Note that only players using this custom resource pack will be able to take advantage of this language.
