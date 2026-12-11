# Icons — Simple Design System (Figma community library)

Source library: **Simple Design System** (community, already attached to the `qadam` file).
Library key: `lk-e0ffcff14368019c4f30f45401cd233d6cbc5f869988484192d04cbbef801fb0064ef68feaa8a2775ee4f1f05d9a4af1a6d07b2658eac4aefb7afb18728c4066`

> Scope: this is a **subset (25 icons)** picked for Qadam screens (navigation, test flow, profile, notifications, auth). The Figma MCP has no "list all library components" call, only search, so the full pack is not enumerated. Find any other icon by name with `search_design_system` (entity `component`, `includeLibraryKeys` = key above).

## Naming structure

There is no `style / category / name` hierarchy in this pack. What actually exists:

| Part | Rule | Example |
|---|---|---|
| Style | Not encoded in the name. One visual style for the whole pack | — |
| Category | Not encoded. Library path is flat: `design_systems/Simple Design System/components/<Name>` | `.../components/Bell off` |
| Name | Sentence case, words separated by spaces | `Book open`, `Log out` |
| Modifier | Appended to the base name: `off`, `minus`, `x`, `check`, `circle`, `square` | `User check`, `Bell off`, `Check circle` |
| Direction | Hyphen inside the direction word pair | `Arrow up-right` |
| Size | Variant property `Size` with values `16`, `20`, `24`, `32`, `40`, `48` | `Size=24` |
| Search aliases | Component set description: `Keywords: ...` (not on every icon) | Home → `house, living` |

Each icon is one **component set** (key = set key) with six variants (one per size). The same sizes also exist as standalone components with the same name, so a name search returns the set plus six identically named components.

## How to use the keys

- Set key → `figma.importComponentSetByKeyAsync(key)`, then pick the variant `Size=24`.
- Size=24 key → `figma.importComponentByKeyAsync(key)` for the default web size.
- Other sizes: search by name and read the component size, or open the set and read the variant key.

## Icons

| Name | Component set key | Size=24 component key | Keywords |
|---|---|---|---|
| Home | `ba101b50021c9baad7b11ede619da027d9eb01a9` | `a461db2107eb4d2594e6c9c4e56e722ee6cc87c8` | house, living |
| Book | `7230057840c66f8874e9465b9c2a9caf18a6ca9f` | `6c76c913f18b57181e47561e355d36957b36352d` | read, dictionary, booklet, magazine, library |
| Book open | `d5c0eca1c2fae990a6d76acf15cc0fb75494a8c1` | `1f4947bcc6a2f656ad0c2053267d30f50d7fbcd7` | read, library |
| Bookmark | `7738160a35f5c94f1efde6b562fe6b6dd828fdb6` | `8b455156f881732f04931bf3ac2812778659d284` | read, clip, marker, tag |
| Calendar | `70dafc7ea4bfccd00aa6322855b37bf1dca8a36c` | `52a83eb68cfa270b0f1e0cff5306c63b024097e5` | date |
| Clock | `e6fa887e768b21bd692e86418400dd9c30737c24` | `e958c734271b73f8cb19b8d40cf6a96cde5ced6b` | time, watch, alarm |
| Watch | `1029a098af36ef3334e9087cc6392a49753f9173` | `f03fc085ca5824736fe51ded8ac3060b23028efb` | clock, time |
| Flag | `9088db9ce573506cf0face024360badeea08c7ba` | `22574024f2c2717c2fb954a45cc2da9ecab7c275` | report |
| Check | `02a2dd480e06346b2b887df716c76e8aab59fa5b` | `8a953e22045c8d241ab889c050f8a5c8033777f6` | — |
| Check circle | `47bb20d6d9dde88428db5952e58b3749e256b512` | `2e1f875b7f6263d6ebe9ae116d3f998cb6ff0744` | — |
| Check square | `cb04535fa7c33b8409edcf6ceabc10f0277ef308` | `91ea32065766cc70c052921ef09be3ad604cc034` | — |
| Bell | `0975c494671b52ef6cfde6aa95cb9364f07c6709` | `04d9956fa8b839c7e723002e7f38e2490adbb9b8` | alarm, notification, sound |
| Bell off | `e06a4714d705e762abb81413bb63c2643c867fbe` | `9c5fe9edafca1188082e17876ab5b95738455742` | alarm, notification, silent |
| User | `5a955bcd856d34896c1c5e271e4694d5f1e0c15c` | `7731d40bd79fbe20bd86952e44f33eb26dab229b` | person, account |
| Users | `5936a810a434bbecd988f31ba741f7f086f9041e` | `218340633133e34e1f401f949f6cbf884421bcaa` | group |
| User check | `f180ea2910d40299751bc1667e939966b06534af` | `31c36e6e27d72404aee4f2ea4894384708355f63` | followed, subscribed |
| User minus | `9a34b435d157d6294db04aada50ed8869949e84f` | `6303f1fc4be56ba192f3847dbff341446cd8529b` | delete, remove, unfollow, unsubscribe |
| User x | `ac97544a6a0bb72fb73aac92e66f2eae761bcba7` | `315f13b570f841d89973cbae9e5a7e68a8086e71` | delete, remove, unfollow, unsubscribe, unavailable |
| Mail | `bf5bfae3280aadb05fd839f7508663bbb7d80d5e` | `5aec1208666212c47cee646f472fd76985c7ff33` | email, message |
| Send | `9a4f067b40df8a2bf9ca51c7281910060b9cc068` | `04f154dccc5ebc8f98ffee635942456dc65fd721` | message, mail, email, paper airplane, paper aeroplane |
| Settings | `8855990dd28e9e4af4fbc6120f6986fecebeed6d` | `44001106ac11a4cc1f7f7ffe206be397a537dec7` | cog, edit, gear, preferences |
| Sliders | `8058217e30b00d7709c751dada5411bf619ee949` | `a0b09bc192201e67fca4d017dae96e8238f2f275` | settings, controls |
| Tool | `8b9f0c2490356c974443ae259641ffe1c0c55cde` | `22e93bb6e98a4fbd90cbc549f7460d22e31c1cc9` | settings, spanner |
| Log out | `dd265a9be01662c5858024471921f2f03e37b28e` | `8f3303b1a0ab25bef75fb9c704c463f7d3102ecf` | sign out, arrow, exit |
| Arrow up-right | `cd72b220b0769b16758852418d65af9ae08d4ef7` | `273bb637203fdb7119308204154dfeb3bd0ec442` | — |

All set keys and Size=24 keys above were verified by importing them in Figma (read-only).

## Mapping to Qadam screens (suggested)

| UI element | Icon |
|---|---|
| Nav: Главная / Практика / Тарифы / Профиль | Home / Book open / Tag-like (not in this subset) / User |
| Test timer | Clock |
| Flag question | Flag |
| Answered / success | Check circle |
| Notifications settings | Bell, Bell off |
| Test history | Clock |
| Settings | Settings |
| Log out | Log out |
| Email confirmation | Mail |
| Exam date | Calendar |

## Alternative pack

**Material 3 Design Kit** (also attached to the file) has Material Symbols-style names: `snake_case`, one component per icon, style as suffix (`play_arrow_filled`, `arrow_forward`), no size variants. It does not include a generic Home icon, so it was not chosen.
