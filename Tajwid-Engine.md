# Tajwid Engine

Arabic is coloured wherever a rule changes how a letter is pronounced, in both
reading modes. English is never coloured.
[`tajwid.dart`](https://github.com/mazhar266/Quran-Reader/blob/master/lib/src/tajwid/tajwid.dart)
holds the rule engine as pure Dart (no Flutter imports, so it tests without a
binding), and `tajwid_style.dart` turns its matches into spans; the settings
page carries a legend of the colours.

Detected: ghunnah, idgham with and without ghunnah, iqlab, ikhfa, idgham and
ikhfa shafawi, qalqalah, and madd. Anything that cannot be decided from the
written form is left uncoloured rather than guessed at — izhar is simply the
absence of a colour, and the two-, four- and six-count madd lengths are not
separated because the text does not distinguish them.

## Character inventory

The engine is driven by the character inventory the bundled Tanzil text
actually uses, which is not the textbook one:

- Sukun is U+0652. An older revision of the dataset used U+06E1 instead, and
  both are still accepted.
- A letter carrying U+06DF (small high rounded zero) is written but not
  pronounced, so no rule fires on it.
- A noon before idgham or ikhfa is often written **bare**, with no sukun at
  all, so "sakin" means "carries no vowel" rather than "carries a sukun".
- Iqlab is written explicitly as U+06E2 or U+06ED, so it is read off the text
  instead of inferred from a following beh.
- Madd is always a combining U+0653; the precomposed U+0622 never appears.

## The word-boundary rule

Idgham is only applied across a word boundary. A noon followed by yeh or waw
inside one word is izhar mutlaq, and colouring it as idgham is the mistake a
boundary-blind rule makes — `test/tajwid_test.dart` pins that case along with
the rest.
