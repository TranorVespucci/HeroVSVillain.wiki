# 1. Code Guidelines

## 1.1. Ordnerstruktur

Das untere Ordnerstrukturdiagramm ist zur Orientierung gedacht und entspricht nicht der genauen Ordnerstruktur des Projekts, da weitere Unterteilungen innerhalb bestimmter Ordner erstellt werden können.

_**Die Namen und Sprache der Ordner und Dateien sollen auf Englisch sein!**_

Zur Erstellung weiterer Ordner sollen folgende Konventionen eingehalten werden:

* Ordnernamen sollen mit jedem Wort wieder mit einem großen Buchstaben anfangen.
* Alle Wörter im Namen sollen zusammen geschrieben werden, z. B. LevelMeshes.
* Dopplungen mit unterschiedlichen Namen sollen vermieden werden, z.B. 3DAssets und 3DModells.

**Ordnerstrukturdiagramm:**

![Unreal_Content_Structure](https://user-images.githubusercontent.com/98488787/233375752-8cc1af22-cc0a-4e20-a144-21f0f23374b2.png)

## 1.2. Namensgebung der Projektdateien

Most Common

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Level Map` | LV_ |  |
| `Blueprint` | BP_ |  |
| `Material` | M_ |  |
| `Static Mesh` | SM_ |  |
| `Skeletal Mesh` | SK_ |  |
| `Texture` | T_ |  |
| `Particle System` | PS_ |  |
| `Widget Blueprint` | WBP_ |  |

Animation

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Aim Offset` | AO_ |  |
| `Aim Offset 1D` | AO_ |  |
| `Animation Blueprint` | ABP_ |  |
| `Animation Composite` | AC_ |  |
| `Animation Montage` | AM_ |  |
| `Animation Sequence` | AS_ |  |
| `Blend Space` | BS_ |  |
| `Blend Space 1D` | BS_ |  |
| `Level Sequence` | LS_ |  |
| `Morph Target` | MT_ |  |
| `Paper Flipbook` | PFB_ |  |
| `Rig` | R_ |  |
| `Skeletal Mesh` | SK_ |  |
| `Skeleton` | SKEL_ |  |

Artificial Intelligence

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `AI Controller` | AIC_ |  |
| `Behavior Tree` | BT_ |  |
| `Blackboard` | BB_ |  |
| `Environment Query` | EQS_ |  |

Blueprints

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Blueprint` | BP_ |  |
| `Blueprint Component` | BP_ | Component |
| `Blueprint Function` | BPF_ |  |
| `Blueprint Funktion Library` | BPFL_ |  |
| `Blueprint Interface` | BI_ |  |
| `Blueprint Macro Library` | BPML_ |  |
| `Tutorial Blueprint` | TBP_ |  |
| `Widget Blueprint` | WBP_ |  |

Materials

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Material` | M_ |  |
| `Material (Post Process)` | MPP_ |  |
| `Material Function` | MF_ |  |
| `Material Instance` | MI_ |  |
| `Material Parameter Collection` | MPC_ |  |
| `Subsurface Profile` | SP_ |  |
| `Physical Materials` | PM_ |  |
| `Decal` |  | _Decal |

Textures

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Texture` | T_ |  |
| `Texture (Diffuse/Albedo/Base Color)` |  | _BC |
| `Texture (Normal)` |  | _N |
| `Texture (Roughness)` |  | _R |
| `Texture (Alpha/Opacity)` |  | _A |
| `Texture (Ambient Occlusion)` |  | _AO |
| `Texture (Bump)` |  | _B |
| `Texture (Emissive)` |  | _E |
| `Texture (Mask)` |  | _M |
| `Texture (Specular)` |  | _S |
| `Texture (Metallic)` |  | _M |
| `Texture Cube` | TC_ |  |
| `Media Texture` | MT_ |  |
| `Render Target` | RT_ |  |
| `Cube Render Target` | RTC_ |  |

Miscellaneous

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Animated Vector Field` | VFA_ |  |
| `Camera Anim` | CA_ |  |
| `Color Curve` | CC_ |  |
| `Curve Table` | CT_ |  |
| `Data Table` | DT_ |  |
| `Float Curve` | CF_ |  |
| `Foliage Type` | FT_ |  |
| `Force Feedback Effect` | FFE_ |  |
| `Landscape Grass Type` | LG_ |  |
| `Landscape Layer` | LL_ |  |
| `Matinee Data` | Matinee_ |  |
| `Media Player` | MP_ |  |
| `File Media Source` | FMS_ |  |
| `Object Library` | OL_ |  |
| `Sprite Sheet` | SS_ |  |
| `Static Vector Filed` | VF_ |  |
| `Substance Graph Instance` | SGI_ |  |
| `Substance Instance Factory` | SIF_ |  |
| `Touch Interface Setup` | TI_ |  |
| `Vector Curve` | CV_ |  |

Paper 2D

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Paper Flipbook` | PFB_ |  |
| `Sprite` | SPR_ |  |
| `Sprite Atlas Group` | SPRG_ |  |
| `Tile Map` | TM_ |  |
| `Tile Set` | TS_ |  |

Physics

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Physical Material` | PM_ |  |
| `Physics Asset` | PHYS_ |  |
| `Destructable Mesh` | DM_ |  |

Sound

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Dialogue Voice` | DV_ |  |
| `Dialogue Wave` | DW_ |  |
| `Media Sound Wave` | MSW_ |  |
| `Reverb Effect` | RE_ |  |
| `Sound Attenuation` | ATT_ |  |
| `Sound Cue` | SC_ |  |
| `Sound Mix` | SCM_ |  |
| `Sound Wave` | S_ |  |

User Interface

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Font` | FT_ |  |
| `Slate Brush` | SB_ |  |
| `Slate Widget Brush` | SWB_ |  |
| `Widget Blueprint` | WBP_ |  |

Effects

| Asset Type | Prefix | Suffix |
| --- | --- | --- |
| `Particle System` | PS_ |  |
| `Material (Post Process)` | PP_ |  |

Wenn ein Blueprint nicht für ein Mesh sondern für eine Animation, ein Material oder ähnliches erstellt wurde, soll die Datei im Namen darauf hinweisen.

**Beispiel:**

* Blueprint einer Animation: BP_Anim_[Name des Animation Blueprints]
* Blueprint eines Partikelsystems: BP_PS_[Name des Partikel Blueprints]

## 1.3. Namensgebung von Attributen

Attribute innerhalb von Blueprints sollen immer groß geschrieben werden. Falls es sich um ein Boolean handelt, sollen die mit mit einem "Is" und einem Fragezeichen am Ende geschrieben werden.

**Beispiel:**

Actors:
* Item Held
* Objekt Pushed

Booleans:
* Is Holding?
* Is Dead?

Werte:
* Direction
* Speed

# 2. Art Guidelines

Hier könnte ihre Werbung stehen.