# MRG Textile Library

The shared library of the **Textile Simulation** app (Materiability Research Group): the textiles we print on and the filaments and pellets we print with.

The app downloads the two files on every start and on **Reload** in the inspector, on Mac and Windows alike. Without a connection it uses the last downloaded copy. Shared entries appear first in the app's library and are read-only there; **Duplicate** makes a personal copy to change.

| File | Content |
|---|---|
| `textilien.json` | textiles (format `textile-simulation/textilien/1`) |
| `materialien.json` | filaments and pellets (format `textile-simulation/materialien/1`) |

## Adding or changing an entry

Open a pull request against `main`. Once it is merged, everyone has it on their next start or Reload (GitHub's raw file cache can take up to about five minutes).

- **Keep ids stable.** Saved scenarios refer to an entry by its `id`; renaming one breaks them. A new entry gets a new, unique id.
- The quickest way to a new entry: make it in the app (Library › New or Duplicate), then copy it from your own file (`Bibliothek/textilien.json` or `materialien.json` in the app's data folder, “Show in Finder” in the library) into the file here.
- Check that the file is valid JSON before the pull request; the app ignores a file that does not parse and keeps the last good copy.

## Units

Textiles (`spec`):

- `warp` = length direction (X, the less stretchy one), `weft` = cross direction (Y).
- `curve`: measured tensile curve, pairs `[strain, force]`, strain as a fraction (0.3 = 30 %), force in **N per mm** of strip width. In the app's library editor you enter “strain %; force N” plus the strip width; it converts.
- `poisson`: narrowing across under tension along X (warp → weft).
- `arealDensity` g/m², `thickness` mm.

Materials (`spec`): `modulus` MPa, `density` g/cm³, temperatures °C. `match` lists the G-code filament names an entry stands for.

`meta` is free text: name, manufacturer, article, composition, source, date measured.

## Sources

The textile values are our own tensile tests (spring scale + photo, 50 mm strips, unloading curve). The material values are from the manufacturers' data sheets named in each entry's `quelle`; values not on a sheet are marked as estimates in `hinweis`.
