# Chocos Tutorial & Hint Dialog Catalog

> Extracted verbatim (CP437 → UTF-8) from `START.EXE` `Data6:0x0304..0x5d82` (284 fixed 81-byte Pascal string lines, terminated by `'ENDE'` at `Data6:0x5ce0`).
> Back to [07-ui-menus-and-overworld.md](07-UI-Menus-and-Overworld#chocos-dialog-system) | [Index](Home)

## Lookup Formula

When the player jumps and hits tile `0x69` (`?`) from below (`FUN_1010_88a2`), the engine reads bit 9 (`0x0200`) of the 5 horizontal map tiles `(tx..tx+4, ty)` as a 5-bit MSB-first trigger ID `trigger_id` (`1..31`). `FUN_1000_1be7` searches `Data6:0x0304` for:

```text
tag = "@" + str(level_id * 32 + trigger_id - 1)
```

A standalone `'@'` line inside a dialog acts as a paragraph/page delimiter.

Total dialogs in binary: **63**.

## Level 0: Anleitungslevel

### `@0` — Trigger ID `1` (`Data6:0x0304`)

> hallo, ich bin chocos. ich werde dir jetzt mal einige dinge im kelloggsland erklären. deine aufgabe im spiel ist es, die freunde von tony zu finden. die ameisen und die reptilien haben Toucan Sam und coco gefangengenommen. du mußt sie suchen und befreien. wenn du im spiel ein fragezeichen findest, kann ich dir im spiel weiterhelfen. die steuerung wurde dir ja anfangs erklärt. deine wichtigste fähigkeit ist das springen. wenn du springst, kannst du im spiel alle möglichen hindernisse überwinden. wenn du anlauf nimmst, kannst du sogar etwas weiter springen! tony kann übrigens am weitesten springen, wenn er rennt. versuch doch einfach mal über die blume da rechts zu springen. wir sprechen uns gleich wieder. berühre bitte das nächste fragezeichen.

### `@1` — Trigger ID `2` (`Data6:0x0772`)

> im gesamten spiel gibt es unsere guten kelloggs frühstücks- produkte. wenn du viele davon einsammelst, bekommst du eine extra chance unsere freunde zu befreien! Versuche im weiteren verlauf des spiels so viele wie möglich zu finden!

### `@2` — Trigger ID `3` (`Data6:0x0958`)

> in den kelloggs- produkten sind sechs verschiedene vitamine. wenn du alle in einem spielabschnitt findest, bekommst du einen bonus!

### `@3` — Trigger ID `4` (`Data6:0x0a9c`)

> im spiel gibt es viele türen. sie führen dich meistens an andere orte, einige sogar zu versteckten spielabschnitten! manchmal ist die tür verschlossen. dann brauchst du einen schlüssel. es gibt rote, grüne und blaue schlüssel. sie passen jeweils nur in die gleichfarbigen schlösser. es soll angeblich auch einen masterschlüssel geben, welcher dir alle türen öffnen kann... benutze nun den grünen schlüssel und öffne die nächste tür, indem du den zweiten joystickknopf oder die alt-taste drückst.

### `@4` — Trigger ID `5` (`Data6:0x0d75`)

> vorsicht! es gibt steine, die sich, wenn du auf sie trittst, auflösen. dann verlierst du den boden unter den füßen und fällst. versuch es einfach mal. jetzt ist es noch nicht gefährlich.

### `@5` — Trigger ID `6` (`Data6:0x0f0a`)

> du bist übrigens nicht alleine auf deinem abenteuer. smacks wird dich begleiten. wenn du unsere freunde coco und Toucan Sam befreit hast, werden auch sie dir helfen. achte einfach auf die türen, wie die rechts von dir. wenn du sie öffnest, kannst du mit smacks oder später mit den anderen spielen. nur smacks kann unter wasser tauchen. coco kann  klettern und Toucan Sam sogar fliegen! geh jetzt durch die tür, wechsle zu smacks und springe ins wasser. tauchen ist ganz einfach. ach übrigens: im wasser schnorcheln ameisen, die dir deine kelloggs klauen wollen! du kannst mit smacks unter wasser luftblasen machen und die ameisen darin gefangen nehmen.

### `@6` — Trigger ID `7` (`Data6:0x1285`)

> nun, bist du nass geworden? du kannst jetzt wieder zu tony wechseln, du kannst aber auch mit smacks weiterspielen.

### `@7` — Trigger ID `8` (`Data6:0x13c9`)

> es gibt auch plattformen, die wie aufzüge funktionieren. sie bewegen sich in alle möglichen richtungen. probier sie gleich mal aus und versuche nach oben getragen zu werden!

### `@8` — Trigger ID `9` (`Data6:0x155e`)

> rechts siehst du spitzen, die dir wehtun können. versuche sie auf keinen fall zu berühren! zum glück gibt es da eine plattform, die dich sicher über die spitzen trägt!

### `@9` — Trigger ID `10` (`Data6:0x16f3`)

> puh, geschafft, nun einfach den aufzug zum nächsten abschnitt nehmen.

### `@10` — Trigger ID `11` (`Data6:0x17e6`)

> die luft ist gut hier oben, was? gleich wirst du ein loch im boden sehen. keine angst, du kannst da nicht runterfallen. es tauchen nämlich, wie aus dem nichts, steine auf! es gibt im spiel immer wieder steine, die du erst entdecken musst. teilweise führen sie dich in abschnitte, wo du tolle dinge erleben kannst!

### `@11` — Trigger ID `12` (`Data6:0x1a1d`)

> hmm, die treppe hat spaß gemacht, nicht wahr? hast du die kleinen weißen wolken gesehen? du kannst draufspringen, doch vorsicht: sie lösen sich auf! also schnell weiterspringen!

### `@12` — Trigger ID `13` (`Data6:0x1bb2`)

> siehst du die münze? wenn du draufspringst, zerbricht sie in viele kleine flakes, die du dann alle einsammeln kannst. aber konzentrier dich, jetzt wird es nämlich ernst: die ameisen kommen! sie mögen unsere kelloggs furchtbar gerne und wollen sie alle klauen! du darfst die ameisen nicht berühren! du kannst sie aber aus dem spiel werfen, indem du von oben auf sie draufspringst! gleich kommen zwei davon, versuch es einfach mal. es braucht ein wenig übung, aber es ist noch kein meister vom himmel gefallen.

### `@13` — Trigger ID `14` (`Data6:0x1e8b`)

> wow, was für ein riesen-flake, das du da gerade eingesammelt hast. es gibt dir mehr energie. wieviel energie du besitzt, kannst du an der zahl der herzchen unten am spielfeld ablesen. oh, noch zwei ameisen. diesmal zwei andere: die eine bewirft dich mit eicheln, die andere fliegt über dir. den eicheln kannst du mit etwas übung ausweichen, aber wie kommst du an die flug-ameise ran? siehst du die grosse gelbe blume? du kannst sie als trampolin benutzen! auf ihr kannst du viel höher springen als die flug-ameise fliegt!

### `@14` — Trigger ID `15` (`Data6:0x21b5`)

> tja, das meiste, was dich im kelloggsland erwartet, hast du nun kennengelernt! nun nochmals zurück zu tony: wie du vielleicht gemerkt hast, kann tony schnell rennen und weiter springen, wenn du während des laufens den knopf drückst! jetzt lauern keine weiteren gefahren auf dich, du kannst üben, wie tony rennt und springt. ganz hinten ist der ausgang, der dich zurück bringt. starte nun dein abenteuer und befreie deine freunde! wir sehen uns bei deiner reise durchs kelloggsland gleich wieder.

### `@15` — Trigger ID `16` (`Data6:0x248e`)

> diese tür ist der ausgang. du mußt ihn in jedem abschnitt finden, um in den nächsten zu gelangen.

## Level 1: Naturlevel 1

### `@32` — Trigger ID `1` (`Data6:0x25d2`)

> willkommen im ersten abschnitt. jetzt wirds ernst. wenn du die anleitung noch nicht gespielt hast, solltest du mal einen blick reinwerfen. dort werden dir die spielelemente erklärt.

### `@33` — Trigger ID `2` (`Data6:0x2767`)

> gleich kommt eine tür, die kannst du mit dem zweiten joystickknopf oder der alt-taste öffnen.

### `@34` — Trigger ID `3` (`Data6:0x28ab`)

> du mußt nicht unbedingt durch eine dieser türen gehen, der ausgang ist weiter rechts. aber wer weiß, was sich dahinter verbirgt?

### `@35` — Trigger ID `4` (`Data6:0x29ef`)

> wenn du jetzt nach unten springst, warten bereits zwei ameisen, die es auf deine flakes abgesehen haben. neben dir siehst du eine milchflasche. sammle sie ein, dann bist du für einige zeit unverwundbar. du bist immer dann unverwundbar, wenn deine spielfigur blinkt.

## Level 2: Naturlevel 2

### `@64` — Trigger ID `1` (`Data6:0x2bd5`)

> die grünen türen können in diesem abschnitt nur geöffnet werden, wenn du den grünen schlüssel findest.

### `@65` — Trigger ID `2` (`Data6:0x2d19`)

> über den nächsten abgrund springst du am besten mit tony. wenn du während des anlaufs den knopf drückst, rennt tony und kann somit weiter springen.

## Level 3: Naturlevel 3

### `@96` — Trigger ID `1` (`Data6:0x2e5d`)

> man munkelt, der ausgang befinde sich in den wolken!?

## Level 4: Naturlevel 4

### `@128` — Trigger ID `1` (`Data6:0x2f50`)

> Aus diesem Abschnitt kommst Du nur mit einem grünen Schlüssel!

### `@129` — Trigger ID `2` (`Data6:0x3043`)

> Hier kommst Du nur mit Smacks weiter!

### `@130` — Trigger ID `3` (`Data6:0x3136`)

> In diesem Abschnitt befindet sich eine Wechseltür

### `@131` — Trigger ID `4` (`Data6:0x3229`)

> über diesen Abgrund mußt Du mit Tony springen!

### `@132` — Trigger ID `5` (`Data6:0x331c`)

> In der Nähe befindet sich eine Wechseltür

### `@133` — Trigger ID `6` (`Data6:0x340f`)

> Wenn Du in diese Höhle ohne Smacks oder ohne einen blauen Schlüssel gekommen bist, dann mußt Du durch diese Tür zurück und beides suchen!

### `@134` — Trigger ID `7` (`Data6:0x3553`)

> In diesem Abschnitt befindet sich ein blauer Schlüssel und eine Wechseltür.

### `@135` — Trigger ID `8` (`Data6:0x3646`)

> Den Schlüssel zu dieser Tür findest Du, wenn Du an der Säule links hoch gehst.

### `@136` — Trigger ID `9` (`Data6:0x378a`)

> In dieser Höhle ist ein grüner Schlüssel versteckt. Hast Du ihn gefunden? Ansonsten kannst Du gleich nicht in den Bonusraum.

## Level 5: Naturlevel 5

### `@160` — Trigger ID `1` (`Data6:0x38ce`)

> Jetzt wird es schwer. Der Ausgang befindet sich ganz rechts oben. Du brauchst aber unbedingt den roten schlüssel! Den findest Du nur mit Smacks...

### `@161` — Trigger ID `2` (`Data6:0x3a12`)

> du bist nahe dran, den roten schlüssel zu finden. wechsle zu smacks und tauche in der höhle links von dir.

### `@162` — Trigger ID `3` (`Data6:0x3b56`)

> hier mußt du runter, ganz runter, um weiter zu kommen.

## Level 6: Naturlevel 6

### `@196` — Trigger ID `5` (`Data6:0x3c49`)

> folge einfach den pfeilen, dann kommst du schnell zum ausgang.

## Level 7: Krokodil

### `@224` — Trigger ID `1` (`Data6:0x3d3c`)

> Oha, jetzt wirds brenzlig! du mußt dem krokodil so oft wie möglich auf den kopf springen, damit es endlich verschwindet. So hättest du dann coco befreit!

## Level 8: Jungellevel 1

### `@256` — Trigger ID `1` (`Data6:0x3e80`)

> gratuliere, du hast coco befreit! coco ist ein meister im klettern. er kann sich an äste hängen und daran entlanghangeln. wenn du den knopf drückst, schwingt sich coco auf den ast bzw. vom ast herunter, je nachdem, ob du nach oben oder nach unten gedrückt hast.

### `@257` — Trigger ID `2` (`Data6:0x4066`)

> Der Schlüssel zu dieser Tür befindet sich auf der rechten Seite dieses Baumes!

### `@258` — Trigger ID `3` (`Data6:0x4159`)

> Hier benötigst Du wieder einmal Smacks!

### `@259` — Trigger ID `4` (`Data6:0x424c`)

> Hier im Dschungel solltest Du mit Coco weiterspielen!

### `@260` — Trigger ID `5` (`Data6:0x433f`)

> Durch diese Tür verläßt Du den Abschnitt. Hast Du den Bonusraum entdeckt, für den Du den grünen Schlüssel benötigst?

### `@261` — Trigger ID `6` (`Data6:0x4483`)

> Hast Du die Tür gefunden, für die man den blauen Schlüssel benötigt? Sie befindet sich zwei Bäume links von hier!

## Level 9: Jungellevel 2

### `@288` — Trigger ID `1` (`Data6:0x45c7`)

> Der Schlüssel zu dieser Tür befindet sich auf der linken Seite dieses Baumes!

### `@289` — Trigger ID `2` (`Data6:0x46ba`)

> Wenn Du den Gang nach rechts gehst, findest Du im Dschungel eine Wechseltür!

### `@290` — Trigger ID `3` (`Data6:0x47ad`)

> In diesem Abschnitt ist ein Extraleben und ein Bonusraum versteckt, den man nur mit einem roten Schlüssel erreichen kann!

### `@291` — Trigger ID `4` (`Data6:0x48f1`)

> Der Schlüssel zu dieser Tür befindet sich in der Nähe der nächsten Wechseltür!

### `@292` — Trigger ID `5` (`Data6:0x49e4`)

> Der Schlüssel zu dieser Tür ist hier ganz in der Nähe!

## Level 10: Jungellevel 3

### `@320` — Trigger ID `1` (`Data6:0x4ad7`)

> Um diesen Abschnitt verlassen zu können mußt Du mit Smacks tauchen!

### `@321` — Trigger ID `2` (`Data6:0x4bca`)

> Der Schlüssel zu dieser Tür befindet sich irgendwo im Wasser. Wenn Du den Schlüssel gefunden hast, darfst Du nur mit Smacks durch diese Tür!

### `@322` — Trigger ID `3` (`Data6:0x4d0e`)

> Den Schlüssel zu dieser Tür findest Du auf einem Ast dieses Baum!

### `@323` — Trigger ID `4` (`Data6:0x4e01`)

> über diesen Abgrund kommst Du nur mit Tony!

## Level 15: Burglevel 1

### `@480` — Trigger ID `1` (`Data6:0x4ef4`)

> Bravo! Toucan Sam ist befreit. Toucan Sam kann fliegen und somit in Bereiche vordringen, in die kein anderer gelangt. einfach während des sprungs den Knopf drücken und schon gehts los. bei jedem Knopfdruck schwingt sich Toucan Sam in höhere Lüfte. nach fünf Flügelschlägen muß sich Sam Toucan allerdings kurz ausruhen, um erneut fliegen zu können. du solltest jetzt mit Toucan Sam weiterspielen.

### `@481` — Trigger ID `2` (`Data6:0x517c`)

> Den Schlüssel zu dieser Tür findest Du unter der Wasseroberfläche.

### `@482` — Trigger ID `3` (`Data6:0x526f`)

> Direkt über Dir befindet sich eine Wechseltür. Dort solltest Du zu Toucan wechseln.

### `@483` — Trigger ID `4` (`Data6:0x53b3`)

> An den Schlüssel zu dieser Tür kommst Du nur mit Toucan Sam!

### `@484` — Trigger ID `5` (`Data6:0x54a6`)

> Wenn Du an dieser Stelle nicht mit Toucan Sam spielst, dann laß Dich einfach hier runterfallen!

## Level 17: Burglevel 3

### `@548` — Trigger ID `5` (`Data6:0x55ea`)

> An dieser Stelle benötigst Du Toucan Sam!

### `@549` — Trigger ID `6` (`Data6:0x56dd`)

> War der Schlüssel zu dieser Tür nicht irgendwo über der Wasseroberfläche versteckt?

## Level 18: Burglevel 4

### `@576` — Trigger ID `1` (`Data6:0x5821`)

> Hier mußt Du mit Toucan Sam hochfliegen!

### `@577` — Trigger ID `2` (`Data6:0x5914`)

> Den Schlüssel zu dieser Tür findest Du in der nähe eines Turms, auf dem eine Fahne weht!

### `@578` — Trigger ID `3` (`Data6:0x5a58`)

> Um über die Stacheln zu gelangen, mußt Du mit Coco an der Decke entlanghangeln!

### `@579` — Trigger ID `4` (`Data6:0x5b9c`)

> Durch diese Tür kommst Du nur, wenn Du im letzten Abschnitt einen grünen Schlüssel gefunden hast!
