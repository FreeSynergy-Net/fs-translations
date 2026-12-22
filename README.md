# FreeSynergy Translations - data package

fs-translations is a **data package**: it holds no program code. The shown texts live in the module `translation` (repo `fs-module-translation`): one record per named text with every language inside. This package only describes the window over them: the manager of texts.

- `scaffold.toml` - the blueprint: program `translations`, capability `translations`, module `translation`, type `ShownText`, one frontend.
- `forms/` - L-F1: the texts by name and one text as a record with its languages (read only today).
- `texts/` - words (en, de) as text objects.
- Opens as `fs-translations`. Missing and outdated texts, import and export, and the choice in a conflict (`translation.choose`) come with the module's next parts.

Working version, only lightly tested, may change. Part of [FreeSynergy](https://github.com/FreeSynergy-Net).

Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).
