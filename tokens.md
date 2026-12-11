# Design tokens — Qadam Design System

Source: Figma file **Qadam Design System** (`lEQhuF1jy49YvZmJqTSWqO`). Values were taken from the original Qadam screens.

- Collections: 4 (Primitives, Color, Spacing, Radius), 65 variables.
- Modes: every collection has one mode. Color has `Light` only; there is no dark theme yet.
- Descriptions: empty for all variables and styles (none were set).
- Font: Inter.
- CSS variable names (code syntax, platform WEB): replace `/` with `-` and add a prefix: colors `var(--color-<name>)`, spacing `var(--spacing-<size>)`, radius `var(--radius-<size>)`. Example: `bg/brand-subtle` → `var(--color-bg-brand-subtle)`; `spacing/xl` → `var(--spacing-xl)`.

## Collections

| Collection | Key | Modes | Variables |
|---|---|---|---|
| Primitives | `1607d2b9efc84a7f218a53277c95a28dbc392a8e` | Value | 21 |
| Color | `eb35ddb8754d330f5a1b6e63413c765361d1416e` | Light | 32 |
| Spacing | `8cac98d608228bc1613f9898b9e874b955efb669` | Value | 6 |
| Radius | `3bbd44199eb05db3587eb213a277f88f533a08bd` | Value | 6 |

## Primitives (type COLOR, mode `Value`, scopes: none, hidden from pickers)

| Name | Key | Value |
|---|---|---|
| white | `31e3c96ca5ae69764a22444196ca2cdb33f85495` | #FFFFFF |
| blue/50 | `6c1dac75dec1de5d8d4e18a90ebee81cd3210d83` | #EEF1FF |
| blue/100 | `d8948163f24dc3558257fef42667b739868e31b5` | #DCE2FF |
| blue/600 | `5cec2997fb54156df1978cfe6fd81f5f5cbdde1a` | #2F4BD8 |
| blue/700 | `173ab3e35f0162dd757687ac371e8683fdff9706` | #2438AD |
| blue/900 | `3fff7c2c487cfe20c84e3c119c071eae2d154068` | #141F63 |
| gray/50 | `f1076b613f65b06cfae22ac10b8af84bf6b10510` | #F6F7FB |
| gray/100 | `43cf45908b0909f6a7f3db86da14b6960044d374` | #ECEEF5 |
| gray/200 | `02dc96f04546bc98b02ace846975bfbacb2cfa92` | #D9DCE7 |
| gray/300 | `82437f9a786903d323963f2f30a734fe5c430bc5` | #C9CEDF |
| gray/400 | `f13a5bdccab0953ddd4caf8b9f788e7527da5fa7` | #8A91A8 |
| gray/500 | `c93ab2e02c999044b363ec5c157928c6ce674060` | #6B7289 |
| gray/700 | `2e80ea717323632d3eba7d7432cc1624b6692d6e` | #3A4057 |
| gray/900 | `8592f0bcc602231d24be3a8104e87e3cc62d80fe` | #12172B |
| gray/900-55 | `4d54be274c0ba3be5dca0151552c0ade94ff4c56` | #12172B, 55% opacity |
| green/50 | `d54369cb553b647c8da4d21f283a71fe9938bc36` | #E6F5EC |
| green/700 | `3422d198a25f3aba5c0d04025f8a70d42f970436` | #1B7F4B |
| red/50 | `29719f718a985783e35002df5237405887ef2231` | #FDECEC |
| red/700 | `a39056428eab8107a3105c5bd74af71f0259315a` | #C62828 |
| orange/50 | `0c293cda222a9e289e35af52d6398d42e2bbbcde` | #FFF3E0 |
| sky/50 | `11bf53fc5a854d2ee220eecfe72c6b7f408f9f2d` | #E5F2FC |

## Color (semantic, type COLOR, mode `Light`)

Every value is an alias to a Primitives variable (`→`). Scopes by group: `bg/*` FRAME_FILL, SHAPE_FILL; `text/*` TEXT_FILL; `border/*` STROKE_COLOR.

### bg/*

| Name | Key | Light (alias) | Resolved |
|---|---|---|---|
| bg/page | `c1e7b6dbb5d2151eada58cda177e4d55beb38000` | → gray/50 | #F6F7FB |
| bg/surface | `b060767b46f70e228cf3b2aee458c2a364bcf816` | → white | #FFFFFF |
| bg/subtle | `d40c9ef36bb91d71bcbbfe34edfe0b5b5a487cf2` | → gray/100 | #ECEEF5 |
| bg/disabled | `d7dac869fa4cad8d8490d48898f7fed54575d142` | → gray/100 | #ECEEF5 |
| bg/brand | `72cf6dd2f6d378487f1077801cd3b817c5fa53e2` | → blue/600 | #2F4BD8 |
| bg/brand-subtle | `89db49be58a7d1568bea32971d59067734c9d6d8` | → blue/50 | #EEF1FF |
| bg/brand-muted | `1ff6b8ec964e0f37146443e8a89a56ad0581399c` | → blue/100 | #DCE2FF |
| bg/brand-strong | `0a4a8fe8739fb22bbfbcbdc2a42ec1708d2ee4ce` | → blue/900 | #141F63 |
| bg/success | `d8dfde1c20452a1e8e9e4ee136a56589465245ab` | → green/700 | #1B7F4B |
| bg/success-subtle | `db1d8137013b22d832f2f0874c452c023c87c897` | → green/50 | #E6F5EC |
| bg/danger | `1216db0191a6d4e1f648df17e39cbb321d47e4a5` | → red/700 | #C62828 |
| bg/danger-subtle | `cfe9f622a392183c81b7601f47175deccc46c46a` | → red/50 | #FDECEC |
| bg/warning-subtle | `8f7db71b47f6a572f967a6379bbea5a2ff32d236` | → orange/50 | #FFF3E0 |
| bg/info-subtle | `ef0ac3e45e54914ad6a479dae61fb0d40ecc8830` | → sky/50 | #E5F2FC |
| bg/scrim | `a956fa090382f869ff268de169d7d36424d3f6b9` | → gray/900-55 | #12172B, 55% |

### text/*

| Name | Key | Light (alias) | Resolved |
|---|---|---|---|
| text/strong | `f84136d3dde86b1fadd26acfadadfea89de480b4` | → gray/900 | #12172B |
| text/default | `7a2f88f8942cce09e831ba9722326cdc959541dd` | → gray/700 | #3A4057 |
| text/muted | `4752d1d88e73ed95664a9b1b654234abbfdea808` | → gray/500 | #6B7289 |
| text/placeholder | `0405ed3df9cba497bbdb83d8f6a40c11b76e4730` | → gray/400 | #8A91A8 |
| text/disabled | `4ba53e765f6b1b54bc1d2006553bc67ef4970872` | → gray/300 | #C9CEDF |
| text/on-brand | `69cbb62646a2dd897d08197aa49bcbfa7c9ae7cb` | → white | #FFFFFF |
| text/brand | `1eb2d4853b7671383bb6560456f5f148fc5679cc` | → blue/600 | #2F4BD8 |
| text/brand-strong | `d64a187f5402207d5001efb4d219f7e574892f63` | → blue/700 | #2438AD |
| text/success | `435397024f36e10c8cbe36bae0952bc6f72627d5` | → green/700 | #1B7F4B |
| text/danger | `6efa9a17d9b9a67c03d1ba3ba3956a8691a9e7cf` | → red/700 | #C62828 |

### border/*

| Name | Key | Light (alias) | Resolved |
|---|---|---|---|
| border/default | `989a46745ed98df53feefb5e7ba3cc82b8c7b2f6` | → gray/100 | #ECEEF5 |
| border/strong | `1ff009f01d5fad437f5b090f28fe60d66e7a774d` | → gray/200 | #D9DCE7 |
| border/muted | `038915009821281985067c07e6e863b8498d2fc6` | → gray/400 | #8A91A8 |
| border/brand | `393456e2fe3c58219a9c4a09773c6d6f88d40b2b` | → blue/600 | #2F4BD8 |
| border/focus | `5743eca9935769e5faf4d0dec30198c62a54015e` | → blue/600 | #2F4BD8 |
| border/success | `57d575a9bf1cbe29aba292019a4ad34e9e3a5947` | → green/700 | #1B7F4B |
| border/danger | `38a972d61d9ad63f8739c07d5d0a45dfb3187f36` | → red/700 | #C62828 |

## Spacing (type FLOAT, mode `Value`, scope GAP)

| Name | Key | Value (px) |
|---|---|---|
| spacing/xs | `a89f7bed4b5d85c7fdcc1250d0bbdd1edef9a3ba` | 4 |
| spacing/sm | `8da55a6ecb7fe8df4749fe409646f98d154df8b1` | 8 |
| spacing/md | `4dd83e129a751c800199f717839188f4dbb81751` | 12 |
| spacing/lg | `f6cb971165e10bd52217e95ca79724a70677e9e4` | 16 |
| spacing/xl | `5c2f2cad3f5544746454c5484538ea8158f7c835` | 24 |
| spacing/2xl | `2064bac80819adb564878d0a1c2e709a2bab388c` | 32 |

## Radius (type FLOAT, mode `Value`, scope CORNER_RADIUS)

| Name | Key | Value (px) |
|---|---|---|
| radius/xs | `caf46605b143a5b079ce6268a3265b4a52dca5a2` | 4 |
| radius/sm | `65bdfea1680c25fdc13b3e3fd17cfa152b478965` | 8 |
| radius/md | `e45d8795c11359f4346091b5a9c09965adfab15d` | 12 |
| radius/lg | `06b110750a62db3833e48c0241096adb4949b226` | 16 |
| radius/xl | `212cc5a9d54aa422f2d1dbdacb0d56a4bb4a8657` | 20 |
| radius/full | `d99893260f7bd762190ad80ec6742e36efdb6963` | 999 |

## Text style keys

All styles use Inter, letter spacing 0, line height in px.

| Style | Key | Font | Size / line height |
|---|---|---|---|
| Display/Display | `7ffdfece76a160ada679da9197ae70381b23f7e9` | Inter Extra Bold | 40 / 48 |
| Heading/H1 | `9e2663ac34943ad6bc428763c2c95f0facbd62e3` | Inter Bold | 36 / 44 |
| Heading/H2 | `647d9b68f0f766993643425225a62818cbe74260` | Inter Bold | 28 / 36 |
| Heading/H3 | `f05f82f662eee47657a6b529792d0da993f9cded` | Inter Semi Bold | 20 / 28 |
| Title/Large | `e16eb3934f5c02710ef1003f515034453c26d67a` | Inter Extra Bold | 20 / 24 |
| Title/Medium | `dd3edde63c07c202fdb902215c85637feb8b8fc6` | Inter Extra Bold | 18 / 24 |
| Body/Large | `b3d7407ae0187bf01f18a64f3c1dc2a4ed219d76` | Inter Regular | 16 / 24 |
| Body/Medium | `b8fbb1c28ac6349997794fa84ad069b4685533ed` | Inter Regular | 14 / 20 |
| Label/Large | `40bf6d8096114254bfc11d17703a28429dbe6fff` | Inter Semi Bold | 16 / 24 |
| Label/Large Medium | `974081445c92ea572b04e25ebe82b0f508315018` | Inter Medium | 16 / 24 |
| Label/Medium | `2867c56292b426bffc054fd14c4ff16c3af2ad1d` | Inter Semi Bold | 14 / 20 |
| Label/Small | `0b8d663fa19153a27cb06a9c5f2a9aae4dfb20e9` | Inter Semi Bold | 12 / 20 |
| Caption/Caption | `c40c70f63702e94528f37facee77165586362009` | Inter Medium | 12 / 16 |

## Effect style keys

All effects are one drop shadow, color #12172B, x = 0, spread = 0.

| Style | Key | y | Blur | Opacity |
|---|---|---|---|---|
| Shadow/Small | `d8c263d936471d9aa107127294af9f9dfe70b34f` | 1 | 2 | 8% |
| Shadow/Medium | `d79d87702918bd310a9e7172ee147d14f8e8361b` | 4 | 16 | 6% |
| Shadow/Large | `f7bf8d4fdb178e7ae32e5cbb95aceee84e83c304` | 12 | 40 | 18% |
