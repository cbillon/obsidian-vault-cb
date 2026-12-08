---
link: https://archlang.uk/
site: ArchLang
excerpt: "ArchLang is an open-source (MIT) language for floor plans: write .arch
  source and compile it to SVG, DXF or PDF, with linting and geometric checks."
slurped: 2026-12-04T08:01
title: ArchLang — floor plans as code, compiled to SVG, DXF and PDF
---

## Same source, plan and 3D preview

The 3D preview is extruded from the same .arch file by the separate archlang-3d package, and checked against the plan: every 3D element comes from the plan's elements, and every solid is closed.

![The plan: furnished-flat.arch, compiled to SVG.](https://archlang.uk/examples/furnished-flat.svg)

The plan · furnished-flat.arch

![The 3D preview of furnished-flat.arch, from the same source as the plan.](https://archlang.uk/3d/furnished-flat.poster.png)

The 3D preview · its drafting-order replay

3D preview: walls, openings, floors, stairs, furniture, outdoor surfaces and fences in plain colours; the ground is the viewer's, not part of the building and not in the file; no pitched roofs or balcony railings yet, and no sections, elevations or BIM.

[Open in Playground (3D) ↗](https://playground.archlang.uk/#z=rVrrjhpHFv7PUxzN_LAtAW6uc1ESaZLgjbWzdjS2V8r-gaL7QNdOUcVWVQ_DRpHyEPsM-2B5kt1zqvoCA4ydhD8Gpuurc_nOFZ_Dxxzhzae7d28_frqbwEKJpcvlGn779T8gwG9MZ46ZNWZFf_JtWBRWS5djBhvpc_A5wiY3CsFtV3OjIBVeKLMssNs6b53D5AHtFozP0QI-itVaIWRWbBwIWMhHX1gEY-kekBrWwjmpl134mEsHRiNIBzlahAU9lIezunUeb3P03cqhekB3DT6X1m87KJe5B7Pg5_nDtuNzi1jLlsG91Jlrg0itcQ6EUrCQD9g6B6kzYyxkZiWkdvByLnzehnvp0xz168JLJf22DdEobVDyQerl60xqqZdtMIuFTPH1Srr0VRfeelJAtM6fGBKsYJv4XGgQ4HKzCXjOsNwpSiX1EoymRzzoYjVHS2j01ze379_ftc7h5m5y0wZtfDhTqncNyGZfS0wx2E86cGaFG_4gwKJQbN-NKVQGS9MGoTNCaZ2DktqHuzZ0tRNbOgydDmgTMRfKCO9IW5DewUYo1Ya5SO_Jaz6oEPSZK0Pfkg3IsG1AOiggVSis0Cm7PzVKyQxd4JTQW5-zNUmmmbBpDg9CyUx4hE7HeStTPyP5CEQHor0xBVlT6qUDb0jBjMUjSZwpbIo7Jqev1zIl_l3zeYBeF969h9ubbye3H7pwE6hW0loutbHoYKbEHNWMw4O5b2xGl6U5_TFDl1o5x5evZiQ7wwKQg0gwQOWQT0YnG6224PHRE_c9UZ7upCdTs0IHC2tWlSldl-H6Xfjb-w8f4ce3k-8mH-C7m7u7n0juD2__MenCTCyJtp49Al_J7Bv47df_EvxXhPHNDLy4R7dLl0rOhTF-baX28FLAwspsycQZJwkIZfQyaEzI8y2MRwlkiOtX7KUMrXyIwNZ44aXRFWypRqCJMxz73nMYcly1QcBaEcUzoIDjMCFYQYEWWCG9KwFzFNncCJuF8ECwHPIsmbAIG0voms-ZwlN8Sb1UCLnQWSc1q3VBl4eY6paoM7NYOAzECnESSIIpvnDw3eTdx7sJKKEzt28NW-ioVtSHvilhCS3KI4j4Dv9VIPN-ASlqb9GFEBYOUmM1WleJ9J4JkiMsLGLHeaEzYgfL5CoO3nacWYg2CLtKcyFtG1KzWCCCF3OFbQi5KX6qxSJV2pChuy_TFsTjayW0b4Mtlm1YS6EN-0KZQi_R8rUZpkpwJpk5-W-cVbBzTEXhMLhMm2AfX6agMhAoQ6BSMGNDzgJDZhmufT4Lyg-68PGHCdx9-gu8_QA37-DTu-8nd7c3P5VJdSPUPTIBmmFtTUFKxfiKdirtVspoNEhKwNIhiWge0Cqxho2wbKeYCCGVNi0UM5nynck6C6kUcMVAB9J34a5Yukp10gVBrEpqxBLVZkqGZFJogvg_ycmGlTFy3O7QViwo_aZC10aFXGYZaoo7qnjBRkOy0d1kUuaCm7sJvP_75O6Hyc33VT6vUkqZxkOKhUxwETeFV1LjdUz9_LJCLxFyYzJwlN3JQEEjbx4QRKg2TqyIwxQybf5iJa01tn56LpzUIHwJ--RQKSFzJBVzqdGH43SrQr30eVXHRUxqlJnZbpXZ5yQUO6zwTF2MqSOYd47KbMjhqdAUZrHWRJIYh7AW0rqKDxVL9mhBLpsXHgqt5H240BYN7zlP7DBz50WqkIuQYJa2q6AQlUNNtuVaLpSqmwC2Q6Glf-Gg0BlaJzOkXkj4svCHViuTiwVaTiJz9BtE3bQx9VLcxgULyxAu-TZUGDIQmYJ50chYPt4iUl8IpbYxQ3dbfODsTdX2vVHCn8HPLWBRHaxWLYCllRmMkhbAWqzRws0A1sZ6K6RvAbhUKITeNT-gjfU5FOsWQCZXDkThQwwKpfjZHLNCxZrXakEwi8y-3kzDUcBHj1YaS-rK9F6jc9BPEvgZXibt5BW8vBwm_OaXndNMoZOny3PhTS-5TJ6AOFM8K0I8eAJlg8-JEuRoHN85fy_pOKyF9ZLzU32-F86PkqgKvxmNn8pArexnYAwaugwOqJILpab6FEx5fcA4JApjuNMY44Yc4wNyUJ9wWp3BuDoa3h90DbUfp3HGtQjhfdNH3LnI7Gs7VfIBOT_56M3wonIJZNlHsgRwOwlntzxFwGv4nmv1GRRUYsJssYNahiuhlj4uUQfDJHkkH5Wofw0Pn0H5YtQIsQMbyVDDBlfXsL0G7KcwBJ3tIJAPa3WDl0vBLhmhXyP8IJSqpSoFy0MGqDHnmPVqzGDyStlxkjwOkxrz2zhd9c6amHHm2oftl7ANUjBs__IIbP952MAchm1wJMAm-7DC508tQBDEIh5BZfZ1Nl1Yoz11LFX-Eh7GZMqNzHwOV0kCVOYQNApLrY714LjgSxrEgmNaAOc86AdGBXyu7bGY00MvKmoANpooKmF1Cx_k4fNhzGPo8txLat2LZVgLxLvIQC8cmDUSs19BZpAbQchMMVfIUyNkZqMrQbo7FghxxBaIuUZ4GPa-wAKEsAMZ2L4HObqoIC-fhSSEHchA1RqSLUuInw1JCPuQ_SeQo-EXSEkIu5BM0adSfgEkMRRKb1bsZchYlYSH3riCpLDn4kWLlU14MNRx4WEwqJ8bJsmxx8Y0azbgdh8LxZRuvTyFVj02HCQn0EKBFx7641No1WPD4WjnMY6HTqcDeymdvvtdryp2qdukBk1Xs9B1aHsbw17VU4eZMIw-YeCJAS182dkycOwrheWmf4V6fzPF7bKTRtf9emMYouRAA5YVYekWmvcuQ8fll2ouO-I2hefBMBKVgyLBtWGTyzQv-9W6Z89lhlWyYcViV9ucmOhW3k7yUpGsVb0oJfcpI4cKElLyRZI89imcpK6TRA3gH6bU4EaA5lqlZGaYY6gtOIZBok5VQ4gBtQsDliIIwZVxlCRhaYLE4SNYwc3T6GYPL6-SpH3RUKjHTcVRWcrtQC0LC9OratRVkjxejipJro4qVehpuQtgoN7VKGn3RpVSFAePF8nzSLxnaPqIQrPdMA_V-PGeRudwE5cSqbBWoqPtV2OzWy-xjIZ1YdfGhWGvptO8mrUZb2dpVq72hKed8youSMN6ixancbe1u9Ti0FiItCbpPW7DhorzJu0KflQipfXWlrdQtDi-x0hjo8uVbBzWd6kctG1SeZS0B_1k1-C94QFDOfnYcVjmxsfA1bgWom9Wq7CILcdsIux1DNf90s8dnjeMTJ_Lol_WAlrec2vEE2ncUzT1CHuoBoP7ROHBuGIgCfl4IpysyKTwxh4KSU7vMSI5w9cQVUqO_fB1vX-0hW7s4Rp7vRDhjH04JzcDs-B9-fOZYtQfJUHTYZPYdUNeg8bvpk7q-9Og1GUexwkrG_gc4S5GJ3C4PEx5J_SHcDLp8g2tnuxzOBejU3rF7fRhvUKn_CQ9H8Ip1mu003L5dBLnpJ1XMrVmI6KtT-H0T_o9rGWbwT66TJI2zQ9lkFBSvNrHqDgeh7Pf3W4cpHjtsSPKlYFX5aDYIDccb7cVwimIUXIUQolCZ3YbYmIPglv60lODoxAb4dFOc6R_TkEQ9xoQlXWrIRP-ROuGQYg3GIeSWsWcq14lVRwWagxN_Vfo9k5iXFz1R38Uo5f0L0ZHMDbCZtbM8amT48DRjIIjGA9CE4MPECUueSpBLo6DZBadO5hl9kAGlJQbIE983f8zfV1eflA7UWe__lVTqv6uaujuj2IQfjPzhZzRjx3ZYcDw6880tIfchw1HSfuyzjllH7bX0D0Bmhtz73JUi2ckG_R2ZKlNThbo_PHXbgnMzYZb1QPWrlNGWbTigNvQiX_GOJ3TL6ra8OR4_FXk9x7fpM9XuKt-clx4n_tivn88TK_l7cPjussM_TO3X46O3l52Rifbl35_FDd6o2d6os-Bu0zKFmt0qMVqAXjpFcLPsLbmn5j6pz9t8Fw6nW_h7Mam-a2gdSz_14OzftIfd5LLTn98Br-0fmn9Dw&3d) · [What the 3D preview shows →](https://archlang.uk/3d)

## Why use it

### Exact.

Areas and reachability are computed, not estimated; the same text gives the same drawing, byte for byte.

![Laneway House, compiled with its dimensions](https://archlang.uk/examples/laneway-house.svg)

describe() on laneway-house.arch
|Room|Area|Net|Reachable|
|---|---|---|---|
|Living / Kitchen|27.3 m²|25.52 m²|yes|
|Bath|8.25 m²|7.4 m²|yes|
|Bedroom|13.2 m²|12.13 m²|yes|

### Change one line, see what moved.

Edit a number and only what depends on it moves; `impact --lock` proves the rest didn't.

![knob-flat.arch with BEDROOM = 3300](https://archlang.uk/examples/knob-flat.svg)`BEDROOM = 3300`

![knob-flat.arch with BEDROOM = 3900](https://archlang.uk/home/knob-flat.BEDROOM-3900.svg)`BEDROOM = 3900`

`impact`: 8 elements moved, 8 held. `--lock r_live,r_hall,d_front`: nothing locked moved.

### It checks itself.

An unreachable room or an opening off its wall comes back as a message with a code and a fix your AI can apply; checks other than reachability and area are advisory.

[The checks →](https://archlang.uk/analysis) · [Error codes →](https://archlang.uk/errors)

![knob-flat.arch without its line window on r_bed.top: the compiler raises W_BEDROOM_NO_WINDOW, and the site highlights the room it names](https://archlang.uk/home/knob-flat.W_BEDROOM_NO_WINDOW.raised.svg)raised

![knob-flat.arch as it is: W_BEDROOM_NO_WINDOW is not raised](https://archlang.uk/home/knob-flat.W_BEDROOM_NO_WINDOW.cleared.svg)cleared

`W_BEDROOM_NO_WINDOW` Bedroom "Bedroom" has no window.  
Fix: Add a `window` on an exterior wall of the room.

### What writing it as a language gives you

Rooms, walls, doors and windows have names, so the compiler can measure each room and check how the rooms connect. Some mistakes — an unreachable room, an opening off its wall — come back as a message with a code that points at the exact place in the text, often with a fix your AI can apply; other checks are advisory. The same text gives the same bytes every time, and `impact` shows which parts of the drawing a change moved.

## How it works

1. ### Ask your AI
    
    Describe the plan in a sentence or a paragraph: the rooms, their sizes, what opens onto what.
    
2. ### It writes ArchLang and checks it
    
    Your AI writes a short text file, compiles it, reads the areas and messages the compiler returns, and fixes what they point at.
    
3. ### SVG, PDF, DXF or PNG
    
    A dimensioned drawing in SVG, PDF or DXF, or PNG with one optional download; the same text gives the same file every time.
    

**Ask ChatGPT.** Add the ArchLang app in ChatGPT, then describe the plan you want. ChatGPT writes ArchLang, the compiler draws the plan and reports what is wrong, and ChatGPT can fix it from that message. Nothing to install; you need a ChatGPT account.

[ArchLang app in ChatGPT ↗](https://chatgpt.com/plugins/plugin_asdk_app_6acf8381cca08191bfb3eb7305fb6970)no install

Then ask, for example:

```
Draw a two-bedroom flat of about 75 m² as an ArchLang plan, and check it.
```

What comes back: the compiled plan, each room labelled with its area, and any problems the compiler found.

Every way in, one screen each: [Get a floor plan from your AI](https://archlang.uk/start).

![](https://archlang.uk/home/knob-flat.W_BEDROOM_NO_WINDOW.cleared.svg)[](https://youtu.be/oCg3tBTlVvI)

ArchLang, from plan to 3D — a floor plan that checks itself, then stands up · [watch on YouTube ↗](https://youtu.be/oCg3tBTlVvI) · the player loads from YouTube when you press play.

## Plans written in ArchLang

Selected examples, not a benchmark. Every one is a text file in the repository; [all the examples](https://archlang.uk/examples) · [plans written by AI agents](https://archlang.uk/gallery).

- A two-bedroom flat with every room furnished, each piece standing against its wall.
    
    furnished-flat.arch · 7 rooms · 83.64 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/furnished-flat.html)
    
- A suburban bungalow with the street to the south and the garden to the north.
    
    bungalow.arch · 8 rooms · 94.19 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/bungalow.html)
    
- A single-storey house whose rooms ring an open courtyard.
    
    courtyard-house.arch · 11 rooms · 144.83 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/courtyard-house.html)
    
- The ground floor of a two-storey villa with an attached garage.
    
    hillside-villa.arch · 11 rooms · 176.98 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/hillside-villa.html)
    
- A neighbourhood cafe: a dining room for eighteen, a servery, a kitchen, a store and a WC.
    
    corner-cafe.arch · 6 rooms · 142.33 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/corner-cafe.html)
    
- A public library around a circular reading room, issued with its room schedule and legend.
    
    library.arch · 14 rooms · 1478.08 m² (net)
    
    [Plan and source →](https://playground.archlang.uk/examples/library.html)
    

3D preview: walls, openings, floors, stairs, furniture, outdoor surfaces and fences in plain colours; the ground is the viewer's, not part of the building and not in the file; no pitched roofs or balcony railings yet, and no sections, elevations or BIM.

## What it is, and what it isn't

|What it is|What it isn't|
|---|---|
|A text language for floor plans: rooms, walls, doors, windows and furniture in millimetres, in a file you can diff.|Not CAD software: the compiler draws plans, and the 3D preview is a separate package's 3D preview in plain colours. Heights draw nothing in the plan; there are no sections or elevations.|
|A 3D preview from the same source (the separate archlang-3d package): walls, openings, floors, stairs, furniture, outdoor surfaces and fences in plain colours, on a ground the viewer draws.|Not a renderer, not BIM: no pitched roofs or balcony railings yet, no sections or elevations.|
|A compiler from that text to SVG, PDF and DXF offline; PNG with one optional download. The same text gives the same bytes.|Not a CAD interchange tool: DXF is a one-way export. There is no DXF or DWG import.|
|A checker: describe reports areas and reachability, and lint returns messages, each with a code and, where there is one, a fix.|Not a permit or compliance product: every check other than reachability and area is advisory.|
|The format an agent emits when it needs a floor plan: a CLI with JSON output, an MCP server and a skill.|Not an image reader: your AI reads a photo or a PDF and writes ArchLang from it.|
|Open: MIT licensed, zero runtime dependencies, and it runs in Node, in the browser and in CI.|Not BIM: there is no IFC import or export.|
|Explicit about edits: finish fills what a plan left empty, and runs when you ask it to.|Not a layout solver: the compiler draws what the source says. No optimiser, no auto-layout.|

**Limits.** Plan drawings only (no 3D in the core, no BIM/IFC, not permit drawings); it does not read images (your AI can: [/from-an-image](https://archlang.uk/from-an-image)); clearances are advisory.

[Starting from a photo or a PDF](https://archlang.uk/from-an-image) · [Change one room, keep the rest](https://archlang.uk/edit-one-room) · [How it compares with Mermaid](https://archlang.uk/vs-mermaid)

describe() & lint

## Reads its own plans

A plan compiles to a drawing and to _facts_: `describe()` returns rooms, areas, adjacency and an access graph, and `lint()` says what is wrong. An agent reads them without an image.

GARDEN LOFT · A-201 · SCALE 1:50

Living / Kitchen 21.0 m² Bedroom 9.0 m² Bath 5.0 m² 2850 900 1050 600 1800 4200 2800 7200 3000 1400 800 3200 1800 5200 1600 1800 2100 1200 500 4200 2800 7200 100 200 N 02 m PROJECTGarden LoftDRAWN BYArchLangDATE2026-08-16SCALE1:50

[garden-loft.archOpen in Playground ↗](https://playground.archlang.uk/#z=nZbfbts2FMbv9RQf7IumqJPRbpymHXLRrkNRLOjFWmzYlUOJRxYXiTTI48hZEWAPsSfZI-xR9iQDSVm23CbZ5hsLEvk73zk8fzjGazyfo_nrTyylU2RQ25Lx9-9_gCvCqpYmPihbeFS2IazkkuBIKg_NHrY1KGXBHqWzzUk2zsZ4S7XOyUmm-jbu9o2sa_KceK11XOHt9x-_-_H9m_cf3r0CV44IztrGT-AtrhT5wumcjp5ePfHxQzYGy7wmlMGqNpDIpVHIyWtFSaOTrTbLCfI1QwaNNayh6IzEteaiIgO3Nmg1V5BoZV1nY-RUaaOgeRKhXKXvSVSpN7x25MM3Za2DNmxBN-Ruo64TXPlC1oTpq7m4gvbZGNIYy5K1NajIEY44_mkPY3G1kityV8hrW1w_naCtdFGFb20lg-yW8hTjVhr2ITaUjVHIVeR5eeujKQTng9cff3qHqMCDbYQEccjtBpoDVzm7WpGKwk_wwXKlzTLEKIS0ohgFj0I6p8lDorDWKW0kp8jZFRltlh7SEVbaGFLBkIyBlLU1S0gY2ZCKpKArG_dhgyNv6xuCXEptPAeL2sXIwbre_vYMuKLmJItZMnqX8vHSljzC5wxYm3D0TZMBS6cV5iIDdsHPABMza73KAKUbD7kOSus6y5DMaHXRLtIq2jA5bR3AlS6uDXmPmRD4jCMxEU9x9EKI-HA32EzSMx7avN2WHuZCfIHwdv2Y_bTtfkRLj6hIEu6xv9Im1LFjHXNqt3maNp_OOhfiw9cQsUoeRTyf7bxIz3fhJOLha3XhFrUOmcGd3PTz-jdC2L4JhlHLnGqMLvVNyNpv8EMq4xHWnjzq9Lqr7QE7J4XI3nqzZc_OhdgEOVv2G1Jh2wj9L7Lz9HoIDX730OTTDjo934NKrvaIPVRyFWKQWom6UItGagNrsM0LyYjiWq24wkshEOqVYEg6eJaO4UObS40oxXAAjI4nYDxoyZie9cDzHlhTyRiyclJDVHB3iDqdfgXl9LI6kLV1tNVG2TZBUtYGB3d6pqdCHCxL9SkZs9PdsvP7l52J3bLZF8v6qM53y86ECNrKtTM6tCmUTqsldQe1bVUx3TvVtiw9MYKgMHz6sO8Qnu3NlvAQYvpCiHsQXRovvDbXDyFCst2DKOzaMLnHVUwPEGN8qqgbsZ6lUR6fXr-5_H7xS1gWZnts1inoAfjEoyDDjmptaIKiDvlpyzTvbSm_jdcDbm2EF5XULs0QaYrKOkrTy8smTIDbSTcYtPEUtslr2rMaZT1JdwOu6BZNiHWc0ppPMqAm7uVebHNq9_ItLkIlDSKl1QUvlA6zrXO7D0cnEWxXSVDPjrU-fS4ENj26K_hPgTEapoQtJfAlN7fMtjmOBVjWa191VgI3WXgpxOZ83jeTj7aUQ3Qs8g6dOt0AnQpynz3r2XMhNjMxaH9DtrM5fY3NdpU0x98-fDrfwoUQm1DcW_jP0qnAOwhMZVtynYXYUncWkvTeQMSGcByeX1tgF4E9RooA9kWmkSLE5sUBI5dem3sZgyhGxpkQm9P5kBEzG_8meY4x38ZpnsZbuDnH_OsS8X-Cn_W5-Az_yULXLB5qNX3enHYnu2saGcCaa8JnrJz9lQo-uLSFC7lZ5LcYvXZFdSnNcgQV7pWjmZidHYvz4-nZCHfZXfYP)

Room schedule← describe()

|Room|Use|Area|Adj.|
|---|---|---|---|
|Living / Kitchen|living, kitchen|21 m²|2|
|Bedroom|bedroom|8.96 m²|2|
|Bath|bath|5.04 m²|2|
|Total|3 rooms|35 m²|7|

3 doors · 4 windows · an entrance · every room reachable

// built for agents

## An interface, not just an image.

Every `archlang` command takes `--json` and returns a deterministic exit code; `archlang context` prints the language, the workflow and the error catalog as one bundle for a system prompt (`llms-full.txt`); and `SKILL.md` is the write → compile → describe → repair loop an agent follows.