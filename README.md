# Visualizing Pi

> Turn the digits of π into a compact red-and-blue pixel map.

`Visualizing Pi` is a small, dependency-free Java program that reads digits of pi and renders the first **980,100 decimal digits** as a `990 × 990` PNG. Even digits become blue pixels, odd digits become red pixels, creating a simple visual fingerprint of π.

## How it works

| Digit | Pixel color |
| :---: | :---: |
| `0, 2, 4, 6, 8` | 🔵 Blue |
| `1, 3, 5, 7, 9` | 🔴 Red |

The input is read from left to right after its first two characters (normally `3.`), then written across the image row by row. The generated file is always named **`PiPixelOutput.png`**.

## Quick start

### Requirements

- A Java Development Kit (JDK 8 or newer)
- A plain-text or gzip-compressed file containing pi in the form `3.14159...`

### Compile and run

```bash
javac NumberCounter2.java
java NumberCounter2 path/to/pi.txt
```

To use a gzip-compressed source, pass its `.gz` path instead:

```bash
java NumberCounter2 path/to/pi.txt.gz
```

> [!NOTE]
> Running without an argument looks for `pi6.txt` in the current directory. The large source dataset is not included in this repository, so supply your own digits file. Gzip input is expanded beside the archive before rendering and therefore requires enough disk space and memory for decompression.

## Output

After processing up to 990 rows, open `PiPixelOutput.png` in any image viewer. The program also prints each processed digit and completed row number to the terminal, so large inputs produce substantial console output.

## Project structure

```text
.
├── NumberCounter2.java  # Image-generation program
├── README.md            # Project documentation
└── READ                 # Legacy dataset-size note
```

## License

No license is currently provided. All rights remain with the repository's copyright holders.
