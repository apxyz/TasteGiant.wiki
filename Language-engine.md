# Language engine

**Language engine** is a part of construction of "TasteGiant" game.

### How does it works?

There are many lines in a _languages.tgg_ that contains ID of entity and different translations, e.g. `1 / Giant / Гигант / 巨人`. Last, third field is customisable field for non-included languages.

### How does it economize memory?

In dependence of selected language(English, Russian, Customisable) there will be different regular expressions, that will read only required field. For example, if you will choose second language, at beginning of every scene it will read ID's and only second field, ignoring first and third.

