# Maintaining the calculator

## One-time setup
1. Create a free account at github.com.
2. Click **New repository**, name it (for example `df-damage-calculator`), choose **Public** and create it.
3. Click **Add file > Upload files**. Drag in everything from this folder (the `data` and `tools` folders too) and click **Commit changes**.
4. Open **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick the `main` branch and the root folder, then **Save**.
5. After a minute or two GitHub shows the public address. Open it and check the calculator loads.

## Adding or fixing items (the weekly routine)
1. Open `tools/editor.html` on the live site (your address plus `/tools/editor.html`).
2. Choose the slot (weapons are split by type, for example "Weapon: Scythe"). The editor opens that slot's file automatically. If it cannot, click "choose the file yourself" and pick the file from your computer or from the repository.
3. Paste the item's **pedia link** into the "Pedia link" box. It is required: the editor will not save an item without one. The link also tells apart items that share a name, level and DA/DC but have different artwork. (The DF forum pedia is closing at the end of December 2026, so older links may stop working. Keep them anyway, or use another page that shows the item.)
   Then type the item as the game's Item Details window shows it: name, level, item type, DA/DC, and for weapons the element and damage range. Type the Stats line and the Resists line the way the game writes them (for example `Block +6, Crit +15, STR +24`). The small boxes under each line show the same numbers one stat at a time. You can paste a whole line into the big box and the small boxes fill in, or change a single stat in its box and the line updates.
   For a cosmetic item (the game's Cos tag), tick **Cosmetic**. It does not need damage or stats.
4. Check the preview card against the game. Red messages say what could not be understood.
   To look for mistakes in a whole file, click **Check this file for problems**. It lists duplicates, damage ranges where low is above high, stray spaces, unknown stat names and weapons filed under the wrong type. Click a result to open that item.
5. Click **Save item**. Repeat for other items. Saved items stay in the editor until you download the file, so you can add several in one go and commit them together. Switching to another slot keeps your unsaved items, the slot is marked "(unsaved changes)", and the browser warns you if you try to close the page before downloading.
6. Click **Download this slot file**, then click **Download meta.json**. It sets the "Database updated" date shown on the page to today.
7. In the repository, open the `data` folder (weapon files are in `data/weapons`), choose **Add file > Upload files**, drop in the downloaded file(s) with the same names, and **Commit changes**. The live site updates within a minute or two.

## A new weapon type
Type the name (for example `bow`) in "New weapon type" in the editor and click **Add weapon type**. Save its items, then download the new file and `meta.json` (which now lists the type) and upload the file into `data/weapons` and `meta.json` into `data`. A weapon saved in the wrong type file still works in the calculator, because it searches every weapon file; the type is only a label for keeping things tidy. The editor can only see one file at a time, so it will not warn you about a duplicate that sits in another file.

## Classes
Use the **Classes** tab of the editor in the same way and upload the new `classes.json` into `data`. A class can only use passives the page already knows (Paranoia and Focus). A new kind of passive needs a change to `index.html`.

## If the site does not show your update straight away
GitHub takes a minute or two to publish an upload, and sometimes up to about ten. The calculator and the editor ask the server for fresh data every time they open, so waiting a few minutes and reloading is normally enough. If an old version still shows, do a hard refresh (Ctrl+Shift+R on Windows, Cmd+Shift+R on a Mac). Visitors never need to clear their browser's cache for data changes.

For look changes, the page files can be kept by browsers for a few minutes, so bump the `?v=` number on the CSS links as described below.

## Undoing a mistake
Open the file in the repository, click **History**, find the earlier version and restore it.

## Helpers
Add trusted people under **Settings > Collaborators**. Others can suggest a change as a pull request, and you approve it.

## Changing how it looks
The look lives in the `css` folder. `theme.css` is shared by the calculator and the editor, so a change there updates both. Give Claude the CSS file (and `index.html` if the page layout changes too) with a description of the change, then upload the returned files with the same names.

Browsers can keep an old copy of a stylesheet. After changing a CSS file, edit the link in `index.html` or `tools/editor.html` from `?v=1` to `?v=2` (then `?v=3` and so on) so visitors get the new version.
