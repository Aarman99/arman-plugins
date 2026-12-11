# Component keys — Qadam Design System

Figma file: `lEQhuF1jy49YvZmJqTSWqO`, read in full from both pages.

- Components page: 17 items (11 component sets, 6 single components).
- Pages page: 0 components, 27 screen frames.
- The keys are those of local components. Another file can import by key (`importComponentSetByKeyAsync` / `importComponentByKeyAsync`) only after this file is published as a library.
- Property names keep the suffix Figma assigns (`Label#2:12`): that exact string is what `setProperties` expects. Variant properties have plain names.
- Descriptions are quoted as stored in the file. For Button, Input Field and Nav Link they predate the added states (Hover, Pressed, Filled, Success) and the icon properties.

## Page: Components (`0:1`)

### Components and sets

| Name | Type | Node id | Key | Description |
|---|---|---|---|---|
| Button | component set (24 variants) | `2:28` | `42dd3aff7cb1b5c32f34226c3fae401b2bf0e45c` | Primary action button. Style: Primary / Secondary (outline) / Tonal. Size M (40px) or L (48px). Disabled state uses bg/disabled and text/disabled. |
| Input Field | component set (6) | `2:49` | `adbfe97949b25cdbbd924586f12a1ae2da42677a` | Text input with label and helper text. States: Default, Focus, Error, Disabled. |
| Nav Link | component set (3) | `2:54` | `e80bcee8b35dc5f8ce6047cccf7890aa98c466ff` | Top navigation link. States: Default, Active. |
| Answer Option | component set (4) | `3:18` | `4f2cb35a173979c638e61e4fe111c3f340cc74a3` | Test answer row with letter badge. States: Default, Selected, Correct, Wrong. |
| Badge | component set (4) | `3:27` | `f309c05e15ff748f061bbb4dc9c013f8b3261ac3` | Pill label. Tones: Brand, Success, Danger, Neutral. |
| Card | component | `3:28` | `95b50d36d86f2e717671352df113bcfb46b826cb` | Surface container with Shadow/Medium, radius/lg and 24px padding. |
| Logo | component | `5:2` | `55d600c3edceac9486a24435286a857ef94a3a19` | Qadam logo: brand mark + wordmark. |
| App Header | component | `5:6` | `6b9bea226af721fda863282c4dbc4287079bd151` | Header for signed-in pages: logo, 4 nav links (override State=Active on the current one), avatar. |
| Public Header | component | `5:22` | `7d2cc51a4b93a1c53954bd711f09fc041360c0ef` | Header for landing/auth pages: logo, nav, Login + Sign up buttons. |
| Stat Card | component | `5:39` | `b28dc09be3cc4a9a8f25f14a2ba19146eadc6b45` | KPI card: caps label, big value, caption. |
| Nav Number | component set (3) | `5:49` | `da971b97c05e0cac1140e80910372d1550a130b1` | Question navigator cell. States: Default, Current, Answered. |
| Choice Card | component set (2) | `9:23` | `482dc056f0e659ce6e7069c3afc21175dc354181` | Selectable option card for onboarding. States: Default, Selected. |
| Feature Row | component set (2) | `15:25` | `a6e448d2ef74ad4227562dbcf1f63013ed3dc2f2` | Plan feature line. States: Included (check), Excluded (dash). |
| Toggle | component set (2) | `15:30` | `fbc6bcd9858eca4e278c1def35cb1fee0815e115` | Switch. States: On, Off. |
| Button Danger | component | `15:31` | `ac60bcb5edfe77a9575813aa0caddd3c22991d7d` | Destructive outline button (size M). |
| Icon | component set (189) | `34:719` | `da2b1516cb228622a1a0af45c632685570ea204c` | Line icons (24px, scale to 16/20). Tone sets the stroke color via text/* variables. Geometry based on Simple Design System icons. |
| Toast | component set (3) | `39:102` | `0617a459d241ebe4abffc6cb115cc827d6a46a2c` | Notification. Tones: Success, Error, Info. |

### Properties

Variant values are listed in the order Figma stores them; the default is marked "(default)".

| Component | Property | Type | Values / default |
|---|---|---|---|
| Button | `Style` | variant | Primary (default), Secondary, Tonal |
| Button | `Size` | variant | M (default), L |
| Button | `State` | variant | Default (default), Disabled, Hover, Pressed |
| Button | `Label#2:12` | text | default "Button" |
| Button | `Icon#35:0` | boolean | default false (shows the trailing arrow icon) |
| Input Field | `State` | variant | Default (default), Focus, Error, Disabled, Filled, Success |
| Input Field | `Label#2:25` | text | default "Label" |
| Input Field | `Value#2:26` | text | default "Placeholder" |
| Input Field | `Helper#2:27` | text | default "Helper text" |
| Input Field | `Search icon#35:18` | boolean | default false |
| Nav Link | `State` | variant | Default (default), Active, Hover |
| Nav Link | `Label#2:30` | text | default "Главная" |
| Nav Link | `Icon#35:13` | boolean | default false (leading icon) |
| Answer Option | `State` | variant | Default (default), Selected, Correct, Wrong |
| Answer Option | `Letter#3:8` | text | default "A" |
| Answer Option | `Text#3:9` | text | default "Answer text" |
| Badge | `Tone` | variant | Brand (default), Success, Danger, Neutral |
| Badge | `Label#3:14` | text | default "Badge" |
| Card | `Title#3:15` | text | default "Card title" |
| Card | `Body#3:16` | text | default "Supporting text for the card." |
| Card | `Icon tile#35:16` | boolean | default false |
| Logo | — | — | no properties |
| App Header | — | — | no properties |
| Public Header | — | — | no properties |
| Stat Card | `Label#5:0` | text | default "LABEL" |
| Stat Card | `Value#5:1` | text | default "94" |
| Stat Card | `Caption#5:2` | text | default "из 140" |
| Stat Card | `Icon tile#35:17` | boolean | default false |
| Nav Number | `State` | variant | Default (default), Current, Answered |
| Nav Number | `Number#5:6` | text | default "1" |
| Choice Card | `State` | variant | Default (default), Selected |
| Choice Card | `Title#9:4` | text | default "Title" |
| Choice Card | `Subtitle#9:5` | text | default "Subtitle" |
| Feature Row | `State` | variant | Included (default), Excluded |
| Feature Row | `Text#15:2` | text | default "Feature" |
| Toggle | `State` | variant | On (default), Off |
| Button Danger | `Label#15:3` | text | default "Delete" |
| Icon | `Name` | variant | Arrow right (default), Check, Check circle, Home, Book open, Calendar, Clock, Flag, Bell, User, Users, Mail, Settings, Log out, Bar chart, Trending up, Award, Target, Zap, Star, Search |
| Icon | `Tone` | variant | Default (default), Muted, Strong, Brand, BrandStrong, OnBrand, Success, Danger, Disabled |
| Toast | `Tone` | variant | Success (default), Error, Info |
| Toast | `Title#39:6` | text | default "Title" |
| Toast | `Body#39:7` | text | default "Body text" |

Icon has 21 names × 9 tones = 189 variants (named `Name=<icon>, Tone=<tone>`). Their keys are not listed here: import the set by its key and pick the variant by name.

### Variant keys

#### Button

| Variant | Node id | Key |
|---|---|---|
| Style=Primary, Size=M, State=Default | `2:4` | `501155582370206d6fbf91776937284918a57aef` |
| Style=Primary, Size=M, State=Disabled | `2:6` | `8b28e1f2953a6979164496f6a29761a8b5562730` |
| Style=Primary, Size=M, State=Hover | `39:27` | `a126273373334d466b6077a37941b331d096c608` |
| Style=Primary, Size=M, State=Pressed | `39:30` | `e03bf5b6b6a8b407cba05037ef6bc043fa1c29d2` |
| Style=Primary, Size=L, State=Default | `2:8` | `c687d3dcf2dfbcb6db49d10725e02f2fd72dd7fa` |
| Style=Primary, Size=L, State=Disabled | `2:10` | `3d48f95294fe0308d38a37e4b182c1ebe6aa0629` |
| Style=Primary, Size=L, State=Hover | `39:33` | `d443e9353b1274b0eca65c1e9019aa8bc725d558` |
| Style=Primary, Size=L, State=Pressed | `39:36` | `6984c2f182e66284175e41a1fc2948cdf86c7509` |
| Style=Secondary, Size=M, State=Default | `2:12` | `0d4cb74b011f2e45fede7558b31cf30de5e36d00` |
| Style=Secondary, Size=M, State=Disabled | `2:14` | `1ab44db327badb2af76f0d683402d1e80e4040fe` |
| Style=Secondary, Size=M, State=Hover | `39:39` | `6c2d25fa7a49c34b18cfbe253249aa45c12a311d` |
| Style=Secondary, Size=M, State=Pressed | `39:42` | `1e5fe3c5130656da7b7734b359cc4ebc766c992d` |
| Style=Secondary, Size=L, State=Default | `2:16` | `1bf65aba821a151867c0bcd52546dd42d61e0a5b` |
| Style=Secondary, Size=L, State=Disabled | `2:18` | `54e2ae87deda8a5cca954a49993f667719518aab` |
| Style=Secondary, Size=L, State=Hover | `39:45` | `76759729dd21b2293b13b9fca108aecc2d5ab34b` |
| Style=Secondary, Size=L, State=Pressed | `39:48` | `056bdf7f79d9e0b6bdd3f5d1089d3a0c0fe30ca2` |
| Style=Tonal, Size=M, State=Default | `2:20` | `f1af0d21eab79341b590227c25179e6978e8ae4a` |
| Style=Tonal, Size=M, State=Disabled | `2:22` | `8bd66375f34dc35d88549259a0cf70c552bee61b` |
| Style=Tonal, Size=M, State=Hover | `39:51` | `3594aba7ea426e401fabcc53bea0eadfeab414d7` |
| Style=Tonal, Size=M, State=Pressed | `39:54` | `39225d5763ad8563b16f9c063788bc74719a8697` |
| Style=Tonal, Size=L, State=Default | `2:24` | `6fb93d1f59a5cc9aaeb16756653d3e104c47e998` |
| Style=Tonal, Size=L, State=Disabled | `2:26` | `6019e05d5a62063bba55cbf2c52cf3a8ef8dacc9` |
| Style=Tonal, Size=L, State=Hover | `39:57` | `27ab91d96fb44efca9dc989fe30383d2cabd0cfa` |
| Style=Tonal, Size=L, State=Pressed | `39:60` | `c782d3e76f30bad0a5fd597d498e954ca30af674` |

#### Input Field

| Variant | Node id | Key |
|---|---|---|
| State=Default | `2:29` | `c6720f605e6906d769f739c3ba4baf74b50066bc` |
| State=Focus | `2:34` | `2f8fa1eeb779b168198c148b5ba4e8c29c28d8a2` |
| State=Error | `2:39` | `2999acd908a34bcea1bff76e292658d25a5fd8b9` |
| State=Disabled | `2:44` | `61947760650e797169d4ba995454ae03c3bdc596` |
| State=Filled | `39:63` | `b917a69d17b17fb015cfa923f488e88b7513dc11` |
| State=Success | `39:69` | `696f1a8d59a3c030a6da2394f135a4f3d14a5af6` |

#### Nav Link

| Variant | Node id | Key |
|---|---|---|
| State=Default | `2:50` | `fef31e99a3f82f12269ff8a86f894dcbbd86b062` |
| State=Active | `2:52` | `28f8ebe47d2bf369a3539bf3a14dee73dbb70f6e` |
| State=Hover | `39:75` | `8c438d81a649daa14b5a6bdc33ff4bc1134c551f` |

#### Answer Option

| Variant | Node id | Key |
|---|---|---|
| State=Default | `3:2` | `7bf50d2ed48cf5de18bb364c940a4b9f58ac103e` |
| State=Selected | `3:6` | `71031f2da24f1828141497f9758d2375ba69be26` |
| State=Correct | `3:10` | `c00cc87cdc3b5791a8ee1cfa5b869a6ca286774f` |
| State=Wrong | `3:14` | `7f774d7b875ffdc89139b5a456ee7cb26fb5eb27` |

#### Badge

| Variant | Node id | Key |
|---|---|---|
| Tone=Brand | `3:19` | `d04b6ff04b45077788cd052d7c61241b4041e048` |
| Tone=Success | `3:21` | `4d4b00e8650b8e4b390e17740c4401463e5b0442` |
| Tone=Danger | `3:23` | `7732972e8b05e862082e231279004ac5f53374d4` |
| Tone=Neutral | `3:25` | `93c36900f97bce26db22c3cef3edca9eeadf75db` |

#### Nav Number

| Variant | Node id | Key |
|---|---|---|
| State=Default | `5:43` | `251e55d57b643317dcab6564109a8ecd19a32196` |
| State=Current | `5:45` | `f0e1f986e48e4442f58a832c9e346e5b3423ccb3` |
| State=Answered | `5:47` | `3a588ce1dccf180843e7d32feff84bc643cac369` |

#### Choice Card

| Variant | Node id | Key |
|---|---|---|
| State=Default | `9:17` | `b38b1ac72148ba72bb77e6b1ba0f1a39c31f19d5` |
| State=Selected | `9:20` | `360fc33fea9db05d7f107e9697a962e568ac7581` |

#### Feature Row

| Variant | Node id | Key |
|---|---|---|
| State=Included | `15:17` | `62113f08ec0a02cbaf8d5a9820bbc3da6553cdd3` |
| State=Excluded | `15:21` | `316c76d1778aef4c0b4628a2ac4470b3d90dddf3` |

#### Toggle

| Variant | Node id | Key |
|---|---|---|
| State=On | `15:26` | `40d06cb7ee98c9b255a788978867b28933b7f9c6` |
| State=Off | `15:28` | `8603d08c15233bc946a91b7295a2b35c65d4e7ad` |

#### Toast

| Variant | Node id | Key |
|---|---|---|
| Tone=Success | `39:78` | `8b9ed5feeed5e6c47f2fb73c1f451b3cdf391d4a` |
| Tone=Error | `39:86` | `455aacd384d506295729fc2a9420e1819615ac09` |
| Tone=Info | `39:94` | `074dc5e1c84229247edd7d33a04b5a9d5bace7d5` |

## Page: Pages (`6:17`)

The page has no components or component sets: it holds 27 screen frames built from the instances above. Frames are listed in creation order.

| Frame | Node id |
|---|---|
| Landing | `6:18` |
| Login | `7:66` |
| Dashboard | `7:108` |
| Register | `12:145` |
| Onboarding 1 Exam | `12:195` |
| Onboarding 2 Date | `12:222` |
| Onboarding 3 Level | `12:259` |
| Onboarding 4 Time | `12:288` |
| Onboarding Done | `12:320` |
| Plans / Default | `17:214` |
| Plans / Confirm modal | `17:385` |
| Test / Intro | `18:340` |
| Test / Question 1 | `18:386` |
| Test / Question 2 | `18:457` |
| Test / Finish modal | `18:532` |
| Test / Result | `18:614` |
| Profile / Personal data | `19:461` |
| Profile / Notifications | `19:539` |
| Profile / History | `19:592` |
| Profile / Settings | `19:662` |
| Password / Forgot | `19:717` |
| Password / Check email | `19:738` |
| Test / Question 3 | `29:583` |
| Test / Question 4 | `29:656` |
| Test / Question 5 | `29:729` |
| Profile / History empty | `40:975` |
| Dashboard / Loading | `40:1065` |
