# BradBrats-Song-Rename
 A sample of songcode name of karaoke

Tagalog:

# Songcode Rename

Python script na nagre-rename ng mga **MIDI file** ayon sa **songlist.txt** (galing Mega Karaoke Songbook). Hinahanap nito ang kanta sa songlist, tapos ginagaya ang tamang **songcode, title, at artist**.

```
00002 - Roxxane - The Police.mid   →   00001 - Roxanne - The Police.mid
```

Gumagana sa loob ng `.zip`, mabilis kahit libu-libong file, at may loading counter. Walang kailangang i-install, Python lang (3.7 o mas bago). Gumagana sa Pydroid 3 sa Android at sa computer.

---

## Ano ang kailangan

| Item | Ano ito |
|---|---|
| `songcode_rename.py` | Ang script |
| `songlist.txt` | Ang songlist mo (code, title, artist) |
| `putyour_midifiles_input/` | Dito ilagay ang mga MIDI (o `.zip` na may MIDI) |
| `output_midifiles/` | Dito lalabas ang resulta |

Ilagay ang script at `songlist.txt` sa iisang folder. Ang dalawang folder ay kusang ginagawa kung wala pa. Pwede ring ilagay ang script sa loob mismo ng `putyour_midifiles_input`. Hahanapin nito ang `songlist.txt` sa folder ng script, sa parent folder, at sa input folder.

### Format ng songlist.txt

Isang kanta kada linya. **Code, title, at artist** lang ang binabasa. Binabalewala ang `MIDI`, petsa (`2023-02`), at category.

```
39497   "Riot"   Tom MacDonald   MIDI   2023-02
2769    (Everything I Do) I Do It For You   Bryan Adams   MIDI
```

Ang pagitan ng bawat column ay **tab o dalawa o higit pang espasyo**.

---

## Paano gamitin

```
python songcode_rename.py
```

1. Ilagay ang mga MIDI sa `putyour_midifiles_input`.
2. Patakbuhin ang script. Lalabas ang listahan ng mga ire-rename, at mga loading counter.
3. Piliin kung paano i-save:
   ```
   1. ZIP File
   2. Walang ZIP
   Piliin (1 o 2):
   ```
   Kapag **1**, ilagay ang pangalan ng zip (halimbawa `platinum_shet`). Kapag **2**, ang mga `.mid` ay ilalagay sa `output_midifiles`.
4. Kung may mga MIDI na walang tugma sa songlist, itatanong kung buburahin din sa input (tingnan ang [Pagbura](#pagbura-ng-walang-tugma)).

**Mag-`--dry-run` muna** para makita ang mga papalitan bago mag-save:

```
python songcode_rename.py --dry-run
```

---

## Ano ang ginagawa nito

### Paano hinahanap ang kanta
Sa ganitong pagkakasunod:
1. **Title at artist** ng file. Kahit may typo (`Roxxane`, `Jaano Gibbs`), baligtad ang pagkakasunod, o mas mahaba o kulang ang artist (`Bon Jovi'Sambora'Bon Jovi`, `Gladys B.`).
2. **Title lang**, kapag mali ang artist. Kapag maraming kanta ang may parehong title, pipiliin ang may pinakamalapit na code (may tatak na `[hinulaan sa title...]` sa listahan).
3. **Code lang** sa pangalan (halimbawa `04577.mid`), hahanapin sa songlist.
4. **Loob ng MIDI** (track name at karaoke `@T` tags), kapag wala talagang mahanap sa pangalan.

### Ang bagong pangalan
- Format: `code - title - artist.mid`, kinuha sa songlist. Ang code ay 5 digits (`00001`).
- Kapag maraming code ang kanta: ang code ng file ang gagamitin kung isa ito sa mga code, kung hindi ang una sa songlist.
- Tinatanggal ang `'` sa tabi ng bracket (`Maskman'(Japanese Version)` ay `Maskman (Japanese Version)`). Hindi ginagalaw ang `Livin' On A Prayer` o `11'11`.

### Ano ang napupunta sa output
- Mga **na-rename lang**. Ang mga tama na ang pangalan ay hindi ginagalaw at hindi isinasama.
- Hindi umuulit: nire-record sa `rename_history.txt` ang mga na-rename na. Kapag pinatakbo ulit, lalaktawan na sila (gamitin ang `--redo` para ulitin).
- Kapag **walang na-rename**, hindi gagawa ng output.

### Magkakaparehong pangalan (doble)
- Gagamitin muna ang **ibang code** ng parehong kanta sa songlist.
- Kapag ubos na ang code, **hindi isasama** ang sobrang kopya. Walang `(2)` o `(3)`. Nasa seksyong "Doble" at sa log, at nananatili sa input.

### Pagbura ng walang tugma
- Ang mga MIDI na wala sa songlist ay **hindi isasama sa output**.
- Pagkatapos mag-save, tatanungin ka kung buburahin din sa input folder (`y/n`). **Hindi na ito mababawi.**
- May proteksyon: kapag wala pang 10% ng mga MIDI ang tumugma, baka mali ang songlist, kaya hindi magbubura ang script at magbibigay ng BABALA.
- Ang mga kantang maraming artist at hindi matukoy ay hindi binubura, nasa "Hindi nagalaw" lang.
- Ang mga nasa loob ng input na `.zip` ay hindi nababago sa mismong zip.

### Meron ka na (hal. KaraoKanta v1.5.zip)
Kapag may zip ka na ng MIDI na meron ka na at ayaw mong i-rename:
- Sa unang takbo, kapag may `.zip` sa input folder, itatanong kung alin ang **meron mo na**. Isasave ang sagot sa `meron_na.txt`. Burahin ang file na iyon para magtanong ulit.
- Pwede ring: `--have "KaraoKanta v1.5.zip"`.
- Ang zip na iyon ay **hindi ire-rename at hindi mababago**, at hindi isasama sa output.
- Kapag ang kanta ay nasa zip na iyon na (kahit iba ang code o pagkasulat), hindi na ito isasama. Ang **kulang lang** ang ilalagay sa output.
- Kapag meron nang zip na may parehong pangalan sa `output_midifiles` (halimbawa `tt.zip`), **idadagdag na lang** ang mga kulang. Hindi ito papalitan.

---

## Mga file na ginagawa nito

Sa `output_midifiles`:

| File | Laman |
|---|---|
| Ang zip na pinangalanan mo, o ang mga `.mid` | Ang mga na-rename |
| `rename_log.txt` | Buong listahan: na-rename, hindi nagalaw, walang tugma, doble, meron ka na |
| `rename_history.txt` | Mga na-rename na (para hindi umulit) |
| `kulang_songlist.txt` | Mga kantang nasa songlist na **wala ka pang MIDI** |

Ang `kulang_songlist.txt` ay may dalawang seksyon: **Kulang pa** (wala ka pang kahit anong code ng kanta) at **Kulang ang code** (meron ka na ng kanta sa ibang code). Ang mga nasa input, nasa output zip, at nasa "meron ka na" ay hindi na lumalabas dito.

---

## Mga option

| Option | Ano ang ginagawa |
|---|---|
| `--dry-run` | Ipakita lang, walang ise-save o buburahin |
| `--zip NAME` | I-zip agad gamit ang pangalan (walang tanong) |
| `--folder-only` | Huwag mag-zip (walang tanong) |
| `--have ZIP/FOLDER` | Zip o folder na meron ka na (hindi ire-rename, hindi isasama) |
| `--delete-source` | Burahin agad (walang tanong) ang walang tugma sa input |
| `--redo` | Ulitin kahit na-rename na dati |
| `--include-unchanged` | Isama pa rin sa output ang hindi nabago |
| `--strict-artist` | Huwag hanapin sa title lang; kailangang tumugma ang artist |
| `--no-midi-meta` | Huwag basahin ang loob ng MIDI |
| `--no-kulang` | Huwag gumawa ng `kulang_songlist.txt` |
| `--pad N` | Ilang digit ang code (default 5) |
| `--cutoff 0-1` | Higpit ng pagtugma sa typo (default 0.85) |
| `--code-match 0-1` | Higpit ng paghahanap sa code ng file (default 0.75) |
| `-s`, `-i`, `-o` | Sariling path ng songlist, input, at output |

Mga halimbawa:

```
python songcode_rename.py --dry-run
python songcode_rename.py --zip platinum_shet
python songcode_rename.py --have "KaraoKanta v1.5.zip" --zip tt
```

---

## Mga paalala

- **Mag-`--dry-run` muna**, lalo na kung bago ang songlist o maraming file.
- Ang paghahanap sa **title lang** ay hula kapag mali ang artist. Kung may ibang kanta na pareho ang title, baka mapunta sa maling kanta. Tingnan ang mga may tatak na `[hinulaan sa title...]`. Gamitin ang `--strict-artist` kung gusto mong mahigpit.
- Ang pagbura sa input ay **permanente**. Itago ang backup bago mag-`y`.
- Ang mga file na hindi `.mid`, `.midi`, o `.kar` ay hindi isinasama sa output.
- Ang "meron ka na" ay kada kanta, hindi kada code.
- Ang `kulang_songlist.txt` ay gumagamit ng laman ng input, ng mga zip sa `output_midifiles`, at ng mga "meron ka na". Kapag inilipat mo ang mga output zip sa ibang lugar, hindi na sila mabibilang.

English:

# Songcode Rename

A Python script that renames **MIDI files** using your **songlist.txt** (from the Mega Karaoke Songbook). It finds each song in the songlist, then copies the correct **songcode, title, and artist**.

```
00002 - Roxxane - The Police.mid   →   00001 - Roxanne - The Police.mid
```

It works inside `.zip` files, stays fast even with thousands of files, and shows a loading counter. Nothing to install: just Python (3.7 or newer). It runs on Pydroid 3 (Android) and on a computer.

> **Note:** the messages the script prints on screen and the section names in its log files are in Tagalog. See the [glossary](#glossary-of-on-screen-messages) at the end.

---

## What you need

| Item | What it is |
|---|---|
| `songcode_rename.py` | The script |
| `songlist.txt` | Your songlist (code, title, artist) |
| `putyour_midifiles_input/` | Put your MIDI files here (or `.zip` files containing MIDI) |
| `output_midifiles/` | The results appear here |

Put the script and `songlist.txt` in the same folder. Both folders are created automatically if they don't exist. You can also put the script inside `putyour_midifiles_input` itself. It looks for `songlist.txt` in the script's folder, the parent folder, and the input folder.

### songlist.txt format

One song per line. Only the **code, title, and artist** are read. `MIDI`, the date (`2023-02`), and the category are ignored.

```
39497   "Riot"   Tom MacDonald   MIDI   2023-02
2769    (Everything I Do) I Do It For You   Bryan Adams   MIDI
```

Columns must be separated by a **tab or two or more spaces**.

---

## How to use

```
python songcode_rename.py
```

1. Put your MIDI files in `putyour_midifiles_input`.
2. Run the script. It lists what will be renamed and shows loading counters.
3. Choose how to save:
   ```
   1. ZIP File
   2. Walang ZIP          (No ZIP)
   Piliin (1 o 2):        (Choose 1 or 2)
   ```
   For **1**, type a zip name (for example `platinum_shet`). For **2**, the `.mid` files are placed in `output_midifiles`.
4. If some MIDI files have no match in the songlist, it asks whether to delete them from the input folder too (see [Deleting unmatched files](#deleting-unmatched-files)).

**Run with `--dry-run` first** to preview the changes before saving anything:

```
python songcode_rename.py --dry-run
```

---

## What it does

### How a song is found
In this order:
1. **Title and artist** from the file name. It tolerates typos (`Roxxane`, `Jaano Gibbs`), reversed order, and artist names that are longer or shorter than the songlist (`Bon Jovi'Sambora'Bon Jovi`, `Gladys B.`).
2. **Title only**, when the artist is wrong. If several songs share the same title, it picks the one with the closest code (marked `[hinulaan sa title...]`, meaning "guessed from the title").
3. **Code only** in the file name (for example `04577.mid`), looked up in the songlist.
4. **Inside the MIDI** (track name and karaoke `@T` tags), when nothing can be found from the file name.

### The new name
- Format: `code - title - artist.mid`, taken from the songlist. The code is 5 digits (`00001`).
- If a song has several codes: the file's own code is kept if it is one of them; otherwise the first code in the songlist is used.
- An apostrophe `'` next to a bracket is removed (`Maskman'(Japanese Version)` becomes `Maskman (Japanese Version)`). Normal ones like `Livin' On A Prayer` or `11'11` are left alone.

### What goes into the output
- **Only renamed files.** Files that already have the correct name are left alone and not included.
- **No repeats:** renamed files are recorded in `rename_history.txt`. On the next run they are skipped (use `--redo` to do them again).
- If **nothing was renamed**, no output is created.

### Duplicates (same final name)
- The song's **other codes** in the songlist are used first.
- When the codes run out, the **extra copy is left out**. There is no `(2)` or `(3)`. It is listed under "Doble" (duplicates) and in the log, and stays in the input.

### Deleting unmatched files
- MIDI files that are not in the songlist are **left out of the output**.
- After saving, it asks whether to also delete them from the input folder (`y/n`). **This cannot be undone.**
- Safety check: if fewer than 10% of the MIDI files matched, the songlist is probably wrong, so nothing is deleted and a warning (BABALA) is shown.
- Songs that share a title but whose artist can't be determined are never deleted; they are listed as "Hindi nagalaw" (not touched).
- Files inside an input `.zip` are not removed from that zip itself.

### "Already have" (for example KaraoKanta v1.5.zip)
If you already have a zip of MIDI files that you don't want renamed:
- On the first run, if the input folder contains a `.zip`, it asks which one you **already have**. The answer is saved in `meron_na.txt`. Delete that file to be asked again.
- You can also use: `--have "KaraoKanta v1.5.zip"`.
- That zip is **never renamed or modified**, and is not included in the output.
- If a song is already in that zip (even under a different code or spelling), it is not included. Only the **missing ones** go into the output.
- If a zip with the same name already exists in `output_midifiles` (for example `tt.zip`), the missing songs are **added to it**. It is not replaced.

---

## Files it creates

In `output_midifiles`:

| File | Contents |
|---|---|
| The zip you named, or the `.mid` files | The renamed files |
| `rename_log.txt` | Full list: renamed, not touched, no match, duplicates, already have |
| `rename_history.txt` | Files already renamed (so they aren't repeated) |
| `kulang_songlist.txt` | Songs in the songlist that you **don't have a MIDI for yet** |

`kulang_songlist.txt` has two sections: **Kulang pa** (you have no code of that song at all) and **Kulang ang code** (you have the song, but under a different code). Songs found in the input, in the output zips, or in your "already have" zips are not listed.

---

## Options

| Option | What it does |
|---|---|
| `--dry-run` | Preview only; nothing is saved or deleted |
| `--zip NAME` | Zip right away using this name (no questions asked) |
| `--folder-only` | Don't zip (no questions asked) |
| `--have ZIP/FOLDER` | A zip or folder you already have (not renamed, not included) |
| `--delete-source` | Delete unmatched files from the input without asking |
| `--redo` | Redo files even if they were renamed before |
| `--include-unchanged` | Also include unchanged files in the output |
| `--strict-artist` | Don't search by title only; the artist must match |
| `--no-midi-meta` | Don't read the inside of MIDI files |
| `--no-kulang` | Don't create `kulang_songlist.txt` |
| `--pad N` | Number of digits in the code (default 5) |
| `--cutoff 0-1` | How strict typo matching is (default 0.85) |
| `--code-match 0-1` | How strict the lookup by the file's code is (default 0.75) |
| `-s`, `-i`, `-o` | Custom path for the songlist, input, and output |

Examples:

```
python songcode_rename.py --dry-run
python songcode_rename.py --zip platinum_shet
python songcode_rename.py --have "KaraoKanta v1.5.zip" --zip tt
```

---

## Things to keep in mind

- **Run `--dry-run` first**, especially with a new songlist or many files.
- A **title-only** search is a guess when the artist is wrong. If a different song has the same title, it may end up with the wrong song. Check the entries marked `[hinulaan sa title...]`. Use `--strict-artist` if you want it strict.
- Deleting from the input is **permanent**. Keep a backup before answering `y`.
- Files that are not `.mid`, `.midi`, or `.kar` are not included in the output.
- "Already have" works per song, not per code.
- `kulang_songlist.txt` uses what is in the input, in the zips inside `output_midifiles`, and in your "already have" zips. If you move the output zips elsewhere, they are no longer counted.

---

## Glossary of on-screen messages

| Tagalog | English |
|---|---|
| Na-rename | Renamed |
| Tama na | Already correct (left alone) |
| Hindi nagalaw | Not touched |
| Walang tugma sa songlist | No match in the songlist |
| Meron ka na | You already have it |
| Na-rename na dati (nilaktawan) | Renamed before (skipped) |
| Doble | Duplicate |
| Kulang pa | Still missing |
| Kulang ang code | Missing a code (you have the song under another code) |
| Burahin din ... (y/n) | Delete these too ... (y/n) |
| Hindi na ito mababawi | This cannot be undone |
| Buong listahan | Full list |
| Tapos | Done |

