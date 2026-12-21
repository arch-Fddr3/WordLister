# WordLister
[![Downloads](https://img.shields.io/github/downloads/arch-Fddr3/WordLister/latest/total?label=Downloads&style=plastic&color=A85316)](https://github.com/arch-Fddr3/WordLister/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/arch-Fddr3/WordLister?label=Version&style=plastic&color=2ea44f)](https://github.com/arch-Fddr3/WordLister/releases/latest)
[![Top Language](https://img.shields.io/github/languages/top/arch-Fddr3/WordLister?label=Python&style=plastic&color=3776AB)](https://github.com/arch-Fddr3/WordLister)
[![Windows .zip](https://img.shields.io/badge/Windows%20.zip-7%20MB?label=Size&style=plastic&color=9b42c2)](https://github.com/arch-Fddr3/WordLister/releases/latest)
[![Linux .tar.gz](https://img.shields.io/badge/Linux%20.tar.gz-8.2%20MB?labe=Size&style=plastic&color=9b42c2)](https://github.com/arch-Fddr3/WordLister/releases/latest)

WordLister is a lightweight Python CLI tool for generating custom wordlists from text or files.

## Features

- Generate wordlists from text or input files

- Uppercase, lowercase, and mixed modes (Mixed mode generates uppercase, lowercase, and words with mixed capitalization.)

- Choose which generation to start word generation from

- Custom word limit

- Output file size estimation

- Uses low RAM

- Output to `.txt` file

- Configuration save option for better customization

## Requirements

- Python: `3.8 or newer`

## Installation

### File .zip

- Extract the .zip file in the desired folder

### File .tar.gz

- Extract the archive: `tar -xzf wordlister-x.x.x-linux-x64.tar.gz`

- Make the binary executable: `chmod +x wordlister`

### From terminal

```bash
git clone https://github.com/arch-Fddr3/WordLister.git

```

## Usage

### Windows usage example

```bash
.\wordlister.exe -i "Lucas 1990 ! @ #" -n 10000 -m -o Lucas.txt

```

### Linux usage example

```bash
./wordlister -i "Lucas 1990 ! @ #" -n 10000 -m -o Lucas.txt

```

### Python usage example

- Linux

```bash
python3 wordlister.py -i "Lucas 1990 ! @ #" -n 10000 -m -o Lucas.txt

```

- Windows

```bash
py wordlister.py -i "Lucas 1990 ! @ #" -n 10000 -m -o Lucas.txt

```

> see Lucas.txt for example result file
