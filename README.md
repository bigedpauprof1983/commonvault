<p align="center"><img src="docs/banner.png" alt="Commonvault banner" width="100%"></p>

<h1 align="center">Commonvault</h1>

<p align="center"><b>A huge open asset library that lives inside Blender.</b><br>
Search hundreds of thousands of free 3D models and PBR materials, all under open licenses such as CC0 and CC-BY, and drag them straight into your scene from the sidebar.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Commonvault">
<img src="docs/badges/assets.svg" alt="680k+ assets">
<img src="docs/badges/open.svg" alt="CC0 and CC-BY assets">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-commonvault-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-scene">First scene</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `commonvault.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Commonvault**, then open **3D Viewport → N → Vault**.
4. Pick **Models** or **Materials** at the top of the tab and type what you need into the search field, for example `chair` or `marble floor`.
5. Drag a thumbnail into the viewport. A model lands on the surface under your cursor at real-world scale; a material is applied to the object you drop it on.

The release bundle targets Windows x64 with Blender 4.2 or later. The first search builds a small local index of the library, so give it a few seconds; every search after that is instant, and assets you have already used load from your own disk.

---

## What Commonvault does

Every scene needs things in it. A living room needs a sofa, a lamp, a plant and a rug. A street needs benches, barrels, cones and stones. A product shot needs marble, brushed steel and a soft fabric. Modelling all of that yourself takes days, and hunting through download folders, unpacking archives, wiring texture maps and fixing the scale of every file takes almost as long.

Commonvault puts an enormous open library one keystroke away. It indexes **over 412,000 models**, **over 268,000 materials** and **nearly 4,000 sky domes** from public collections that are released under open licenses, mainly CC0 (no credit needed) and CC-BY (credit the author). You browse and search them from a sidebar tab, look at a large preview with real stats, and drag the asset into your scene. Commonvault downloads it, unpacks it, builds the material, sets the correct scale and places it where you dropped it.

Nothing about your file is locked or hidden. Models arrive as ordinary Blender objects, materials arrive as ordinary node trees, and textures sit in a normal folder on your drive. You can edit, re-texture or pack anything exactly like you would with your own work.

### Who it is for

- **Interior and archviz artists** who need believable furniture, décor and surfaces for every room, fast.
- **Environment and game artists** who block out levels with props, rocks, plants and ground materials and later swap them for final assets.
- **Product and advertising designers** who need a tasteful stage: marble, wood, fabric, metal and a good sky dome.
- **Animators and storyboard artists** who want a set that looks finished without spending the week modelling it.
- **Teachers and students** who need free, clearly licensed assets for lessons, coursework and portfolios.
- **Hobbyists** who simply want their renders to look richer this evening.

### Why open licenses matter

Every asset in the index carries its license on the thumbnail, so you always know where you stand before you place it. CC0 assets can be used in personal and commercial work without credit. CC-BY assets are just as free to use, but the author must be credited, and Commonvault keeps that list for you automatically (see [Credits](#credits-without-the-paperwork)). You can hide any license type with one click if your project needs only CC0.

---

## Features

### A library measured in hundreds of thousands
- **Models**: furniture, lighting, plants and trees, rocks and terrain pieces, props and décor, architecture parts, vehicles and characters, each sorted into clear categories with live counts.
- **Materials**: wood, stone and marble, metal, fabric and leather, ground, tiles, plaster, glass, paint and scanned surfaces, all seamless and physically based.
- **Sky domes**: studio, daylight, sunset and overcast HDRIs for lighting and reflections.
- **Your own files**: point Commonvault at a local folder and your studio kit appears in the same search, next to the open library.

### Search that understands what you mean
- Type a plain word such as `armchair`, `rusty metal` or `pine` and get results ranked by relevance, popularity or date.
- Filter chips for license, category, polygon budget, texture resolution, real-world scale and style.
- Find visually **Similar** assets from any thumbnail, which is perfect for building a matching set.
- Save favourites and gather assets into **Boards** such as “Living room kit” or “Forest props” to reuse across projects.

### Drag, drop, done
- Drop a model onto any surface: it snaps to the face under the cursor, can align to the surface normal and arrives at real-world scale with its origin at the bottom.
- Drop a material onto an object, a selection of faces or a specific slot; texture scale is set in metres so a 2 m marble slab looks like a 2 m marble slab.
- **Keep dropping** mode places the same asset again and again with optional random rotation and scale jitter, ideal for rocks, crates and plants.
- Choose **Append**, **Link** or **Instance** per asset or as a default.

### Previews you can trust
- Every model shows triangles, dimensions, materials, texture size, formats, download size and available levels of detail before you download anything.
- Every material shows its maps (base color, roughness, metallic, normal, height, ambient occlusion) and lets you pick 1K, 2K, 4K or 8K.

### Smart local cache
- Assets are downloaded once and reused forever, even offline.
- A cache limit with a one-click clean-up keeps your drive tidy.
- Parallel downloads with a visible queue; your viewport stays responsive while files arrive.

### Credits without the paperwork
- The **In this scene** list shows every library asset you placed, with its license.
- CC-BY items are collected into a ready-made credits text that you can copy into your film titles, game credits or portfolio page.
- **Make Local** turns placed assets into fully local data when you want to hand off a single self-contained file.

---

## Screenshots

**Browse models and drag one straight onto the floor**
<p align="center"><img src="docs/01-browse-and-drop-models.png" alt="Browsing chairs in the Vault tab and dropping one into a living room" width="100%"></p>

**Apply a scanned PBR material to the selected object**
<p align="center"><img src="docs/02-materials-on-objects.png" alt="Applying a terrazzo material to the floor from the material grid" width="100%"></p>

**The full library window with categories, counts and filters**
<p align="center"><img src="docs/03-library-window.png" alt="Library window with category tree, filters and a grid of models" width="100%"></p>

**Asset details before you download**
<p align="center"><img src="docs/04-asset-details.png" alt="Detail card of an armchair with stats, texture size and import options" width="100%"></p>

**Library sources, cache and the download queue**
<p align="center"><img src="docs/05-sources-and-downloads.png" alt="Add-on preferences with sources, cache settings and downloads" width="100%"></p>

**Placement rules and automatic credits**
<p align="center"><img src="docs/06-placement-and-credits.png" alt="Placement settings and a list of assets used in a patio scene" width="100%"></p>

---

## Your first scene

A quick walkthrough that furnishes an empty room in about ten minutes.

1. **Start with a box.** Add a plane for the floor and two planes for the walls, or open any scene you already have.
2. **Dress the floor.** Switch the Vault tab to **Materials**, search `oak floor`, choose 4K and drag **Oak Floor Planks** onto the floor plane. Set **Texture scale** to about 1.4 m.
3. **Add the big pieces.** Switch to **Models**, search `sofa`, and drag the sofa against the back wall. Do the same with an armchair, a round table and a floor lamp. Each piece lands on the floor at the right size.
4. **Fill the corners.** Search `plant` and `bookcase`. Use **Similar** on the bookcase to find matching shelves and drop a few books and a vase on them.
5. **Make it yours.** Drag **Linen Weave** onto the sofa cushions and **Walnut Veneer** onto the table. Every material is a normal node tree, so tweak colours freely.
6. **Light it.** Open **HDRIs**, pick a soft daylight dome and click **Use as World**.
7. **Render.** That is it. If you used any CC-BY assets, click **Copy Credits** in the Scene section and paste the list wherever your work is published.

---

## Panel reference

The Vault tab is split into four sections: **Models**, **Materials**, **HDRIs** and **Scene**. Boards are available from the library window.

| Setting | Where | What it does |
|---|---|---|
| Search | Top of every section | Plain-language search with live result counts. |
| License chips | Under search | Show or hide CC0, CC-BY and other license groups. |
| Category | Breadcrumb row | Narrow results to a category; counts update instantly. |
| Sort | Breadcrumb row | Relevance, Popular, Newest or Smallest download. |
| Texture size | Details / material card | 1K, 2K, 4K or 8K maps for the next download. |
| Import as | Details / preferences | Append a full copy, Link from the cached file or place a lightweight Instance. |
| Apply to | Materials | Selected objects, selected faces only, or the active material slot. |
| Texture scale | Materials | Real-world size of one texture tile, in metres. |
| Displacement | Materials | Use height maps as true displacement or as bump only. |
| Snap to | Scene → Drop behaviour | Surface under the cursor, grid or 3D cursor. |
| Align to normal | Scene → Drop behaviour | Tilt the model to follow sloped surfaces. |
| Random rotation / Scale jitter | Scene → Drop behaviour | Natural variation for repeated drops. |
| Collection | Scene → Drop behaviour | Where new assets are placed in the outliner. |
| Keep dropping | Scene → Drop behaviour | Place the same asset repeatedly until you press Esc. |
| Asset cache / Cache limit | Preferences | Folder for downloaded files and the maximum size it may use. |
| Library sources | Preferences | Turn individual open collections or your own folders on and off. |

### Handy shortcuts while dragging

| Key | Action |
|---|---|
| Left mouse | Place the asset |
| Shift | Align to the surface normal |
| Ctrl | Link instead of append |
| Mouse wheel | Rotate before placing |
| Alt (materials) | Apply to the face under the cursor only |
| Esc | Cancel or stop Keep dropping |

---

## FAQ

**Are the assets really free to use?**
Every asset in the index is released by its author under an open license, mostly CC0 and CC-BY. CC0 needs no credit at all. CC-BY needs a credit line, which Commonvault writes for you. The license is printed on every thumbnail.

**Do I need an account?**
No. Browse, search and download without signing in.

**How much disk space does it use?**
Only what you download. The search index is small, and the cache grows with the assets you actually use. Set a cache limit in preferences and clean it up whenever you like.

**Does it work offline?**
Anything already in your cache keeps working offline, including search over cached assets. New downloads need a connection.

**Can I use my own asset folders?**
Yes. Add a local folder under **Library sources** and your files appear in the same search with their own thumbnails.

**Will my file break if I send it to someone else?**
Appended assets are part of your file. If you used Link or Instance, click **Make Local** before handing off, or use Blender’s usual *Pack Resources*.

**Can I use it in commercial work?**
Yes, within the terms of each asset’s license. For CC-BY assets include the credits list that Commonvault prepares.

**Does it slow down the viewport?**
Thumbnails load lazily and downloads run in the background. Large models can be placed as Instances to keep heavy scenes light.

---

## How it works inside

- **Index.** On first use Commonvault fetches a compact, compressed catalogue of every enabled source: names, tags, categories, license, polygon counts, dimensions and thumbnail references. Search, filters and counts run locally against this index, which is why results appear as you type.
- **Thumbnails.** Preview images stream in only for the cards on screen and are kept in a small thumbnail cache.
- **Download and unpack.** When you drop an asset, a background worker downloads the requested variant (format and texture size), verifies it and unpacks it into the asset cache, keeping one folder per asset.
- **Import.** Models are appended or linked from their `.blend` file, or imported from glTF or FBX, then normalised: real-world scale, origin at the bottom centre, applied transforms and a clean collection.
- **Materials.** Texture maps are detected by name and wired into a Principled BSDF node tree with correct color spaces, normal map strength, optional displacement and box or UV mapping at the chosen real-world scale.
- **Placement.** A ray cast from the mouse cursor finds the surface under it; the asset is positioned there, optionally aligned to the normal, rotated and scaled according to the drop rules.
- **Credits.** Every placed asset gets a small custom property with its source and license, which drives the *In this scene* list and the credits text.

---

## Compatibility and limits

- **Blender**: 4.2 or later, installed as an extension from a ZIP file.
- **System**: Windows x64. A stable internet connection is needed for new downloads.
- **Rendering**: materials are built for Cycles and EEVEE; displacement requires Cycles.
- **Formats**: models arrive as `.blend`, glTF or FBX depending on the source; materials as image maps up to 8K.
- **Limits**: very large scanned assets at 8K can take a while to download and use a lot of memory, so start with 2K and step up only for close-ups. Availability of individual assets depends on the public collections that publish them.
