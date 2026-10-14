# Translations

MyFitnessPlan is available in **English** and **Polish**. Every piece of text the user sees comes from a translation file, so improving a translation, or adding a language, needs no knowledge of the code.

---

## Where the texts are

```
client/src/locales/
├── en.json   English (the reference)
└── pl.json   Polish
```

Both files have the same structure: sections by screen (`dashboard`, `plans`, `calendar`, `player`, `settings`, `profiles`, `backup`, `ai`…), each with keys and their text:

```json
"player": {
  "loop_heading": "Loop this video",
  "rest_skip": "Skip rest"
}
```

Some texts contain **placeholders** in double braces, which the app fills in. Keep them exactly as they are, in any order your language needs:

```json
"today_summary_other": "{{count}} videos · {{done}} done · {{left}} left"
```

**Plurals** use suffixes: `_one` and `_other` in English. Polish also uses `_few` and `_many`. Provide every form your language needs.

---

## Fixing or improving a translation

1. Find the text in `pl.json` (search for the words you see in the app).
2. Change it and keep the key, the placeholders and the JSON punctuation intact.
3. Check it in the app (`npm run dev`, see [Development Setup](Development-Setup)), especially that longer text still fits on a phone.
4. Open a pull request. See [Contributing](Contributing).

---

## Adding a text in a code change

Every new text needs a key in **both** `en.json` and `pl.json`. In a component it's used through `t('section.key')` from `react-i18next`, never as a plain string.

---

## Adding a new language

Happy to have more! It takes a translation file plus a few small code changes, so please [open an issue](https://github.com/Klodizaur/MyFitnessPlan/issues) first, then:

1. Copy `en.json` to `<code>.json` (for example `de.json`) and translate every value.
2. Register it in `client/src/i18n.ts`, next to `en` and `pl`.
3. Add it to the language switches. These currently toggle between English and Polish in three places: `client/src/pages/Settings.tsx` (Settings → Appearance), `client/src/components/AppShell.tsx` (the **EN/PL** button in the header) and `client/src/components/profiles/LanguageToggle.tsx` (the Welcome and "Who's training?" screens).
4. Check every screen in the new language: Dashboard, Library, Plans and the builder, Calendar, Player, Log, Settings, and on a phone.

The README also has a Polish version, `README.pl.md`. Translations of the wiki are welcome too.

---

**Related:** [Contributing](Contributing) · [Development Setup](Development-Setup)
