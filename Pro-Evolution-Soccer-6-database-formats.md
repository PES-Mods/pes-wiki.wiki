This page describes the PC database resources in `0_text.afs` and the raw PC option file, `KONAMI-WIN32PES6OPT`.

All integers are little-endian. AFS indices, child indices, record indices and roster slots are zero-based. Byte offsets in structure tables are relative to the start of that structure. Option-file offsets refer to the fully decoded file. Executable addresses refer to the supplied 32-bit PES 6 build at image base `0x400000`.

`u8`, `u16` and `u32` denote unsigned integers of 1, 2 and 4 bytes. Unknown fields have an established location and storage size, but an unassigned meaning in this reference. Preserve their values when editing a file.

## Database organization

Seven resources are PES chunk directories. Index 58 is a raw player-name license table. The extracted files are named `file_00049.bin`, etc. The semantic labels below describe their contents; the supplied containers and resource-ID registry do not establish their original internal filenames. Familiar PES 5 filenames are provided as counterparts, rather than confirmed PES 6 filenames.

| AFS index | Resource ID | Contents / descriptive label | PES 5 counterpart | Children |
| ---: | --- | --- | --- | ---: |
| 49 | `0x10031` | Team properties | `teams_db.bin` | 6 |
| 50 | `0x10032` | Boot data | `boots.bin` | 1 |
| 51 | `0x10033` | Uniform bundles | `uni_db.bin` | 7 |
| 54 | `0x10036` | Alternate player database, with Japanese names | Player database family | 7 |
| 55 | `0x10037` | Main player database and rosters | `players_db.bin` | 7 |
| 56 | `0x10038` | Additional players and roster data | Occupies the corresponding position of `empty_db_file.bin`, but is populated | 3 |
| 57 | `0x10039` | Formation defaults | `formation.bin` | 9 |
| 58 | `0x1003A` | Player name and commentary variants | `pd_data_license.bin` | Raw table |

The resource registry at `0xB99634`, used by `0x864E70`, contains indices **55, 57, 56, 51, 50 and 49**, in that order. The load callback at `0x864D70` distributes children to registered destinations. Index 54 is not selected by this registry. Its presence does not establish that it supplies the ordinary PC database.

In the supplied option file, index 55 child 0 is an exact match for the first 4,784 main player records. Its roster and shirt-number children also match their corresponding save prefixes. Index 54 contains 4,848 player records with Japanese names. Its precise role and any other selection path remain unresolved.

### Differences from PES 5

| Item | PES 5 | PES 6 |
| --- | --- | --- |
| Main database source | Index 22 | Index 55 in the ordinary resource registry; alternate data at 54 |
| Default main player records | 4,896 | 4,784 in index 55 |
| Player record | 124 bytes | 124 bytes, with a different packed field layout |
| Option main / created-player capacity | 5,000 / 184 | 5,000 / 184 |
| Ordinary club records | 138 x 140 bytes | 140 x 88 bytes |
| Editable formation | 628 bytes | 364 bytes |
| Formation configuration | 171 bytes | 82 bytes |
| Compact formation | 63 bytes | 52 bytes |
| National / club uniform bundle | 352 / 544 bytes | 352 / 544 bytes |
| Uniform resource children | 5 | 7 |
| Additional-player resource | Three empty children | 391 player records, IDs and shirt numbers |
| Name license table | 207 x 128-byte entries in the supplied file | 93 x 128-byte entries |
| Raw PC option-file size | 1,250,304 bytes | 1,191,936 bytes |
| Option inner key / XOR constant | 367 entries / `0x6C371625` | 446 bytes / `0x7AB3684C` |

Matching record sizes do not imply matching bit positions. For example, PES 6 stores the 26 ordinary numeric player ratings in seven-bit portions of individual bytes; the PES 5 packing combines several ratings across bytes.

### Team and player identifiers

| Data | Identifier range / selection |
| --- | --- |
| Ordinary national uniform bundle | Team IDs 0-63; `352 * team_id` |
| Ordinary club identity record | Team IDs 64-203; `88 * (team_id - 64)` |
| Ordinary club uniform bundle | Team IDs 64-203; `544 * (team_id - 64)` |
| Ordinary editable formation | Team IDs 0-203; `364 * team_id` |
| Main player table | Player IDs 0-4,999 select records directly |
| Serialized default player prefix | Index 55 contains IDs 0-4,783 |
| Additional player table | IDs 6,000-6,390; `124 * (player_id - 6000)` |
| Created-player table | IDs `0x8000`-`0x80B7`; `124 * (player_id - 0x8000)` |

Special teams 294 and 295 use separate Master League objects. Other uniform and formation groups have their own mappings below. Player ID 0 is used as an empty/fallback roster value. A blank stored name by itself does not establish that a player record is unused: names can come from index 58.

Roster-group indices and the editor's display-list indices are not interchangeable with game team IDs. For example, the unofficial editor's ordinary club squad indices begin at 73, while ordinary club game team IDs begin at 64.

## PES chunk container

### Chunk header

Each chunk begins with a 32-byte header.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 2 | Type: `0x0600` directory; `0x0000` file |
| 2 | 1 | Compression: 0 raw; 1 zlib |
| 3 | 1 | Unknown |
| 4 | 4 | Stored payload length, excluding the header |
| 8 | 4 | Decompressed length for a compressed payload |
| 12 | 4 | Unknown |
| 16 | 16 | Scrambling/checksum parameters; zero in the supplied database resources |
| 32 | Variable | Payload |

The directory payload begins with a u32 child count and a u32 offset to the child-offset array. The supplied array starts at payload offset 8 and contains one u32 offset per child. Child offsets are relative to the directory payload, not the beginning of the enclosing file. Zero denotes an absent child.

The seven supplied database directories are uncompressed and contain separately compressed file children. The child count is **40 in total**. Decompressed child lengths must match their headers. Alignment bytes after a compressed stream are outside that stream. The exporter rejects scrambled chunks, unknown compression modes and invalid zlib data.

## Index 49: team properties

| Child | Decompressed size | Layout | Meaning |
| ---: | ---: | --- | --- |
| 0 | 1,184 | 296 x 4 bytes | Default background color; three RGB bytes and one unresolved byte |
| 1 | 296 | 296 x u8 | Two four-bit palette indices per team |
| 2 | 296 | 296 x u8 | Default stadium IDs |
| 3 | 1,184 | 296 x u32 | Property/lookup indices |
| 4 | 1,160 | 290 x u32 | Unknown property values |
| 5 | 296 | 296 x u8 | Unknown property values |

The tables are loaded into distinct runtime arrays by `0x860990`. Club accessors use the palette byte at club-record offset 80 and the stadium byte at offset 81, with defaults supplied by these arrays. The palette setter `0x863390` updates the edited flag at offset 82.

The capacity of most tables is 296 entries. Child 4 has only 290 entries and must not be expanded merely to match the other tables. Table capacity is not a list of playable teams. Club names are supplied separately through executable/localized name lookups and option-file club records.

## Index 50: boot data

Child 0 decompresses to **828 bytes**. Its supplied contents match decoded option-file bytes **657,116-657,943** exactly. Individual element meanings and record boundaries remain unresolved, so the CSV exposes a byte stream with one stored value per row.

## Index 51: uniforms

| Child | Decompressed size | Layout | Game team mapping |
| ---: | ---: | --- | --- |
| 0 | 22,528 | 64 x 352-byte bundles | 0-63 |
| 1 | 76,160 | 140 x 544-byte bundles | 64-203 |
| 2 | 5,984 | 17 x 352-byte bundles | 204-220 |
| 3 | 5,632 | 16 x 352-byte bundles | 254-269 |
| 4 | 496 | 2 x 248-byte bundles | 272-273 |
| 5 | 17,952 | 33 x 544-byte bundles | 221-253 |
| 6 | 1,088 | 2 x 544-byte bundles | 270-271 |

The additional groups have distinct runtime banks. They are not consecutive extensions of the two ordinary uniform regions in the option file. Accessors `0x864EF0`, `0x864FB0`, `0x865100` and `0x865240` select the appropriate bank.

### Uniform bundle

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 248 | Four 62-byte strip records |
| 248 | 8 | Two four-byte metadata values; semantics unresolved |
| 256 | 96 | Four 24-byte logo-setting records |
| 352 | 192 | Club bundles only: four unresolved 48-byte records |

A national bundle ends at byte 352; a club bundle ends at byte 544. The two special 248-byte bundles contain only the four strip records.

`0x865240` selects a strip at `bundle + 62 * variant`, for variant 0-3. `0x865380` selects logo settings at `bundle + 256 + 24 * variant`. `0x865430` selects club-only extra data at `bundle + 352 + 48 * variant`.

### Strip and logo records

| Strip byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 42 | 21 stored u16 color values |
| 42 | 18 | Style/control bytes; individual meanings unresolved in this layout |
| 60 | 1 | Model code |
| 61 | 1 | Unknown |

The individual color roles and the style bytes are kept separate from any PES 5 interpretation. Model access in the supplied PES 6 editor uses strip offset 60. The game also tests strip bytes 58 and 59 through separate accessors; their complete semantics remain unresolved.

Within each 24-byte logo record, byte 2 selects whether the logo is used and byte 3 stores the logo-slot code. Bytes 0-1 and 4-23 remain unresolved. All unknown bytes appear individually in the CSVs.

## Indices 54 and 55: player databases

| Child | Index 54 size | Index 55 size | Layout / contents |
| ---: | ---: | ---: | --- |
| 0 | 601,152 | 593,216 | 4,848 / 4,784 x 124-byte player records |
| 1 | 3,404 | 3,358 | National/special roster player IDs, u16 |
| 2 | 9,280 | 9,472 | Club/other roster player IDs, u16 |
| 3 | 1,702 | 1,472 | National roster shirt-number codes, u8 |
| 4 | 4,640 | 4,736 | Club/other roster shirt-number codes, u8 |
| 5 | 64 | 64 | 32 x u16; all zero in both supplied resources; purpose unresolved |
| 6 | 19,348 | 19,132 | 4,837 / 4,783 x packed four-byte economy entries |

Index 55 is selected by the ordinary registry. Index 54 has a compatible player-record envelope and Japanese name strings, but its selection and precise role remain unresolved. Its differing roster counts must be preserved. Neither resource should be silently substituted for the other.

### Roster and shirt-number tables

Player IDs and shirt numbers are stored in separate parallel arrays. Shirt numbers use stored codes: ordinary codes are displayed with one added. The CSV retains the stored code. The unsigned value 255 represents an unavailable/empty number in roster handling.

In index 55, child 1 contains **1,679 u16 slots**, equivalent to 73 groups of 23. Child 2 contains **4,736 u16 slots**, equivalent to 148 groups of 32. These capacities include special or additional groups and do not mean that all groups are ordinary selectable teams.

Child 3 contains only **1,472 bytes**, or 64 groups of 23. The option file's corresponding region has **1,679 bytes**. The extra **207 bytes** are part of option-file state; they are not present in this child. Child 4 supplies all 4,736 club/other shirt-number codes. Do not pair child 3 and child 1 by assuming equal serialized lengths.

Both child-5 payloads are all zero. Their similarity to PES 5's 32-word list does not identify a purpose or establish a player-ID interpretation for the PES 6 values.

### Child 6: Master League economy defaults

The load path at `0x6AF6B0` registers index 55 child 6 at **Master League bank +400,264** when selector `0x662420` returns 2. Getter `0x68AEA0` returns `bank + 400260 + 4 * player_id`. Therefore, index 55 child-6 row 0 belongs to player ID 1, and row 4,782 belongs to player ID 4,783. Player IDs are implicit and are not extra CSV fields.

The destination is a runtime Master League bank, not a decoded offset in the ordinary option file.

| Byte offset | First bit | Bit count | Meaning | Possible stored values |
| ---: | ---: | ---: | --- | --- |
| 0 | 0 | 7 | Valuation coefficient | 0-127 |
| 0 | 7 | 2 | Economy category; exact labels unresolved | 0-3 |
| 1 | 1 | 1 | Valuation adjustment is positive | 0 subtract; 1 add |
| 1 | 2 | 11 | Valuation adjustment magnitude | 0-2,047 |
| 2 | 5 | 11 | Unknown | 0-2,047 |

`0x6B05B0` caches the coefficient and category. `0x68AFF0` uses the coefficient in a valuation calculation and applies the signed correction. `0x6B03A0` updates that correction. The coefficient is not a final stored salary or transfer-fee amount. The exact category labels remain unresolved.

Index 54's child 6 has only 4,837 words despite having 4,848 player records. The exporter preserves its actual count and packed fields. The active-registry player-ID mapping above is confirmed for index 55; an index-54 loading path has not been established.

## Index 56: additional players

| Child | Decompressed size | Layout |
| ---: | ---: | --- |
| 0 | 48,484 | 391 x 124-byte player records |
| 1 | 782 | 391 x u16 player IDs |
| 2 | 391 | 391 x u8 shirt-number codes |

The ID list is exactly **6,000 through 6,390**, in order. `0x6AEEC0` selects child-0 records by `player_id - 6000`. The main record selector `0x861B90` admits this range when the mode selector returns 1. Loader `0x6AEE20` registers children 0-2 in destination slots 16-18.

There are 17 groups of 23 entries by size. The table's player-ID mapping and storage are established; the full in-game identities and feature labels of these groups remain unresolved. The resource is populated and must not be described or exported as an empty database.

## Player record

Record size: **124 bytes**. The main option table reserves 5,000 records, while the created-player table reserves 184. The default resources serialize their own measured prefixes.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 32 | UTF-16LE player-name slot |
| 32 | 16 | Name-on-strip byte-string slot |
| 48 | 2 | Commentary-name ID; `0xFFFF` requests fallback |
| 50 | 1 | Name edit flags in bits 0-2; other bits unresolved |
| 51 | 1 | License-name variant selector |
| 52 | 36 | Packed parameters: abilities, positions, motions and other values |
| 88 | 36 | Packed appearance, demographics and other values |

The two strings are stored values. The exporter leaves an empty stored string empty; it does not join in a display name from the license table. Player-name accessors can use index 58 when the first stored UTF-16 code unit is zero. Commentary ID `0xFFFF` similarly selects a fallback path.

Parameter pointers returned by `0x862180` and `0x862440` start at **record +52**. The numeric getter `0xB0FE60` reads the 26 seven-bit ability values. `0x848FB0` adds one to the stored three-bit condition and weak-foot ratings for display. The setter `0x857520` masks the stored field width; it does not establish the editor's allowed menu limits.

Nationality is **nine bits at byte 112, bit 0**. Getter `0x8621E0` reads parameter dword 15 and retains its low nine bits. The seven-bit read in the supplied unofficial editor is incomplete. Age follows at byte 113, bit 1, with five bits. The exporter uses the game getter's nine-bit nationality width.

### Complete physical field map

The table covers every bit in the record. **First bit** is the starting bit within the byte; bit 0 is least significant. A field continues into the next byte after bit 7. Rows are ordered by byte offset and first bit. Meanings use game menu wording and descriptive labels; they are not original field symbols recovered from the executable.

The possible-value column gives **storage capacity**, except for string slots. It does not claim that every code is a valid menu choice. Observed values come from index 55 child 0, including record 0. Min-max intervals are accompanied by the actual distinct count and do not imply that every intervening value occurs. Detailed value frequencies are in `csv/metadata/field_values.json`.

| Byte offset | First bit | Bit count | Meaning | Possible stored values | Observed defaults |
| ---: | ---: | ---: | --- | --- | --- |
| 0 | 0 | 256 | Player name | 32-byte UTF-16LE slot | 4568 distinct strings |
| 32 | 0 | 128 | Name on strip | 16-byte byte-string slot | 4070 distinct strings |
| 48 | 0 | 16 | Commentary-name ID | 0-65,535 | 8,156-65,535 (2490 distinct) |
| 50 | 0 | 1 | Name edited | 0-1 | 0 |
| 50 | 1 | 1 | Strip name edited | 0-1 | 0 |
| 50 | 2 | 1 | Commentary edited | 0-1 | 0 |
| 50 | 3 | 5 | Unknown | 0-31 | 0 |
| 51 | 0 | 8 | License-name variant selector | 0-255 | 0-2 (3 distinct) |
| 52 | 0 | 1 | Foot | 0-1 | 0-1 (2 distinct) |
| 52 | 1 | 4 | Free kick style | 0-15 | 0-9 (10 distinct) |
| 52 | 5 | 3 | Penalty style | 0-7 | 0-4 (5 distinct) |
| 53 | 0 | 2 | Dribbling style | 0-3 | 0-3 (4 distinct) |
| 53 | 2 | 2 | Drop kick style | 0-3 | 0-3 (4 distinct) |
| 53 | 4 | 4 | Registered position | 0-15 | 0-12 (12 distinct) |
| 54 | 0 | 7 | Attack | 0-127 | 15-99 (78 distinct) |
| 54 | 7 | 1 | Position goalkeeper | 0-1 | 0-1 (2 distinct) |
| 55 | 0 | 7 | Defence | 0-127 | 13-99 (81 distinct) |
| 55 | 7 | 1 | Position sweeper | 0-1 | 0-1 (2 distinct) |
| 56 | 0 | 7 | Body balance | 0-127 | 50-98 (44 distinct) |
| 56 | 7 | 1 | Position centre back | 0-1 | 0-1 (2 distinct) |
| 57 | 0 | 7 | Stamina | 0-127 | 43-98 (54 distinct) |
| 57 | 7 | 1 | Position side back | 0-1 | 0-1 (2 distinct) |
| 58 | 0 | 7 | Top speed | 0-127 | 33-99 (48 distinct) |
| 58 | 7 | 1 | Position defensive midfielder | 0-1 | 0-1 (2 distinct) |
| 59 | 0 | 7 | Acceleration | 0-127 | 41-99 (46 distinct) |
| 59 | 7 | 1 | Position wing back | 0-1 | 0-1 (2 distinct) |
| 60 | 0 | 7 | Response | 0-127 | 42-99 (50 distinct) |
| 60 | 7 | 1 | Position central midfielder | 0-1 | 0-1 (2 distinct) |
| 61 | 0 | 7 | Agility | 0-127 | 46-99 (48 distinct) |
| 61 | 7 | 1 | Position side midfielder | 0-1 | 0-1 (2 distinct) |
| 62 | 0 | 7 | Dribble accuracy | 0-127 | 25-99 (66 distinct) |
| 62 | 7 | 1 | Position attacking midfielder | 0-1 | 0-1 (2 distinct) |
| 63 | 0 | 7 | Dribble speed | 0-127 | 33-97 (62 distinct) |
| 63 | 7 | 1 | Position wing forward | 0-1 | 0-1 (2 distinct) |
| 64 | 0 | 7 | Short pass accuracy | 0-127 | 31-98 (63 distinct) |
| 64 | 7 | 1 | Position second striker | 0-1 | 0-1 (2 distinct) |
| 65 | 0 | 7 | Short pass speed | 0-127 | 40-99 (58 distinct) |
| 65 | 7 | 1 | Position centre forward | 0-1 | 0-1 (2 distinct) |
| 66 | 0 | 7 | Long pass accuracy | 0-127 | 31-99 (62 distinct) |
| 66 | 7 | 1 | Special ability: penalties | 0-1 | 0-1 (2 distinct) |
| 67 | 0 | 7 | Long pass speed | 0-127 | 35-98 (51 distinct) |
| 67 | 7 | 1 | Special ability: centre | 0-1 | 0-1 (2 distinct) |
| 68 | 0 | 7 | Shot accuracy | 0-127 | 21-98 (69 distinct) |
| 68 | 7 | 1 | Special ability: dribbling | 0-1 | 0-1 (2 distinct) |
| 69 | 0 | 7 | Shot power | 0-127 | 39-99 (50 distinct) |
| 69 | 7 | 1 | Special ability: tactical dribbling | 0-1 | 0-1 (2 distinct) |
| 70 | 0 | 7 | Shot technique | 0-127 | 23-99 (72 distinct) |
| 70 | 7 | 1 | Special ability: positioning | 0-1 | 0-1 (2 distinct) |
| 71 | 0 | 7 | Free kick accuracy | 0-127 | 28-99 (70 distinct) |
| 71 | 7 | 1 | Special ability: reaction | 0-1 | 0-1 (2 distinct) |
| 72 | 0 | 7 | Swerve | 0-127 | 28-98 (69 distinct) |
| 72 | 7 | 1 | Special ability: playmaking | 0-1 | 0-1 (2 distinct) |
| 73 | 0 | 7 | Heading | 0-127 | 27-99 (65 distinct) |
| 73 | 7 | 1 | Special ability: passing | 0-1 | 0-1 (2 distinct) |
| 74 | 0 | 7 | Jump | 0-127 | 45-99 (50 distinct) |
| 74 | 7 | 1 | Special ability: scoring | 0-1 | 0-1 (2 distinct) |
| 75 | 0 | 7 | Team work ability | 0-127 | 41-99 (53 distinct) |
| 75 | 7 | 1 | Special ability: one on one scoring | 0-1 | 0-1 (2 distinct) |
| 76 | 0 | 7 | Technique | 0-127 | 35-99 (64 distinct) |
| 76 | 7 | 1 | Special ability: post player | 0-1 | 0-1 (2 distinct) |
| 77 | 0 | 7 | Aggression | 0-127 | 28-99 (61 distinct) |
| 77 | 7 | 1 | Special ability: lines | 0-1 | 0-1 (2 distinct) |
| 78 | 0 | 7 | Mentality | 0-127 | 44-98 (48 distinct) |
| 78 | 7 | 1 | Special ability: middle shooting | 0-1 | 0-1 (2 distinct) |
| 79 | 0 | 7 | Goal keeping skills | 0-127 | 50-98 (33 distinct) |
| 79 | 7 | 1 | Special ability: side | 0-1 | 0-1 (2 distinct) |
| 80 | 0 | 3 | Consistency code | 0-7 | 1-7 (7 distinct) |
| 80 | 3 | 3 | Weak foot frequency code | 0-7 | 0-7 (8 distinct) |
| 80 | 6 | 2 | Injury tolerance | 0-3 | 0-2 (3 distinct) |
| 81 | 0 | 3 | Condition/fitness code | 0-7 | 1-7 (7 distinct) |
| 81 | 3 | 3 | Weak foot accuracy code | 0-7 | 1-7 (7 distinct) |
| 81 | 6 | 2 | Favourite side | 0-3 | 0-2 (3 distinct) |
| 82 | 0 | 1 | Special ability: one touch pass | 0-1 | 0-1 (2 distinct) |
| 82 | 1 | 1 | Special ability: outside | 0-1 | 0-1 (2 distinct) |
| 82 | 2 | 1 | Special ability: marking | 0-1 | 0-1 (2 distinct) |
| 82 | 3 | 1 | Special ability: sliding | 0-1 | 0-1 (2 distinct) |
| 82 | 4 | 1 | Special ability: covering | 0-1 | 0-1 (2 distinct) |
| 82 | 5 | 1 | Special ability: defensive line control | 0-1 | 0-1 (2 distinct) |
| 82 | 6 | 1 | Special ability: penalty stopper | 0-1 | 0-1 (2 distinct) |
| 82 | 7 | 1 | Special ability: one on one stopper | 0-1 | 0-1 (2 distinct) |
| 83 | 0 | 8 | Unknown | 0-255 | 0-195 (68 distinct) |
| 84 | 0 | 7 | Unknown | 0-127 | 0-75 (33 distinct) |
| 84 | 7 | 1 | Special ability: long throw | 0-1 | 0-1 (2 distinct) |
| 85 | 0 | 8 | Unknown | 0-255 | 0-167 (54 distinct) |
| 86 | 0 | 8 | Unknown | 0-255 | 1-255 (248 distinct) |
| 87 | 0 | 4 | Unknown | 0-15 | 0-12 (7 distinct) |
| 87 | 4 | 1 | Ability edited | 0-1 | 0 |
| 87 | 5 | 3 | Unknown | 0-7 | 0 |
| 88 | 0 | 6 | Height code | 0-63 | 12-55 (43 distinct) |
| 88 | 6 | 2 | Skin color | 0-3 | 0-3 (4 distinct) |
| 89 | 0 | 7 | Weight | 0-127 | 52-110 (50 distinct) |
| 89 | 7 | 1 | Unknown | 0-1 | 0-1 (2 distinct) |
| 90 | 0 | 8 | Unknown | 0-255 | 1-232 (69 distinct) |
| 91 | 0 | 8 | Unknown | 0-255 | 84-228 (24 distinct) |
| 92 | 0 | 11 | Hair code | 0-2,047 | 0-1,487 (890 distinct) |
| 93 | 3 | 5 | Unknown | 0-31 | 0-25 (20 distinct) |
| 94 | 0 | 8 | Unknown | 0-255 | 0-181 (71 distinct) |
| 95 | 0 | 8 | Unknown | 0-255 | 0-116 (110 distinct) |
| 96 | 0 | 8 | Unknown | 0-255 | 0-190 (53 distinct) |
| 97 | 0 | 8 | Unknown | 0-255 | 0-136 (15 distinct) |
| 98 | 0 | 8 | Unknown | 0-255 | 0-144 (20 distinct) |
| 99 | 0 | 8 | Unknown | 0-255 | 0-160 (6 distinct) |
| 100 | 0 | 5 | Unknown | 0-31 | 7-23 (4 distinct) |
| 100 | 5 | 9 | Preset face code | 0-511 | 0-345 (245 distinct) |
| 101 | 6 | 2 | Unknown | 0-3 | 0 |
| 102 | 0 | 2 | Face mode | 0-3 | 0-2 (3 distinct) |
| 102 | 2 | 6 | Unknown | 0-63 | 0-63 (42 distinct) |
| 103 | 0 | 8 | Unknown | 0-255 | 0-172 (54 distinct) |
| 104 | 0 | 8 | Unknown | 0-255 | 0-239 (76 distinct) |
| 105 | 0 | 8 | Unknown | 0-255 | 85-151 (20 distinct) |
| 106 | 0 | 8 | Unknown | 0-255 | 67-137 (14 distinct) |
| 107 | 0 | 8 | Unknown | 0-255 | 85-170 (16 distinct) |
| 108 | 0 | 8 | Unknown | 0-255 | 4-167 (32 distinct) |
| 109 | 0 | 8 | Unknown | 0-255 | 1-120 (20 distinct) |
| 110 | 0 | 8 | Unknown | 0-255 | 0-32 (4 distinct) |
| 111 | 0 | 8 | Unknown | 0-255 | 0 |
| 112 | 0 | 9 | Nationality code | 0-511 | 0-105 (104 distinct) |
| 113 | 1 | 5 | Age code | 0-31 | 2-29 (27 distinct) |
| 113 | 6 | 2 | Unknown | 0-3 | 0 |
| 114 | 0 | 8 | Unknown | 0-255 | 0 |
| 115 | 0 | 8 | Unknown | 0-255 | 0-248 (32 distinct) |
| 116 | 0 | 8 | Unknown | 0-255 | 0-223 (196 distinct) |
| 117 | 0 | 8 | Unknown | 0-255 | 1-246 (161 distinct) |
| 118 | 0 | 8 | Unknown | 0-255 | 0-237 (176 distinct) |
| 119 | 0 | 8 | Unknown | 0-255 | 0-221 (174 distinct) |
| 120 | 0 | 8 | Unknown | 0-255 | 0-211 (112 distinct) |
| 121 | 0 | 8 | Unknown | 0-255 | 0-254 (219 distinct) |
| 122 | 0 | 8 | Unknown | 0-255 | 0-253 (199 distinct) |
| 123 | 0 | 8 | Unknown | 0-255 | 5-213 (76 distinct) |

Age uses `stored code + 15`; height uses `stored code + 148` centimetres. The CSV keeps the stored code. These conversions do not establish every edit-menu bound.

The current field map leaves **280 bits without assigned meanings**, explicitly retained as Unknown rows. These include unmapped appearance and other settings. The table does not claim that those ranges lack game readers or are unknown to every other tool. Unknown rows split at byte boundaries for presentation and need not be separate logical fields.

## Index 57: formation defaults

| Child | Decompressed size | Layout | Contents / selection |
| ---: | ---: | --- | --- |
| 0 | 1,272 | 212 x 6 bytes | Set-piece and captain slot defaults |
| 1 | 10,608 | 204 x 52 bytes | Ordinary compact formations |
| 2 | 884 | 17 x 52 bytes | Compact formations for teams 204-220 |
| 3 | 832 | 16 x 52 bytes | Compact formations for teams 254-269 |
| 4 | 104 | 2 x 52 bytes | Compact formations for teams 270-271 |
| 5 | 104 | 2 x 52 bytes | Special compact formations: row 0 team 273, row 1 team 272 |
| 6 | 7,632 | 212 x 36 bytes | Ordinary/special auxiliary defaults |
| 7 | 612 | 17 x 36 bytes | Auxiliary defaults for teams 204-220 |
| 8 | 576 | 16 x 36 bytes | Auxiliary defaults for teams 254-269 |

`0x775C40` selects compact formations; `0x775E80` selects auxiliary data. The two 212-entry tables use their own default-team remapping and must not be interpreted as 212 ordinary playable teams.

### Six-byte duties record

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 1 | Long free-kick taker slot |
| 1 | 1 | Short free-kick taker slot |
| 2 | 1 | Left corner taker slot |
| 3 | 1 | Right corner taker slot |
| 4 | 1 | Penalty taker slot |
| 5 | 1 | Captain slot |

These are roster slots, not player IDs. The ordinary starting-lineup choices use slots 0-10.

### Compact formation

Record size: **52 bytes**.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 10 | Outfield position codes, players 1-10 |
| 10 | 10 | Outfield X coordinates, players 1-10 |
| 20 | 10 | Outfield Y coordinates, players 1-10 |
| 30 | 11 | Packed attack-direction flags, players 0-10 |
| 41 | 11 | Defence levels, players 0-10 |

The goalkeeper's position and coordinates are implicit: position 0, X 2, Y 52. `0x775D20`, `0x775D50` and `0x775D80` supply these constants. Unlike the PES 5 compact table, PES 6 stores one packed attack-direction byte per player and has no second 11-byte direction-ID array.

The second editable configuration can take a compact template from the executable instead of the resource. The supplied build has such overrides for team IDs **8 and 35**, selected by `0x775C40` in context 1. Resource-only exports preserve the resource data; option exports include the already expanded configurations actually stored in the save.

### Auxiliary record

Record size: **36 bytes**.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 12 | Unknown |
| 12 | 4 | Strategy codes |
| 16 | 15 | Unknown |
| 31 | 1 | Back line |
| 32 | 1 | Pressure |
| 33 | 1 | Offside trap |
| 34 | 1 | Counter attack |
| 35 | 1 | Unknown |

## Editable formation record

Record size: **364 bytes**. The option file contains 204 records at decoded offset **677,202**. `0x862EE0` selects an ordinary record by `364 * team_id`.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 2 | Team ID |
| 2 | 4 | Team abbreviation slot |
| 6 | 32 | Player/roster ordering |
| 38 | 64 | Unknown |
| 102 | 4 | Strategy codes |
| 106 | 1 | Overlapping centre-back slot |
| 107 | 1 | Strategy mode |
| 108 | 3 | Unknown |
| 111 | 6 | Duty slots, in the same order as the six-byte default record |
| 117 | 82 | Configuration 0 |
| 199 | 82 | Configuration 1 |
| 281 | 82 | Configuration 2 |
| 363 | 1 | Unknown |

### Formation configuration

Record size: **82 bytes**. Offsets below are relative to the configuration, not the parent formation.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 1 | Unknown/control byte; initialized to 1 in the default constructor |
| 1 | 20 | Interleaved X, Y coordinates for outfield players 1-10 |
| 21 | 11 | Position codes for players 0-10 |
| 32 | 11 | Packed attack-direction flags for players 0-10 |
| 43 | 11 | Defence levels for players 0-10 |
| 54 | 11 | Unknown; initialized to 1 per player |
| 65 | 11 | Unknown; initialized to 255 per player |
| 76 | 1 | Unknown |
| 77 | 1 | Back line |
| 78 | 1 | Pressure |
| 79 | 1 | Offside trap |
| 80 | 1 | Counter attack |
| 81 | 1 | Unknown |

The constructor at `0x7BA4E0`, called with parent record +6, expands the compact tables into this layout. The supplied save matches **50,388 independently compared construction bytes**, including the executable's two alternate templates, across all 204 formations and three configurations.

## Club identity record

Record size: **88 bytes**. The option file contains **140 records** at decoded offset **751,472**. Ordinary club game team IDs are 64-203. Getter `0x862FC0` selects record `team_id - 64`.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 49 | UTF-8 club-name slot |
| 49 | 4 | Abbreviation slot |
| 53 | 1 | Unknown |
| 54 | 2 | Base team ID |
| 56 | 1 | Name edited |
| 57 | 3 | Unknown |
| 60 | 4 | Emblem reference |
| 64 | 4 | Secondary emblem reference |
| 68 | 1 | Emblem edited |
| 69 | 1 | Secondary emblem edited |
| 70 | 1 | Flag background pattern |
| 71 | 1 | Unknown |
| 72 | 3 | Background R, G, B |
| 75 | 1 | Unknown |
| 76 | 3 | Secondary background R, G, B |
| 79 | 1 | Unknown |
| 80 | 1 | Two four-bit palette indices |
| 81 | 1 | Stadium ID |
| 82 | 1 | Palette edited |
| 83 | 1 | Stadium edited |
| 84 | 4 | Unknown |

The abbreviation begins at **49**, rather than PES 5's 73. The PES 5 secondary and auxiliary name slots are not present at their former offsets. Preserve the unresolved alignment-sized ranges; their locations alone do not prove that they can be discarded as padding.

## Index 58: player-name license data

Index 58 is the **`WEPLDATA` player-name license resource**, corresponding to the `pd_data_license.bin` data family. It is loaded as raw data by `0xA4AF60`, with callback `0xA4AEF0`. It has no PES chunk directory or compressed children.

### File layout

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 8 | ASCII signature `WEPLDATA` |
| 8 | 2 | u16 entry count |
| 10 | 2 | Unknown; zero in the supplied file |
| 12 | `2 * count` | u16 player-ID list |
| `12 + 2 * count` | `128 * count` | Name/commentary entry array |

The supplied file has **93 entries**, an entry-array start of **198**, and a total length of **12,102 bytes**: `12 + 2 * 93 + 128 * 93`.

For a player ID found at ID-list index `i`, its entry begins at `12 + 2 * count + 128 * i`. The ID is stored in the separate list, not inside the entry. The CSV therefore keeps the ID list and entries in separate tables with matching row order.

### Name/commentary entry

Record size: **128 bytes**.

| Byte offset | Size | Meaning |
| ---: | ---: | --- |
| 0 | 46 | First UTF-16LE name slot |
| 46 | 46 | Second UTF-16LE name slot |
| 92 | 16 | First name-on-strip slot |
| 108 | 16 | Second name-on-strip slot |
| 124 | 2 | First u16 commentary-name ID |
| 126 | 2 | Second u16 commentary-name ID |

Getters `0xA4ACC0`, `0xA4AD70` and `0xA4AE20` find the player ID and select the corresponding name, strip name or commentary variant. Player-record byte 51, read by `0x8626B0`, controls a branch on equality to 1.

| Getter context | Player byte 51 equals 1 | Other selector values |
| --- | --- | --- |
| 0 | Second slot | First slot |
| 3 | First slot | Second slot |
| Other nonzero contexts | Second slot | Second slot |

The two slots' order is established. Their names should not be generalized to universally displayed or hidden variants without the getter context. Commentary ID `0xFFFF` can fall through to a language-specific default.

## PC option file

Raw PC file: **`KONAMI-WIN32PES6OPT`**, exactly **1,191,936 bytes**. PS2/X-Port/MAX containers are outside the exporter's supported input formats.

### Encryption and checksums

The file has two transformation layers:

1. XOR every byte with a repeating 256-byte PC key, indexed from the start of the file.
2. Decode complete little-endian u32 words in blocks 1-9 with a repeating 446-byte inner key. The key position restarts at zero for each block. Block 0 has no inner transform.

The inner decoding formula is `plain = ((cipher - key[j % 446]) mod 2^32) XOR 0x7AB3684C`. Its inverse is `cipher = ((plain XOR 0x7AB3684C) + key[j % 446]) mod 2^32`. The 446 key bytes match the supplied executable dump at `0xE89880`; game routines `0xB3EF40` and `0xB3EF80` implement these transforms.

Each block has a 12-byte header immediately before its payload: u32 payload length, u32 checksum and an unresolved u32. The last header word is `0x00000D00` in the supplied save. The checksum is the modulo-`2^32` sum of complete u32 words **after the outer PC XOR is removed but before the inner decoding**. One to three trailing payload bytes, where present, are excluded from that word sum and inner transform.

| Block | Payload offset | Payload length | Inner transform |
| ---: | ---: | ---: | --- |
| 0 | 12 | 4,844 | No |
| 1 | 5,144 | 1,268 | Yes |
| 2 | 9,544 | 4,730 | Yes |
| 3 | 14,288 | 22,816 | Yes |
| 4 | 37,116 | 620,000 | Yes |
| 5 | 657,956 | 93,501 | Yes |
| 6 | 751,472 | 12,320 | Yes |
| 7 | 763,804 | 147,328 | Yes |
| 8 | 911,144 | 259,364 | Yes |
| 9 | 1,170,520 | 21,032 | Yes |

These payloads do not cover every file byte. Gaps, other save data and the trailing area must also be preserved. The exporter verifies all ten checksums and an exact inverse transformation before writing exports. Executable SecuROM obfuscation is separate from these database and save formats.

### Database regions in the decoded file

| Offset | Size | Layout / contents | Related resource |
| ---: | ---: | --- | --- |
| 9,544 | 2,196 | 36 x 61-byte stadium-name slots | Default names from executable/localized tables |
| 11,740 | 36 | Stadium-name edit flags | - |
| 11,776 | 62 | Unresolved tail of the 2,294-byte stadium-name region | - |
| 11,838 | 2,436 | 29 x 84-byte league-name records | Default names from executable/localized tables |
| 14,288 | 22,816 | 184 x 124-byte created-player records | Created-player IDs `0x8000`-`0x80B7` |
| 37,116 | 620,000 | 5,000 x 124-byte main player records | Index 55 child 0 supplies a 4,784-record prefix |
| 657,116 | 828 | Boot data | Index 50 child 0 |
| 657,956 | 1,679 | National/special shirt-number codes | Index 55 child 3 supplies a 1,472-byte prefix |
| 659,635 | 4,736 | Club/other shirt-number codes | Index 55 child 4 |
| 664,371 | 1 | Unresolved byte between number and ID regions | - |
| 664,372 | 3,358 | National/special roster IDs, u16 | Index 55 child 1 |
| 667,730 | 9,472 | Club/other roster IDs, u16 | Index 55 child 2 |
| 677,202 | 74,256 | 204 x 364-byte editable formations | Expanded from index 57 and executable templates |
| 751,472 | 12,320 | 140 x 88-byte club records | Constructed identity/property data |
| 763,804 | 22,528 | 64 x 352-byte national uniform bundles | Index 51 child 0, with initialization/edit state |
| 786,332 | 76,160 | 140 x 544-byte club uniform bundles | Index 51 child 1, with initialization/edit state |
| 862,492 | 48,640 | 80 x 608-byte editable logo data | Graphics encoding not mapped here |

The file-offset assignments are also written by the save-aggregate routine at `0xB18F30`. Boot data lies before block 5 and receives the outer PC XOR layer without a block-5 inner transform.

A league-name record has a 21-byte short-name slot at +0, a 61-byte name slot at +21, and edit flags at +82 and +83. The game selects the default text when the relevant edit flag is clear. Stadium-name region sizes are confirmed by the 61-byte stride and the runtime region's 2,294-byte size; the unresolved final 62 bytes are retained separately.
