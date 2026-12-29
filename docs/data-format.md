# The Ponomar data format

This page is for people who correct or add to the Ponomar data: saints, feasts, readings, lives and fasting rules.
You do not need to be a programmer. The data is a collection of XML text files, and most corrections are a change to
one line in one file.

It describes what the [Ponomar API](https://github.com/typiconman/ponomar-api) reads today. The API supplies the
calendar on [ponomar.net](https://ponomar.net/) and on other sites. The older Java program in this repository reads the
same files, and a few parts that only it uses are listed [at the end](#not-used-by-the-api).

- [Which file do I change?](#which-file-do-i-change)
- [Languages: which file wins](#languages-which-file-wins)
- [Day files](#day-files)
- [Commemoration files](#commemoration-files)
- [Readings](#readings)
- [Liturgical commands](#liturgical-commands)
- [The fasting rules](#the-fasting-rules)
- [Suppressing and transferring the daily readings](#suppressing-and-transferring-the-daily-readings)
- [Text and spelling](#text-and-spelling)
- [Checking a change](#checking-a-change)

**All dates here are Julian (Old Style)**, in file names as well as in commands. December 25 is Nativity, and it
falls on January 7 of the civil calendar in the 20th and 21st centuries.

## Which file do I change?

All paths are inside `Ponomar/languages/`. `LANG` is a language folder, such as `en`, `cu/ru` or `zh/Hans`.

| I want to change | File |
|---|---|
| which saints are commemorated on a fixed date, or their order | `LANG/xml/MM/DD.xml`, for example `en/xml/12/06.xml` |
| what falls on a day of the Paschal cycle | `xml/triodion/NN.xml` or `xml/pentecostarion/NN.xml` |
| the name or life of a saint | `LANG/xml/lives/ID.xml` |
| the rank or readings of a commemoration | usually `xml/lives/ID.xml`, which all languages share |
| a fasting rule | `xml/Commands/Fasting.xml` |
| when daily readings are skipped or moved | `xml/Commands/DivineLiturgy.xml` (ask first, see below) |
| an icon | `LANG/icons/ID/0.jpg`, then `1.jpg` and so on; JPEG only, and `LANG` is `en`, `cu`, `el`, `fr` or `zh` |

`ID` is the number of the commemoration. To find it, open the saint's life on ponomar.net: it is the `id` in the
address, as in `lives.html?id=707`. The API gives it as `id` for every commemoration of a day.

## Languages: which file wins

Files that are the same for every language are in `xml/`. A language folder holds what is different there. Folders can
be nested: Russian is `cu/ru`, inside Church Slavonic (`cu`), and Simplified Chinese is `zh/Hans`, inside `zh`.
There are two ways of combining them, and it matters which one applies.

**One file replaces the others:** day files and `DivineLiturgy.xml`. Only the most specific file is read. For Russian
that is the first one that exists of `cu/ru/xml/…`, `cu/xml/…` and `xml/…`. A saint added to `en/xml/12/06.xml`
therefore appears only in English. To add the saint everywhere, change the day file of each language.

**All files are combined:** commemoration files and `Fasting.xml`. Every file that exists is read, from the general to
the specific: for Russian `xml/…`, then `cu/xml/…`, then `cu/ru/xml/…`. For names, ranks and dates, a later value
replaces an earlier one. **Readings add up**: if both the shared file and a language file have a reading, both are shown.
Keep readings in the shared file.

## Day files

A day file lists the commemorations of a day, in the order in which they are shown.

- **Fixed dates:** `MM/DD.xml`, month and day in two digits.
- **Before Pascha:** `triodion/NN.xml`, where `NN` is the number of days until Pascha, from 70 (Sunday of the Publican
  and the Pharisee) to 01 (Holy Saturday).
- **From Pascha on:** `pentecostarion/NN.xml`, where Pascha itself is `01`. Pentecost is `50`. The numbers continue
  until the Triodion begins again.

On any day, one file of the Paschal cycle and one of the fixed dates are read, in that order.

```xml
<DAY>
<SAINT SId="0" CId="9025" Tone="3"/>
<SAINT SId="779901,779902" CId="902501"/>
</DAY>
```

| Attribute | Meaning |
|---|---|
| `CId` | The number of the commemoration, and the name of its file in `lives/`. Required, digits only. |
| `SId` | The number of the saint, or several with commas. Someone commemorated twice a year has two `CId`s but one `SId`. A saint with one commemoration has the same number for both. The API does not use it. |
| `Tone` | The tone of the day, on days of the Paschal cycle: a number, or a formula with the [variables](#the-variables) below. `-1` means that there is none. A result of 0 counts as 8. |
| `Src` | The calendar a commemoration comes from: `el` or `G` Greek, `ru` or `R` Russian, `la` Roman. Without it, the API shows no tradition. `U` marks one for which no source has been found. |
| `Cmd` | When the commemoration applies: a [liturgical command](#liturgical-commands). |

A few `SId`s have a general meaning: `1` a feast of the Lord or of the Cross, `2` a feast of the Theotokos, `3` an icon
of the Theotokos, `5` a commemoration of no saint, such as a day of Lent. The daily files of the Paschal cycle mostly
have `0`. The numbers `4` and `6` to `9` are reserved.

## Commemoration files

```xml
<SAINT>
<NAME Nominative="Venerable Symeon the Stylite" Short="Symeon"/>
<INFO ReposeDate="459" ReposePlace="near Antioch in Syria"/>
<SERVICE Type="1"/>
<LIFE Copyright="The source of the text">
The Monk Symeon the Stylite was born …
</LIFE>
</SAINT>
```

**`<NAME>`**

| Attribute | Meaning |
|---|---|
| `Nominative` | The full name, as shown in the calendar. A commemoration without it is not listed, although its readings are. |
| `Genetive` | The name as a heading above a reading, if that needs a different form. (The attribute is spelled this way.) |
| `Short` | A short name, used above a reading if there is no `Genetive`. |

A name may contain `<sup>`, `<i>` and `<b>`, written as `&lt;sup&gt;th&lt;/sup&gt;`. No other markup. Put dates in
`<INFO>` where you can, not in the name.

**`<INFO>`**

| Attribute | Meaning |
|---|---|
| `ReposeDate` | `9-2-459` or `459`: month, day and year, or only what is known. A full date with a four-digit year, such as `9-14-1937`, appears as `1937-09-14`; anything else appears as written. |
| `ReposeYear`, `ReposeCentury` | Used if there is no `ReposeDate`, for example `4th century`. |
| `ReposePlace` | The place of repose. |
| `Year` | The year of an event that is not a repose. |

**`<SERVICE>`** has the rank in `Type`, and the [readings](#readings) inside.

| Rank | Meaning |
|---|---|
| `8` | feast of the Lord |
| `7` | feast of the Theotokos |
| `6` | great saint, such as Peter and Paul |
| `5` | vigil |
| `4` | polyeleos |
| `3` | doxology |
| `2` | six stichera |
| `1` | simple service |
| `0` | no service |
| `-1` | Alleluia or troparion possible |
| `-2` | double commemoration that can be separated |

Take care with ranks: they are more than a label. The highest rank of the day decides fasting relaxations and whether
the daily readings are moved, and it determines which icon is shown.

**`<LIFE>`** has the text of the life. State its source in `Copyright`, and a translator in `Translator`; both are shown
to readers. There can be more than one `<LIFE>`. Paragraphs are `<p>`, and `<h3>`, lists, `<i>`, `<b>` and `<sup>` also
work. A link must be written with `&lt;` and `&gt;`, and can lead to the Bible or to another life:

```
&lt;a href="bible=Jn#14:23"&gt;John 14:23&lt;/a&gt;
&lt;a href="comm=707"&gt;the Annunciation&lt;/a&gt;
```

## Readings

Readings are inside `<SERVICE>`, grouped by office:

```xml
<SAINT>
<SERVICE Type="4">
<VESPERS>
<SCRIPTURE Type="1" Reading="Isa_61:1-9"/>
<SCRIPTURE Type="2" Reading="Lev_26:3-12, 14-17, 19-20, 22, 33, 40-41"/>
<SCRIPTURE Type="3" Reading="Wisd_4:7-15"/>
</VESPERS>
<LITURGY>
<SCRIPTURE Type="apostol" Reading="I Tim_2:1-7" Pericope="282"/>
<SCRIPTURE Type="gospel" Reading="Lk_4:16-22a" Pericope="13"/>
</LITURGY>
</SERVICE>
</SAINT>
```

The offices are `PRIMES` (the First Hour; note the S), `TERCE`, `SEXTE`, `NONE`, `VESPERS`, `MATINS` and `LITURGY`.

| Attribute | Meaning |
|---|---|
| `Reading` | The passage: the book, an underscore, then chapter and verses. Several parts are separated by a comma and a space. A chapter is repeated only when it changes: `Ex_33:11-23, 34:4-6, 8`. A letter means part of a verse. |
| `Type` | At the Liturgy, `apostol` or `gospel`. Elsewhere, usually the number of the reading in order. |
| `Pericope` | The number of the pericope (зачало) in the Slavonic books, if there is one. |
| `EffWeek` | For a daily reading taken from another week, the number of that week. The API then names it after that week. |
| `Cmd` | When the reading applies: a [liturgical command](#liturgical-commands). |

Verses are numbered as in the Slavonic Bible. Books have these names:

- **Old Testament:** Gen, Ex, Lev, Num, Deut, Josh, Judg, Ruth, I Kings, II Kings, III Kings, IV Kings, I Paral, II Paral,
  I Esdra, Nehem, II Esdra, Tobit, Judith, Esther, Job, Psalm, Prov, Eccles, Song, Wisd, Sirach, Isa, Jerem, Lamen,
  Epistle, Baruch, Ezek, Dan, Hos, Joel, Amos, Obad, Jona, Mica, Nahum, Habak, Zeph, Hagg, Zech, Mal, I Macc, II Macc,
  III Macc, III Esdra
- **New Testament:** Mt, Mk, Lk, Jn, Acts, Jas, I Pet, II Pet, I Jn, II Jn, III Jn, Jude, Rom, I Cor, II Cor, Gal, Eph,
  Philip, Col, I Thess, II Thess, I Tim, II Tim, Tit, Philemon, Heb, Apoc
- **Composite:** readings put together from several places, as chapters of `Composite.text` in the folder of a Bible

`I Kings` to `IV Kings` are the four books of Kingdoms: I Kings is 1 Samuel. `Philip` is Philippians, and `Philemon` is
Philemon.

## Liturgical commands

Many things in the calendar are conditional. The Royal Hours of Nativity move to Friday when December 24 falls on a
weekend, and the readings of a week depend on the date of Pascha. Such conditions are written in the attribute `Cmd`.
**If the condition is true, the line applies. If it is false, the line is skipped.** Without a `Cmd`, a line always
applies.

```xml
<SAINT SId="09014" CId="090141" Cmd="dow == 5"/>
```

This line is in `01/03.xml` and `01/04.xml`. It says that the Royal Hours of Theophany are read on that day only if it
is a Friday.

### The variables

| Variable | Meaning |
|---|---|
| `dow` | Day of the week: 0 Sunday, 1 Monday, 2 Tuesday, 3 Wednesday, 4 Thursday, 5 Friday, 6 Saturday |
| `doy` | Day of the year, where January 1 is **0** |
| `nday` | Days since Pascha **of the same calendar year**: 0 on Pascha, negative before it |
| `ndayP` | Days since Pascha of the previous year; always positive |
| `ndayF` | Days since Pascha of the next year; always negative |
| `Year` | The year |
| `dRank` | The highest rank of the day. **Only** on a `<SCRIPTURE>`, in `Fasting.xml` and in the `Value` of `DivineLiturgy.xml` |

`doy` is the same in every year. To calculate it, add the day of the month to this number and subtract 1:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 31 | 59 | 90 | 120 | 151 | 181 | 212 | 243 | 273 | 304 | 334 |

March 25 is 59 + 25 − 1 = 83, and December 25 is 358. A leap year changes nothing after February, because February 29
has the special number **366**. A condition such as `doy >= 300` is therefore true on February 29 too.

Some values of `nday`:

| Day | `nday` | File |
|---|---|---|
| Sunday of the Publican and the Pharisee | −70 | `triodion/70.xml` |
| Memorial Saturday before Meatfare | −57 | `triodion/57.xml` |
| Cheesefare Sunday | −49 | `triodion/49.xml` |
| Clean Monday | −48 | `triodion/48.xml` |
| Palm Sunday | −7 | `triodion/07.xml` |
| Pascha | 0 | `pentecostarion/01.xml` |
| Ascension | 39 | `pentecostarion/40.xml` |
| Trinity Saturday | 48 | `pentecostarion/49.xml` |
| Pentecost | 49 | `pentecostarion/50.xml` |
| All Saints | 56 | `pentecostarion/57.xml` |

Mind the difference after Pascha: in `nday` Pascha is 0, but its file is `01`.

On January 1, `nday` jumps from between 250 and 284 to about −100, because it now refers to the Pascha of the new year. For winter
days that are counted from the previous Pascha, use `nday` until December 31 and `ndayP` from January 1.

### Writing a condition

| Write | Meaning |
|---|---|
| `==`, `!=` | is, is not. Always two equals signs: a single `=` does not compare |
| `&lt;`, `&lt;=`, `&gt;`, `&gt;=` | less than, at most, more than, at least |
| `&amp;&amp;` | and |
| <code>&#124;&#124;</code> | or |
| `!( … )` | not |
| `+`, `-`, `*`, `/`, `%` | arithmetic; `%` is the remainder of a division |

XML does not allow a plain `<` or `&` in an attribute, so they are written `&lt;` and `&amp;`. "And" binds more tightly
than "or". When you use both, add parentheses.

| Condition | True on |
|---|---|
| `dow == 0 \|\| dow == 6` | Saturdays and Sundays |
| `dow != 0 &amp;&amp; dow != 6` | weekdays |
| `doy == 83` | March 25 |
| `doy &gt;= 287 &amp;&amp; doy &lt;= 294` | October 15 to 22 |
| `nday &gt;= -48 &amp;&amp; nday &lt;= -9` | Clean Monday to Friday of the sixth week of Lent |
| `Year % 4 == 0` | the whole of a leap year |
| `dRank &lt; 7` | days without a great feast |

### Where a command can be used

- **`<SAINT>` in a day file:** whether there is such a commemoration on that day.
- **`<NAME>`:** a name that depends on the day. If several apply, the last one wins, so put the general name first and the
  special ones after it.
- **`<SCRIPTURE>`:** a single reading.
- **An office** (`<VESPERS>`, `<LITURGY>` and so on): the office with all its readings.
- **`<SERVICE>`:** only the rank. **Readings inside it are shown even when the condition is false.** Repeat the condition on
  the offices or readings.
- **`<PERIOD>` and `<RULE>`:** see [the fasting rules](#the-fasting-rules).

For example, the Synaxis of the Archangel Gabriel is on March 26 and July 13, but has its own readings only in July:

```xml
<SERVICE Type="2">
<LITURGY Cmd="doy == 193">
<SCRIPTURE Type="apostol" Reading="Heb_2:2-10" Pericope="305"/>
<SCRIPTURE Type="gospel" Reading="Lk_10:16-21" Pericope="51"/>
</LITURGY>
</SERVICE>
```

The Gospel of a Sunday at Matins has the condition `dRank &lt; 7`. On a feast of the Lord or of the Theotokos it is
omitted, and only the Gospel of the feast is read:

```xml
<SCRIPTURE Type="matins" Reading="Jn_21:15-25" Pericope="67" Cmd="dRank &lt; 7"/>
```

This works only if the feast has its rank. Put the rank of a great feast in the shared file, so that it is the same in
every language.

### Common mistakes

There is no error message for a faulty condition. If it cannot be understood, it counts as false, and the line silently
disappears from the calendar.

- **`dow != 0 || dow != 6` is always true**, since no day is both Sunday and Saturday. "Neither Sunday nor Saturday" is
  `dow != 0 &amp;&amp; dow != 6`.
- **`dow = 5`** does not ask whether it is Friday; it is always true. Write `dow == 5`.
- **Being off by one:** January 1 is `doy` 0, and Pascha is `nday` 0 but file `01`.
- **`dRank` in a day file, or on a name, an office or a `<SERVICE>`,** has no value yet, because the ranks of the day are
  still being read. It counts as 0, so `dRank &lt; 7` is always true there. Put it on each `<SCRIPTURE>` instead.
- **Two conditions that overlap** on a `<SCRIPTURE>` show the same reading twice.

## The fasting rules

`xml/Commands/Fasting.xml` divides the year into periods, with rules inside each:

```xml
<PERIOD Cmd="nday &gt;= -8 &amp;&amp; nday &lt;= -1">
	<RULE Case="0000001" Cmd="dow == 1 || dow == 2 || dow == 3"/>
	<RULE Case="0000111" Cmd="(dow == 1 || dow == 2 || dow == 3) &amp;&amp; dRank &gt;= 6"/>
</PERIOD>
```

**The last rule that applies wins.** The general rule comes first and the exceptions follow. Here the first three days of
Holy Week are xerophagy, but if Annunciation falls on one of them, wine and oil are allowed.

| `Case` | Meaning |
|---|---|
| `0000000` | no food |
| `0000001` | xerophagy (dry food) |
| `0000010` | wine |
| `0000011` | food without oil |
| `0000111` | wine and oil |
| `0001111` | caviar |
| `0011111` | fish, wine and oil |
| `0111111` | everything except meat |
| `1111111` | no fast |

Say in a comment which chapter or page of the Typicon a rule follows, as the existing rules do.

## Suppressing and transferring the daily readings

Each day of the Paschal cycle has its own epistle and gospel. When a great feast falls on it, they are left out or read on a
neighboring day. `xml/Commands/DivineLiturgy.xml` says when. Its rules have the condition in `Value`:

| `Name` | When `Value` is true |
|---|---|
| `Transfer` | The rules below are used at all. This is false from the Monday before Cheesefare Sunday to the Tuesday after Pentecost, when the daily readings stay in place. |
| `Suppress` | The daily readings are left out. |
| `Class3Transfers` | The daily readings are moved to another day. |
| `TransferRulesB` | This day can take the readings of the **next** day. |
| `TransferRulesF` | This day can take the readings of the **previous** day. |

For example, a feast with a vigil on a Wednesday makes `Class3Transfers` true for Wednesday, and Tuesday takes its
readings by `TransferRulesB`. If the feast is on a Monday, Sunday cannot take them, so Tuesday does, by
`TransferRulesF`.

The attribute `Cmd` in this file can contain only `GS`: `GS == 1` stands for the lectionary with the Lucan jump, the only
one still supported. Rules with `GS == 0` are never used.

**Please ask before changing this file.** One rule affects thousands of days. The API repository has a test,
`xt/lucan-jump.t`, that compares the readings over all 532 years of the Paschal cycle.

## Text and spelling

- **Unicode, in UTF-8.** Convert text from older encodings and fonts. A byte order mark at the start of a file does no harm,
  but do not add one.
- **Composed characters (NFC):** `й` is one character, not `и` with a breve. Type characters directly, not as `&#x0439;`.
- **Not allowed:** the letters U+0478 and U+0479 (digraph Uk) and U+2DF5 (combining Es-Te; use U+2DED U+2DEE), the line
  and paragraph separators U+2028 and U+2029, and characters that control text direction.
- In attributes, write `&amp;` for `&`, `&lt;` for `<`, and `&quot;` for a straight double quotation mark.

**Names of saints in English:**

1. A person with an established English name keeps it: the Apostle Peter, Ivan the Terrible, Patriarch Tikhon.
2. If the name itself has a usual English form, use that: Peter of Krutitsa, not Pyotr.
3. Otherwise go back to the origin of the name and transliterate from there. Савва is the Greek Σάββας, so Sabbas of
   Zvenigorod; Тихон is Τύχων, so Tychon of Zadonsk. Борис и Глеб are Slavic, so Boris and Gleb.
4. Biblical names follow the Septuagint (Elias, Sophonias), unless the English form is well established (Abraham, Jacob,
   Joshua).

## Checking a change

1. **Is it valid XML?** Open the file in a web browser: it shows an error if a tag is not closed or a `&` is not escaped.
   A broken file makes every day that uses it fail, so do not skip this step.
2. **Does it look right?** If you run [your own copy of the API](https://github.com/typiconman/ponomar-api#run-it), it
   shows changes without a restart. Add `?calendar=julian` to give the date in the Old Style:
   `http://127.0.0.1:8090/v1/day/2026-12-06?calendar=julian`
3. **Does a condition work in other years?** Check a day on which it should be true and one on which it should not.

Then send a pull request, or [write to us](https://ponomar.net/mailme.html). Please name your source, such as the page
of the Typicon or the calendar.

## Not used by the API

These are in the files, but have no effect on ponomar.net or the API: the hymns (`TROPARION`, `KONTAKION`,
`PROKEIMENON`, `IDIOMEL` and others) and `REF`; `Tie`, `Push` and `Alleluia` of `<SERVICE>`; `Note` of
`<SCRIPTURE>`; `ShortF`; `Id` of `<LIFE>`; and the folders `Services`, `Commemorations` and `float`. The Java program
uses some of them. The files in `Ponomar/xsd` are old and do not describe everything on this page.

---

Based on the Ponomar data manual of 2010 and 2015 by Aleksandr Andreev and Yuri Shardt.
