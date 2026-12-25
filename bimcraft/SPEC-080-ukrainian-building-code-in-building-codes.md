# SPEC-080. Ukrainian building code in the Code list (Building Codes)

- **Number:** SPEC-080
- **Date:** 2026-12-12
- **Status:** ready for implementation
- **Related documents:** `docs/building-code-plan.md`, `docs/areas/building-codes.md`, SPEC-054 (Ukrainian technical standard DSTU), SPEC-081 (how the area of rooms is measured)
- **Current project version at the time of writing:** `BIMCraft-078`

## 1. Task

Add the Ukrainian building code to the Building Codes library as a separate code in the **Code** list of the **Architectural** tab, fill in all sections and all values, give every value a source, and add the **Ukraine (DBN)** regional preset.

It is important not to confuse two different mechanisms:

- **Manage > Technical Standards** (`standards.rs`, `standards/ua.rs`) — the Ukrainian **drafting-format** preset DSTU B A.2.4-4:2009: sheet formats, title block, lines, fonts. This spec does not change it.
- **Manage > Building Codes** (`codes.rs`, `data/codes/`) — **building rules**: minimum dimensions, areas, heights, slopes, egress, accessibility, thermal performance. This is where the DBN is added.

Result: the Code list of the Architectural tab gains an entry `Ukraine (DBN)`; selecting it gives the project the Ukrainian rules; Overview shows the `Ukraine` region; all sections are filled, every rule has a source, and `checked` is empty until a person has verified the text of the codes.

## 2. What already exists in the code

Studied before writing the spec:

- `BuildingCode` — `crates/core/src/codes.rs:728`: fields `code`, `discipline`, `name`, `edition`, `region`, `references`, `note`, `edition`, `documents`, `default`, `sources`, `kinds`, `checked`, `sections`.
- `Document` — `codes.rs:853`: `title`, `edition`, `publisher`, `url`, `accessed`.
- `Source` — `codes.rs:876`: a string or `Citation {doc, item, page, note}`.
- Sections — `codes::sections()` (`codes.rs:410`). For the architectural discipline they are currently: `stairs`, `ramps`, `doors`, `rooms`, `egress`, `accessibility`, `fire`, `envelope`.
- Typed sections:
  - `StairRules` — `codes/stairs.rs:38`;
  - `RampRules` — `codes/checks.rs:20`;
  - `DoorRules` — `codes/checks.rs:152`;
  - `RoomRules` / `RoomKind` — `codes/checks.rs:234–252`.
- `egress`, `accessibility`, `fire`, `envelope` are **reference sections** (`read_by: []`): the schema is not typed, any rule object is stored. The keys below are taken from the `docs/building-code-plan.md` catalog and from the existing `ibc.json`, so that future checks can read them.
- The file registry — `codes/data.rs:14`: `files! { ... }`; the test fails on a file that is not in the list.
- Presets — `data/codes/presets.json`.
- The architectural codes list test — `codes/tests.rs:26`, line 29: the exact array `["generic", "nbr-9050", "nbr-9077", "ibc", "din", "jis", "it-dm-1975", "it-fvg"]`; it must be updated.
- The code selection test — `codes/tests.rs:47`: `r["all"]` has length 8; the error message lists the codes; update both places.
- The sources test — `codes/tests.rs:1224`: for NBR every stair step has a source; the new code must pass a similar check.
- `Model::check` and `building_code` do not hard-code values: all numbers must live in `data/codes/` with a source (`docs/areas/building-codes.md`, the rule "No code values in code").

## 3. Files and registration

### 3.1. A new data file

Create:

```text
crates/core/data/codes/architectural/ua-dbn.json
```

- `code`: `ua-dbn`
- `discipline`: `architectural`
- `name`: `Ukraine (DBN)`
- `edition`: `2019-2021`
- `region`: `Ukraine`
- `default`: do not set (defaults to `false`)
- `checked`: do not set (empty until someone has verified it against the official text)
- `note`: English text (see § 3.4)

### 3.2. Registering the file

In `crates/core/src/codes/data.rs` add a line **at the end** of the architectural files block, after `"architectural/it-fvg.json"`:

```rust
"architectural/ua-dbn.json",
```

The order matters: it sets the order in the Code list and the expected array in the test.

### 3.3. Preset

In `crates/core/data/codes/presets.json` add a preset:

```json
{
  "name": "Ukraine (DBN)",
  "note": "DBN V.2.2-15:2019 with Change 1 for dwellings, DBN V.2.2-9:2018 with Change 1 for public buildings, DBN V.2.2-40:2018 with Changes 1-3 for accessibility, DBN V.1.1-7:2016 for escape, and DBN V.2.6-31:2021 for the thermal envelope. A structural code is not shipped yet: the structural discipline stays generic.",
  "choices": {
    "architectural": { "code": "ua-dbn" }
  }
}
```

The preset does **not** set the structural, electrical, mechanical and plumbing disciplines: Ukrainian codes for them are separate future specs. Leaving them `generic` is more honest than substituting the Eurocode without the user's decision.

### 3.4. Documents and sources

Add to `documents`:

| id | title | edition | publisher | url | accessed |
|---|---|---|---|---|---|
| `dbn-15` | `DBN V.2.2-15:2019 Zhytlovi budynky. Osnovni polozhennia` | `2019 with Change 1 (2022)` | `Minrehion Ukrainy` | `https://e-construction.gov.ua/` | `2026-12-12` |
| `dbn-9` | `DBN V.2.2-9:2018 Hromadski budynky ta sporudy. Osnovni polozhennia` | `2018 with Change 1 (2022)` | `Minrehion Ukrainy` | `https://e-construction.gov.ua/` | `2026-12-12` |
| `dbn-40` | `DBN V.2.2-40:2018 Inkliuzyvnist budivel i sporud. Osnovni polozhennia` | `2018 with Changes 1-3` | `Minrehion Ukrainy` | `https://e-construction.gov.ua/` | `2026-12-12` |
| `dbn-117` | `DBN V.1.1-7:2016 Pozhezhna bezpeka obiektiv budivnytstva. Zahalni vymohy` | `2016` | `Minrehion Ukrainy` | `https://e-construction.gov.ua/` | `2026-12-12` |
| `dbn-2631` | `DBN V.2.6-31:2021 Teplova izoliatsiia ta enerhoefektyvnist budivel` | `2021` | `Minrehion Ukrainy` | `https://e-construction.gov.ua/` | `2026-12-12` |
| `dstu-9191` | `DSTU 9191:2022 Teploizoliatsiia budivel. Metod vybyrannia teploizoliatsiinoho materialu` | `2022` | `DP UkrNDNTs` | `https://e-construction.gov.ua/` | `2026-12-12` |

The exact URLs of the document pages in EDESSB should be taken during implementation; the spec gives the registry root so as not to fix unstable links.

`references` — a short list for a human (as in `ibc.json`):

```text
"references": [
  "DBN V.2.2-15:2019 (with Change 1) Zhytlovi budynky. Osnovni polozhennia",
  "DBN V.2.2-9:2018 (with Change 1) Hromadski budynky ta sporudy. Osnovni polozhennia",
  "DBN V.2.2-40:2018 (with Changes 1-3) Inkliuzyvnist budivel i sporud",
  "DBN V.1.1-7:2016 Pozhezhna bezpeka obiektiv budivnytstva. Zahalni vymohy",
  "DBN V.2.6-31:2021 Teplova izoliatsiia ta enerhoefektyvnist budivel"
]
```

`note` (English, as in the other files):

```text
The architectural code for new Ukrainian buildings: dwellings (DBN V.2.2-15:2019 with Change 1), public
buildings (DBN V.2.2-9:2018 with Change 1), accessibility (DBN V.2.2-40:2018 with Changes 1-3) and escape
(DBN V.1.1-7:2016), with the thermal envelope from DBN V.2.6-31:2021. The codes give slopes and widths, not
risers and treads: the stair's 150 x 300 mm, the 2r + g range and the headroom are practice and are marked
forgiving. Rooms are measured at the finished faces (Annex A.6), as the Ukrainian and Russian cadastral rules
do; the axis of a wall is not used. Natural light is a KEO and insolation requirement, not a glazing ratio:
`light_min` is 0 and is not checked. Fire safety's tables by fire-resistance class are not copied: the section
is a reference. Every number is to be checked against the official text: `checked` is empty.
```

### 3.5. Naming the DBN — Latin letters only

This is a requirement for the **data file** `ua-dbn.json`, not for the text of the spec itself.

Wherever the file mentions a **name or designation of a DBN/DSTU** — in `code`, `name`, `region`, `references`, `documents.*.title`, `documents.*.edition`, `documents.*.publisher`, `sources` and `note` — **only Latin letters** are used. Cyrillic is forbidden, including the letter «В» in the designation «В.2.2-15»: it must be the Latin `V`.

The exception is **the names of room kinds** (`sections.rooms.kinds[].names`). These are the project's words, not the name of a standard: the Ukrainian names (`спальня`, `вітальня`, `кухня`, `суміщений санвузол`, `коридор`, ...) are written in Cyrillic and **must** be there, so that `code_check` recognises rooms with Ukrainian names. Next to them stay Latin transliterations (`spalnia`, `vitalnia`, `kukhnia`, ...) and English synonyms (`bedroom`, `living room`, `kitchen`, ...), so that the project can name rooms with any of them. Cyrillic in this one field is allowed and is not forbidden by the test.

- `code`: `ua-dbn` (already Latin);
- `name`: `Ukraine (DBN)`;
- `region`: `Ukraine`;
- `references` and `documents.*.title`: transliterated names (table below);
- `note` and `sources`: English text, designations — `DBN ...`, `DSTU ...`.

Transliteration table (use verbatim):

| Cyrillic | Latin |
|---|---|
| ДБН | DBN |
| ДСТУ | DSTU |
| В.2.2-15:2019 | V.2.2-15:2019 |
| Житлові будинки. Основні положення | Zhytlovi budynky. Osnovni polozhennia |
| В.2.2-9:2018 | V.2.2-9:2018 |
| Громадські будинки та споруди. Основні положення | Hromadski budynky ta sporudy. Osnovni polozhennia |
| В.2.2-40:2018 | V.2.2-40:2018 |
| Інклюзивність будівель і споруд. Основні положення | Inkliuzyvnist budivel i sporud. Osnovni polozhennia |
| В.1.1-7:2016 | V.1.1-7:2016 |
| Пожежна безпека об'єктів будівництва. Загальні вимоги | Pozhezhna bezpeka obiektiv budivnytstva. Zahalni vymohy |
| В.2.6-31:2021 | V.2.6-31:2021 |
| Теплова ізоляція та енергоефективність будівель | Teplova izoliatsiia ta enerhoefektyvnist budivel |
| Теплоізоляція будівель. Метод вибирання теплоізоляційного матеріалу | Teploizoliatsiia budivel. Metod vybyrannia teploizoliatsiinoho materialu |
| Мінрегіон України | Minrehion Ukrainy |
| ДП «УкрНДНЦ» | DP UkrNDNTs |

The names of room kinds (`sections.rooms.kinds[].names`) are the project's words, not a DBN name: the Ukrainian names are written in Cyrillic (`спальня`, `вітальня`, `кухня`, `суміщений санвузол`, `коридор`, ...), next to them stay Latin transliterations (`spalnia`, `vitalnia`, `kukhnia`, `sumishchenyi sanvuzol`, `korydor`, ...) and English synonyms (`bedroom`, `living room`, `kitchen`, ...). Cyrillic is allowed only in this field.

A mandatory test checks Latin letters in the whole file **except** `sections.rooms.kinds[].names`: that list is cleared before the check, and the names themselves are checked separately — they must contain Cyrillic (`спальня`).

```rust
#[test]
fn the_ukrainian_code_names_its_standards_in_latin_letters() {
    let text = include_str!("../../data/codes/architectural/ua-dbn.json");
    let mut c: BuildingCode = serde_json::from_str(text).unwrap();
    // The names of rooms are the project's words, and are Ukrainian; every other text names DBN and DSTU in Latin.
    let rooms = c.rooms();
    assert!(rooms.kinds.iter().any(|k| k.names.iter().any(|n| n == "спальня")));
    let kinds = c.sections.get_mut("rooms").and_then(|v| v.get_mut("kinds")).and_then(Value::as_array_mut).unwrap();
    for k in kinds {
        k["names"] = Value::Array(Vec::new());
    }
    let rest = serde_json::to_string(&c).unwrap();
    let cyrillic = rest.chars().find(|c| {
        ('\u{0400}'..='\u{052F}').contains(c)
            || ('\u{2DE0}'..='\u{2DFF}').contains(c)
            || ('\u{A640}'..='\u{A69F}').contains(c)
    });
    assert!(cyrillic.is_none(), "ua-dbn.json names a standard in Cyrillic: {cyrillic:?}");
}
```

The test fails on a Cyrillic letter in a document title, in `sources` or in `note`. If Cyrillic appears outside `sections.rooms.kinds[].names`, it is replaced using the table above, not by disabling the test.

## 4. Full contents of `ua-dbn.json`

Below is the target file. The implementer must verify every number against the official text of the DBN; the public excerpts used to build the table may differ from the paid edition. Until verification, `checked` stays empty.

```json
{
  "code": "ua-dbn",
  "discipline": "architectural",
  "name": "Ukraine (DBN)",
  "edition": "2019-2021",
  "region": "Ukraine",
  "references": [
    "DBN V.2.2-15:2019 (with Change 1) Zhytlovi budynky. Osnovni polozhennia",
    "DBN V.2.2-9:2018 (with Change 1) Hromadski budynky ta sporudy. Osnovni polozhennia",
    "DBN V.2.2-40:2018 (with Changes 1-3) Inkliuzyvnist budivel i sporud",
    "DBN V.1.1-7:2016 Pozhezhna bezpeka obiektiv budivnytstva. Zahalni vymohy",
    "DBN V.2.6-31:2021 Teplova izoliatsiia ta enerhoefektyvnist budivel"
  ],
  "note": "The architectural code for new Ukrainian buildings: dwellings (DBN V.2.2-15:2019 with Change 1), public buildings (DBN V.2.2-9:2018 with Change 1), accessibility (DBN V.2.2-40:2018 with Changes 1-3) and escape (DBN V.1.1-7:2016), with the thermal envelope from DBN V.2.6-31:2021. The codes give slopes and widths, not risers and treads: the stair's 150 x 300 mm, the 2r + g range and the headroom are practice and are marked forgiving. Rooms are measured at the finished faces (Annex A.6), as the Ukrainian and Russian cadastral rules do; the axis of a wall is not used. Natural light is a KEO and insolation requirement, not a glazing ratio: `light_min` is 0 and is not checked. Fire safety's tables by fire-resistance class are not copied: the section is a reference. Every number is to be checked against the official text: `checked` is empty.",
  "documents": {
    "dbn-15": {
      "title": "DBN V.2.2-15:2019 Zhytlovi budynky. Osnovni polozhennia",
      "edition": "2019 with Change 1 (2022)",
      "publisher": "Minrehion Ukrainy",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    },
    "dbn-9": {
      "title": "DBN V.2.2-9:2018 Hromadski budynky ta sporudy. Osnovni polozhennia",
      "edition": "2018 with Change 1 (2022)",
      "publisher": "Minrehion Ukrainy",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    },
    "dbn-40": {
      "title": "DBN V.2.2-40:2018 Inkliuzyvnist budivel i sporud. Osnovni polozhennia",
      "edition": "2018 with Changes 1-3",
      "publisher": "Minrehion Ukrainy",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    },
    "dbn-117": {
      "title": "DBN V.1.1-7:2016 Pozhezhna bezpeka obiektiv budivnytstva. Zahalni vymohy",
      "edition": "2016",
      "publisher": "Minrehion Ukrainy",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    },
    "dbn-2631": {
      "title": "DBN V.2.6-31:2021 Teplova izoliatsiia ta enerhoefektyvnist budivel",
      "edition": "2021",
      "publisher": "Minrehion Ukrainy",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    },
    "dstu-9191": {
      "title": "DSTU 9191:2022 Teploizoliatsiia budivel. Metod vybyrannia teploizoliatsiinoho materialu",
      "edition": "2022",
      "publisher": "DP UkrNDNTs",
      "url": "https://e-construction.gov.ua/",
      "accessed": "2026-12-12"
    }
  },
  "sections": {
    "stairs": {
      "riser": 150,
      "going": 300,
      "riser_min": 100,
      "riser_max": 180,
      "going_min": 260,
      "going_max": 350,
      "step_min": 580,
      "step_max": 640,
      "width_min": 1350,
      "headroom": 2000,
      "flight_rise_max": 3240,
      "flight_risers_max": 18,
      "landing_rule": "width",
      "landing_length": 100000,
      "winders": false,
      "walk_line": "narrow_side",
      "walk_line_offset": 300,
      "winder_going_min": 0,
      "winder_narrow_min": 0,
      "nosing_min": 0,
      "nosing_max": 50,
      "open_risers": true,
      "uniformity": 0,
      "handrail_min": 900,
      "handrail_max": 1100,
      "guard_min": 900
    },
    "ramps": {
      "slope": 8.0,
      "width": 1200.0,
      "slope_max": 8.0,
      "slope_by_rise": [
        [
          200,
          8.0
        ],
        [
          245,
          7.7
        ],
        [
          280,
          7.1
        ],
        [
          315,
          6.7
        ],
        [
          350,
          6.3
        ],
        [
          385,
          5.9
        ],
        [
          420,
          5.6
        ],
        [
          460,
          5.3
        ],
        [
          500,
          5.0
        ]
      ],
      "run_rise_max": 800.0,
      "width_min": 1200.0,
      "landing_length_min": 1500.0
    },
    "doors": {
      "clear_width_min": 900.0,
      "clear_height_min": 2000.0,
      "leaf_width_max": 0.0,
      "frame_allowance": 0.0,
      "exempt": []
    },
    "rooms": {
      "kinds": [
        {
          "kind": "combined_bathroom",
          "names": [
            "суміщений санвузол",
            "sumishchenyi sanvuzol",
            "combined bathroom",
            "sumishchenyi"
          ],
          "area_min": 4.9,
          "side_min": 0.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "bathroom",
          "names": [
            "ванна кімната",
            "ванна",
            "vanna kimnata",
            "vanna",
            "bathroom",
            "bath"
          ],
          "area_min": 3.3,
          "side_min": 0.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "toilet",
          "names": [
            "туалет",
            "tualet",
            "wc",
            "toilet"
          ],
          "area_min": 1.5,
          "side_min": 0.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "bedroom",
          "names": [
            "спальня",
            "spalnia",
            "bedroom"
          ],
          "area_min": 9.0,
          "side_min": 0.0,
          "height_min": 2500.0,
          "light_min": 0.0
        },
        {
          "kind": "living_room",
          "names": [
            "вітальня",
            "житлова кімната",
            "загальна кімната",
            "vitalnia",
            "zhytlova kimnata",
            "zahalna kimnata",
            "living room",
            "living"
          ],
          "area_min": 14.0,
          "side_min": 0.0,
          "height_min": 2500.0,
          "light_min": 0.0
        },
        {
          "kind": "kitchen",
          "names": [
            "кухня",
            "kukhnia",
            "kitchen"
          ],
          "area_min": 8.0,
          "side_min": 2300.0,
          "height_min": 2500.0,
          "light_min": 0.0
        },
        {
          "kind": "common_corridor",
          "names": [
            "коридор загальний",
            "korydor zahalnyi",
            "common corridor",
            "галерея",
            "halereia",
            "gallery"
          ],
          "area_min": 0.0,
          "side_min": 1800.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "corridor",
          "names": [
            "коридор",
            "korydor",
            "corridor",
            "hall"
          ],
          "area_min": 0.0,
          "side_min": 1500.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "entrance_hall",
          "names": [
            "передпокій",
            "peredpokii",
            "entrance hall",
            "hallway"
          ],
          "area_min": 0.0,
          "side_min": 1600.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "storage",
          "names": [
            "комора",
            "кладова",
            "komora",
            "kladova",
            "storage",
            "closet"
          ],
          "area_min": 0.0,
          "side_min": 0.0,
          "height_min": 2100.0,
          "light_min": 0.0
        },
        {
          "kind": "study",
          "names": [
            "кабінет",
            "kabinet",
            "study",
            "office"
          ],
          "area_min": 0.0,
          "side_min": 0.0,
          "height_min": 2500.0,
          "light_min": 0.0
        }
      ]
    },
    "egress": {
      "corridor_width_min": 1000.0,
      "corridor_width_min_small": 1000.0,
      "corridor_small_load": 0.0,
      "capacity_stairs_per_occupant": 0.0,
      "capacity_other_per_occupant": 0.0,
      "dead_end_max": 0.0,
      "dead_end_max_sprinklered": 0.0,
      "exits_by_load": [
        [
          50,
          1
        ],
        [
          null,
          2
        ]
      ],
      "travel_distance": [
        {
          "groups": "a room with one exit",
          "unsprinklered": 25000.0,
          "sprinklered": 25000.0
        }
      ],
      "egress_headroom_min": 2000.0,
      "exit_width_min": 800.0,
      "exit_height_min": 2000.0
    },
    "accessibility": {
      "turning_diameter": 1500.0,
      "clear_floor_space": [
        1500.0,
        2000.0
      ],
      "reach_high": 1200.0,
      "reach_low": 400.0,
      "door_pull_latch_clearance": 0.0,
      "threshold_max": 20.0,
      "route_width_min": 1200.0,
      "passing_space": 1500.0
    },
    "fire": {
      "construction_types": [],
      "area_max": null,
      "height_max": null,
      "storeys_max": null,
      "compartment_area_max": null,
      "separation_openings": [],
      "shaft_rating": null,
      "fire_door_rating": null,
      "extinguisher_travel_max": null
    },
    "envelope": {
      "climate_zone": null,
      "r_min": [
        {
          "element": "external wall",
          "zone": "I",
          "value": 4.0
        },
        {
          "element": "external wall",
          "zone": "II",
          "value": 3.5
        },
        {
          "element": "combined covering",
          "zone": "I",
          "value": 7.0
        },
        {
          "element": "combined covering",
          "zone": "II",
          "value": 6.0
        },
        {
          "element": "warm attic or mansard",
          "zone": "I",
          "value": 6.0
        },
        {
          "element": "warm attic or mansard",
          "zone": "II",
          "value": 5.5
        },
        {
          "element": "floor over outside air or unheated basement",
          "zone": "I",
          "value": 5.0
        },
        {
          "element": "floor over outside air or unheated basement",
          "zone": "II",
          "value": 4.0
        },
        {
          "element": "translucent envelope",
          "zone": "I",
          "value": 0.9
        },
        {
          "element": "translucent envelope",
          "zone": "II",
          "value": 0.7
        },
        {
          "element": "skylight",
          "zone": "I",
          "value": 0.8
        },
        {
          "element": "skylight",
          "zone": "II",
          "value": 0.7
        },
        {
          "element": "external door",
          "zone": "I",
          "value": 0.7
        },
        {
          "element": "external door",
          "zone": "II",
          "value": 0.6
        }
      ],
      "u_max": [
        {
          "element": "external wall",
          "zone": "I",
          "value": 0.25
        },
        {
          "element": "external wall",
          "zone": "II",
          "value": 0.286
        },
        {
          "element": "combined covering",
          "zone": "I",
          "value": 0.143
        },
        {
          "element": "combined covering",
          "zone": "II",
          "value": 0.167
        },
        {
          "element": "warm attic or mansard",
          "zone": "I",
          "value": 0.167
        },
        {
          "element": "warm attic or mansard",
          "zone": "II",
          "value": 0.182
        },
        {
          "element": "floor over outside air or unheated basement",
          "zone": "I",
          "value": 0.2
        },
        {
          "element": "floor over outside air or unheated basement",
          "zone": "II",
          "value": 0.25
        },
        {
          "element": "translucent envelope",
          "zone": "I",
          "value": 1.111
        },
        {
          "element": "translucent envelope",
          "zone": "II",
          "value": 1.429
        },
        {
          "element": "skylight",
          "zone": "I",
          "value": 1.25
        },
        {
          "element": "skylight",
          "zone": "II",
          "value": 1.429
        },
        {
          "element": "external door",
          "zone": "I",
          "value": 1.429
        },
        {
          "element": "external door",
          "zone": "II",
          "value": 1.667
        }
      ],
      "wwr_max": null,
      "shgc_max": null,
      "air_tightness_max": null
    }
  },
  "sources": {
    "stairs": "DBN V.2.2-15:2019 §5.8, §9.2 and Table 5 (with Change 1: 1.35 m); DBN V.2.2-9:2018 §11.4 and Table 11.1; DBN V.2.2-40:2018 §6.3.1.1",
    "stairs.riser": "Practice: 150 mm; the codes give the slope, not the riser",
    "stairs.going": "Practice: 300 mm; the codes give the slope, not the tread",
    "stairs.riser_min": "Derived from the slope limits and practice: the codes give no riser range",
    "stairs.riser_max": "Derived from the slope limits and practice: the codes give no riser range",
    "stairs.going_min": "Derived from the 1:1.75 slope and practice",
    "stairs.going_max": "Practice: the codes give no widest tread",
    "stairs.step_min": "Practice: 2r + g of 580 mm",
    "stairs.step_max": "Practice: 2r + g of 640 mm",
    "stairs.headroom": "Practice: 2.0 m; DBN V.2.2-40:2018 for accessible routes",
    "stairs.flight_rise_max": "Derived: 18 risers x 180 mm; the code limits the risers, not the rise",
    "stairs.landing_length": "Not in the code: the landing is as wide as the flight (100000 mm means no fixed length)",
    "stairs.winders": "DBN V.1.1-7:2016 §7.3.9: winders are not allowed on escape routes; common flights are straight",
    "stairs.walk_line": "Not in the code: winders are not allowed, so this is forgiving",
    "stairs.walk_line_offset": "Not in the code: forgiving",
    "stairs.winder_going_min": "Not in the code: forgiving",
    "stairs.winder_narrow_min": "Not in the code: forgiving",
    "stairs.nosing_min": "Not in the code: forgiving",
    "stairs.nosing_max": "Not in the code: forgiving",
    "stairs.open_risers": "Not in the code: forgiving",
    "stairs.uniformity": "DBN V.2.2-15:2019 §9.2: all steps of a flight have the same height and depth",
    "stairs.handrail_min": "DBN V.2.2-15:2019 §9.3: 0.9 m; DBN V.2.2-40:2018 §6.3.1.1: 0.7 and 0.9 m",
    "stairs.handrail_max": "Not in the code: practice of 1.1 m",
    "stairs.guard_min": "DBN V.2.2-15:2019 §9.3: 0.9 m inside, 1.2 m outside",
    "ramps": "DBN V.2.2-40:2018 §5.3.1 and Appendix D: 8 % at most, 1.2 m one-way, 0.8 m a rise, 1.5 m landings",
    "ramps.slope_by_rise": "DBN V.2.2-40:2018 Appendix D, Table D.1: the steepest slope by the rise of a run",
    "doors": "DBN V.2.2-40:2018 §6.1.4: 0.9 m clear in new buildings, 0.8 m in reconstruction, a 20 mm threshold; DBN V.1.1-7:2016 §7.2.7: 2.0 m high, 0.8 m wide",
    "doors.leaf_width_max": "Not in the code: no widest leaf",
    "doors.frame_allowance": "The project's: what its door type loses to the frame and stops",
    "doors.exempt": "The project's: doors it does not hold to the rules",
    "rooms": "DBN V.2.2-15:2019 §5.6, §5.19-5.22 and Annex A.6 (with Change 1); DBN V.2.2-9:2018 for public rooms",
    "egress": "DBN V.1.1-7:2016 §7.2.5-7.2.7 and §7.3.6: 1.0 m wide, 2.0 m high, one exit from a room of 50 people and 25 m",
    "egress.exits_by_load": "DBN V.1.1-7:2016 §7.2.5: one exit from a room of up to 50 people and 25 m; otherwise two",
    "egress.travel_distance": "DBN V.1.1-7:2016 §7.2.5: 25 m from the farthest point to the only exit of a room of up to 50 people; otherwise by purpose and fire-resistance class",
    "accessibility": "DBN V.2.2-40:2018 §5.1, §5.3, §6.1.3-6.1.4 and §6.2 (with Changes 1-3)",
    "fire": "DBN V.1.1-7:2016 §6: by the fire-resistance class and the purpose of the building; the code gives no single value",
    "envelope": "DBN V.2.6-31:2021 Table 1: Rq min for temperature zones I and II; U = 1 / R"
  },
  "kinds": {
    "stairs.riser": "practice",
    "stairs.going": "practice",
    "stairs.riser_min": "forgiving",
    "stairs.riser_max": "forgiving",
    "stairs.going_min": "forgiving",
    "stairs.going_max": "forgiving",
    "stairs.step_min": "practice",
    "stairs.step_max": "practice",
    "stairs.headroom": "practice",
    "stairs.flight_rise_max": "forgiving",
    "stairs.landing_length": "forgiving",
    "stairs.walk_line": "forgiving",
    "stairs.walk_line_offset": "forgiving",
    "stairs.winder_going_min": "forgiving",
    "stairs.winder_narrow_min": "forgiving",
    "stairs.nosing_min": "forgiving",
    "stairs.nosing_max": "forgiving",
    "stairs.open_risers": "forgiving",
    "stairs.handrail_max": "forgiving",
    "ramps.slope": "practice",
    "ramps.width": "practice",
    "doors.leaf_width_max": "forgiving",
    "doors.frame_allowance": "assumption",
    "doors.exempt": "assumption",
    "egress": "requirement",
    "accessibility": "requirement",
    "fire": "forgiving",
    "envelope": "requirement"
  }
}
```

### 4.1. Notes on the values (mandatory in review)

1. **Stairs.** The DBN specifies the slope of a flight (1:1.5, 1:1.75, 1:1.25), its width (1.35 m per Table 5 with Change No. 1; 0.9 m for basements and in-apartment stairs), the number of risers 3–18 and the uniformity of the steps. The specific 150×300, 2r+g 580–640, headroom 2.0 m and handrail 1.1 m are practice; they are marked `practice`/`forgiving` so that the user can change them, and `code_check` does not present them as the letter of the code.
2. **`flight_rise_max: 3240`** is not a DBN requirement but a derivative (18 risers × 180 mm), so that the `flight_risers_max: 18` limit also works at the maximum riser. Marked `forgiving`.
3. **`landing_length: 100000`** — with `landing_rule: "width"` the landing length equals the flight width; the field cannot be zero (otherwise `width.min(0)` gives a zero landing), so a deliberately large length is used with the source "width matters more". This is a deliberate technique, not a number from the code.
4. **Ramps.** `slope_by_rise` — Table D.1: the higher the rise, the smaller the permitted slope. `run_rise_max: 800` — clause 5.3.1.2. `width_min: 1200` — one-way movement; for two-way the designer sets 1800 m themselves (the typed section has one width field).
5. **Rooms.** Areas and heights come from DBN V.2.2-15:2019 with Change No. 1: residential 2.5 m (2.7 m in areas with July ≥21 °C), auxiliary 2.1 m; living room 16 m² (14 m² in a one-room apartment), bedroom 9 m², kitchen 8 m² (7 m² in a one-room apartment), combined bathroom 4.9 m², bathroom 3.3 m², toilet 1.5 m²; kitchen width 2.3 m, entrance hall 1.6 m, corridor 1.5 m, common corridor 1.8 m. Because `RoomRules` does not know the number of rooms in an apartment, the data holds the **smallest** value (14 m² for the living room, 7 m² for the kitchen — no: 8 m² is chosen as the general rule; see item 6 "Open questions").
6. **Natural light.** `light_min: 0` for all kinds: the DBN standardises KEO and insolation, not the ratio of window area to floor area. BIMCraft's `light_min` check does not measure this; zero means "not checked", not "light is not needed".
7. **Egress.** The reference section contains only unambiguous general numbers: route width 1.0 m, height 2.0 m, an exit of 0.8 × 2.0 m, one exit from a room of up to 50 people and 25 m. Distances by purpose and fire-resistance class are tables of DBN V.1.1-7:2016 and cannot be reduced to a single number; `travel_distance` keeps only the row about one exit.
8. **Fire safety.** The section is a reference. Tables by fire-resistance class are not copied; `null` means "the code gives no single value, see the project". This follows the rule "No code values in code": empty and honest is better than an invented number.
9. **Thermal performance.** `r_min` — Table 1 of DBN V.2.6-31:2021 for zones I and II; `u_max` — the derivative `1 / R`. If the project has `Site & Climate`, the zone is taken from there; `climate_zone: null` — "determined by the project".

## 5. What changes in the code and UI

### 5.1. Core

The new file is data only; no new commands or structs are required. But you need to:

- register the file in `codes/data.rs`;
- update the tests that list the architectural codes;
- check that `building_code {set: "ua-dbn"}` returns all sections, and `code_rules` — all rules with sources.

### 5.2. UI

No separate screen is needed: the code appears in the existing Code list, its sections in the left list of the Architectural tab, and the rules in the table. Check:

- `Overview` shows the Architectural tab card with the code `ua-dbn` and the region `Ukraine`;
- the region presets include `Ukraine (DBN)`; selecting it applies the code and one Undo button restores the previous one;
- the sections `Stairs and Railings`, `Ramps`, `Doors and Openings`, `Rooms and Habitability`, `Egress`, `Accessibility`, `Fire Safety`, `Envelope and Energy` show values and sources;
- `Rooms and Habitability` shows room kinds as rows (the existing `room_kinds`), including the Ukrainian names.

### 5.3. Documentation

- `docs/areas/building-codes.md`: in the section about countries add a paragraph about `ua-dbn` and about the fact that it is an architectural code, while the DSTU technical standard is separate.
- `docs/status.md`: in the Rooms/Stairs line list the Ukrainian code, if countries are listed there.
- `docs/building-code-plan.md`: if needed, update the "The codes to ship" list.

## 6. Tests

### 6.1. Update the existing ones

- `codes/tests.rs::every_code_reads_names_its_sources_and_keeps_its_own_rules`:
  - the expected array of codes: add `"ua-dbn"` at the end;
  - the loop already checks `stairs().check()`, `riser`/`going` within the ranges, `2r+g` within `step_min..step_max`; the file must pass this.
- `codes/tests.rs::a_project_has_no_code_until_one_is_chosen_and_then_its_rules`:
  - `r["all"]` is now 9;
  - the error message for a foreign discipline lists `ua-dbn`.
- If there is a presets test with an exact list — add `Ukraine (DBN)`.

### 6.2. New tests

1. **The file reads and is complete.**
   ```rust
   #[test]
   fn the_ukrainian_code_fills_every_architectural_section_from_its_documents() {
       let c = code("ua-dbn").unwrap();
       assert_eq!(c.region, "Ukraine");
       assert!(c.checked.is_empty(), "not checked against the official text yet");
       let keys: Vec<&str> = c.sections.keys().map(String::as_str).collect();
       assert_eq!(keys, ["accessibility", "doors", "egress", "envelope", "fire", "ramps", "rooms", "stairs"]);
       // typed sections pass check()
       c.stairs().check().unwrap();
       c.ramps().check().unwrap();
       c.doors().check().unwrap();
       c.rooms().check().unwrap();
       // every rule of a typed section has a source
       for rule in ORDER { assert!(c.source("stairs", rule).is_some(), "{rule}"); }
       // rooms: a non-empty list of kinds, Ukrainian names
       let rooms = c.rooms();
       assert!(rooms.kinds.len() >= 8);
       assert!(rooms.kinds.iter().any(|k| k.names.iter().any(|n| n == "спальня")));
   }
   ```
2. **A room in Ukrainian.** A 3×3 m «Спальня» at 2.5 m passes; 2.4 m gives `height_min`; 2.0×2.0 m (4 m²) gives `area_min`; a «Кухня» 2.0 m wide gives `side_min`. Check through `code_check`, as does the Italian test `italian_building_code_checks_room_heights_areas_and_natural_lighting`.
3. **A stair in Ukrainian.** A flight 1.2 m wide gives `width_min`; 1.35 m passes. 19 risers in one flight give `flight_risers_max`.
4. **A ramp in Ukrainian.** A slope of 10 % gives `slope_max`; a rise of 600 mm at 5 % does not pass the `slope_by_rise` table and requires a landing.
5. **A door in Ukrainian.** A clear width of 850 mm gives `clear_width_min`; 900 mm passes; a height of 1950 mm gives `clear_height_min`.
6. **Preset.** Selecting `Ukraine (DBN)` sets `architectural = ua-dbn`, one Undo command restores the previous code.
7. **Export/import.** `building_code_export` for `ua-dbn` contains all sections, sources and documents; `building_code_import` reads it back without `left_out` (reference sections are preserved as is).
8. **Latin letters only in DBN naming.** The test from §3.5 fails on a Cyrillic letter (U+0400–U+052F, U+2DE0–U+2DFF, U+A640–U+A69F) in `references`, `documents`, `sources` and `note`; `sections.rooms.kinds[].names` is the exception, Cyrillic is mandatory there (`спальня`).

### 6.3. What not to test

- The exact values of the fire tables: they are absent from the data, the test must not require numbers.
- KEO/insolation: `light_min` is zero, the check does not run.

## 7. Acceptance criteria

- [ ] The Code list of the Architectural tab contains `Ukraine (DBN)`; the choice is saved in the project and survives save/open.
- [ ] The presets contain `Ukraine (DBN)`; it selects `ua-dbn` and does not touch the other disciplines.
- [ ] All eight architectural sections are present; the typed ones pass `check()`; every rule has a source (`section` or `section.rule`).
- [ ] `checked` is empty; `note` explains exactly what is not verified and why.
- [ ] `code_check` on a «Спальня» room 2.0×2.0 m reports `area_min`; on a door of 850 mm — `clear_width_min`; on a flight of 1.2 m — `width_min`.
- [ ] `building_code {set: "ua-dbn"}` returns the rules; `code_rules` shows the sources.
- [ ] `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` are green (per the project rules; the user runs the tests unless otherwise allowed).
- [ ] The documentation is updated.

## 8. Out of scope

- The Ukrainian structural code (DBN V.2.6-98:2009 concrete, DBN V.2.6-198:2014 steel, DBN V.2.6-162:2010 stone) — a separate spec.
- Electrical (DBN V.2.5-23:2010 and PUE), mechanical, plumbing — separate specs.
- Translating section and rule names into Ukrainian: the interface stays English; translations go through `translations/ui/*.po` and `cargo i18n update` as a separate task.
- Automatic verification that "the number comes from the official text": a person does it; until then `checked` is empty.
- Changing how the area of a room is measured — SPEC-081.

## 9. Open questions

1. **One-room apartment.** The DBN gives 14 m² living area and 7 m² kitchen for it; the data holds 14 and 8 m², because `RoomRules` does not know the size of the apartment. Options: keep 14/8 and explain in `note`; or add the kinds `living_room_one_room`/`kitchen_one_room` with names the user writes in the room name. The decision is the project owner's; by default — 14/8 plus an explanation.
2. **Hot areas.** 2.7 m for July ≥21 °C cannot be expressed by a single `height_min`. Keep 2.5 m and explain; or add a `living_room_hot` kind with 2.7 m. By default — 2.5 m plus an explanation.
3. **Edition.** Pin `2019-2021` or split the base edition and `@2022` (Change No. 1) as a separate version with `superseded_by`? The spec chooses one current file; if the project keeps old editions — create `ua-dbn@2019.json` separately.
4. **Public buildings.** One file mixes dwellings (V.2.2-15) and public buildings (V.2.2-9): they have different stair and height rules. Currently the softer/general values are taken. If precision by building type is needed — a separate `ua-dbn-public` code or amendments are needed. This is the owner's decision.
5. **Exact document URLs.** The spec gives the EDESSB root; during implementation it is desirable to replace it with direct links and the access date.
