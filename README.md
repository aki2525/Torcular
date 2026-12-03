# Torcular

[日本語](#日本語) | [English](#english)

## 日本語

Motorola MC6800/6801 の逆アセンブラです。

### ライセンス

MIT License

### 特徴

- ラベル、コメント、データ領域を「プロジェクトファイル」で管理できます。
- プロジェクトファイルの定義を反映した逆アセンブルファイルを作成できます。
- クロスリファレンスファイルとバイナリダンプファイルも作成できます。

### 使用言語

C/C++(クラスを使っているだけで、難しいものではありません)

### 環境

- Windows 11
- Visual Studio 2022

### Build方法

1. Visual Studio 2022 で `Torcular.sln` を開きます。
2. Solution Platform が `x64`、Solution構成が `Debug` または `Release` であることを確認します。
3. Visual Studio の Build または Run で実行します。

### 使い方

`Torcular.exe` を実行するとウィンドウが開きます。基本的な流れは、次のとおりです。

1. バイナリファイルを開きます。
2. 逆アセンブルファイルを作成します。

ラベルやコメントを付けたい場合は、次の流れがおすすめです。

1. バイナリファイルを開きます。
2. プロジェクトファイルをエクスポートします。
3. エディタでプロジェクトファイルを編集します(ラベル、コメント、データ領域など)。
4. プロジェクトファイルをインポートします。
5. 逆アセンブルファイルを作成します。

### メニュー

#### [File] - [Open Binary File...]

バイナリファイルを開きます。対応しているのは、通常のバイナリファイルのみです。

2つのオプションがあります。

- **Use internal I/O and control registers**:MC6801などのメモリマップドI/Oの定義を有効にするかどうかを設定します。有効にすると、その定義はプロジェクトファイルの `EQU` にも書き出されます。
- **Address**:`Auto` と `Set` があります。`Auto` は、バイナリファイルの末尾が `$FFFF` になる位置に読み込みます。`Set` を選ぶと、読み込むアドレスを設定できます。

#### [File] - [Make Disassemble File...]

逆アセンブルを行い、ファイルに書き出します。10個のオプションがあります。

- **View Address**:アドレスも併せて表示するかどうかを設定します。
- **View Machine code**:マシンコードも併せて表示するかどうかを設定します。
- **View Label Comment**:ラベルへのコメントを表示するかどうかを設定します。
- **View EQU Comment**:`EQU` へのコメントを表示するかどうかを設定します。
- **View Label Colon**:ラベルの表示に `:` を含めるかどうかを設定します。
- **View Referenced From**:そのラベルが `jmp` や `jsr` などで、どのアドレスから使われているかを表示します。
- **Use DB (means FCB)**:`FCB` を `DB` と表記するかどうかを選択できます(Intel系CPUになじみのある方向け)。
- **Use DW (means FDB)**:`FDB` を `DW` と表記するかどうかを選択できます(Intel系CPUになじみのある方向け)。
- **Use DC (means FCC)**:`FCC` を `DC` と表記するかどうかを選択できます(Intel系CPUになじみのある方向け)。
- **Tab Size**:`4` または `8` を選択できます。

#### [File] - [Make Cross reference File...]

クロスリファレンスファイルを作成します。

#### [File] - [Make Binary dump File...]

バイナリダンプファイルを作成します。

#### [File] - [Import Project File...]

プロジェクトファイルを読み込みます。

#### [File] - [Export Project File...]

プロジェクトファイルを書き出します。バイナリファイルを開いていない場合は、エクスポートできません。

#### [File] - [Exit]

Torcular を終了します。

#### [Option] - [Select Font...]

表示フォントを設定します。

#### [Help] - [About...]

バージョン情報を表示します。

### プロジェクトファイル

プロジェクトファイル(`.prj68`)は、逆アセンブルの作業内容(ラベル、コメント、データ領域の定義)をテキスト形式で保存するファイルです。エクスポートして保存し、インポートして作業を再開できます。テキストファイルなので、エディタで直接編集することもできます。

書式は以下のとおりですが、まずはバイナリファイルを開いてプロジェクトファイルをエクスポートし、そのファイルを編集することをおすすめします。

#### 書式

`;` または `#` で始まる行はコメントです。キーワードは大文字小文字を区別しません。アドレスは16進数で、`$` は省略できます。ただし `ORG` だけは、`$` なしだと10進数として扱われます。

```text
BinFile : path\to\program.bin
ORG : $C000

LABEL :
$C000 : Reset        ; エントリポイント
$C010 : MainLoop
$C010 : Loop0        ; 同じアドレスの別名

EQU :
$0080 : WorkBuf      ; ゼロページのワークエリア

DATA :
$C100-$C1FF : DB
$C200-$C21F : DW
$C300-$C31F : DC
$C400 : DB
```

| キーワード | 内容 |
|---|---|
| `BinFile :` | 逆アセンブルするバイナリファイル(インポート時に自動で読み込まれます) |
| `ORG :` | 開始アドレス(`$` 付きなら16進、なしなら10進) |
| `LABEL :` | `アドレス : 名前  [; コメント]` ― コード上のラベル |
| `EQU :` | `アドレス : 名前  [; コメント]` ― I/Oレジスタ、RAMなどの名前の定義 |
| `DATA :` | `開始[-終了] : 種別` ― コードではなくデータとして扱う領域(種別を省略すると DB) |

データの種別:

| 種別 | 内容 |
|---|---|
| `DB` (FCB) | バイトデータ |
| `DW` (FDB) | ワード(16bit)データ |
| `DC` (FCC) | 文字列。終端の `\0` を置かず、最後の1文字の bit7 を立てて終わりを示す形式 |

プロジェクトファイル内の種別は、メニューの `Use DB / DW / DC` の設定にかかわらず、常に `DB` / `DW` / `DC` です。

#### 注意事項

- アドレスの範囲は 0〜65535 です。
- ラベル名に空白は使えません(空白までが名前で、`;` 以降がコメントです)。ラベルとコメントは、それぞれ255文字までです。
- 同じアドレスに複数の `LABEL` / `EQU` 行を書くと、すべて別名として登録されます。同じ名前を重複して書いた場合は1つにまとめられ、コメントは後の内容で更新されます。
- アドレスに名前を登録していない場合は、`LC000` のように `L` とアドレス4桁の名前が自動で付きます。名前を登録すると、この自動名は置き換わります。
- 内蔵I/Oレジスタを有効にしている場合、`EQU` にはその定義が含まれます。
- エクスポート時には、`;` や `#` で始まる行は保存されません。エクスポートし直すと、手書きの説明行は失われます。
- ファイルの文字コードは、システムのANSIコードページ(日本語環境ではShift_JIS)です。日本語のコメントを書く場合は、エディタでもこの文字コードで保存してください(UTF-8で保存すると、文字化けします)。
- エクスポートは `LABEL` → `EQU` → `DATA` の順に書き出します。手で編集するときは、`EQU` を `DATA` より前に書いてください。
- インポートすると、現在のラベルとデータ定義は破棄され、ファイルの内容に置き換わります。`BinFile` が自動で読み込まれるため、先にバイナリファイルを開く必要はありません。

## English

A disassembler for the Motorola MC6800/6801.

### License

MIT License

### Features

- Manage labels, comments and data regions with a "project file".
- Create a disassembly file that reflects the definitions in the project file.
- Also create a cross reference file and a binary dump file.

### Language

C/C++ (classes are used, but nothing difficult)

### Environment

- Windows 11
- Visual Studio 2022

### Build

1. Open `Torcular.sln` in Visual Studio 2022.
2. Make sure the Solution Platform is `x64` and the Solution Configuration is `Debug` or `Release`.
3. Build or Run from Visual Studio.

### Usage

Run `Torcular.exe` and a window opens. The basic flow is:

1. Open a binary file.
2. Create a disassembly file.

If you want to add labels and comments, this flow is recommended:

1. Open a binary file.
2. Export a project file.
3. Edit the project file in a text editor (labels, comments, data regions, etc.).
4. Import the project file.
5. Create a disassembly file.

### Menu

#### [File] - [Open Binary File...]

Opens a binary file. Only plain binary files are supported.

There are two options.

- **Use internal I/O and control registers**: Enables the memory mapped I/O definitions, such as those of the MC6801. When enabled, these definitions are also written to the `EQU` section of the project file.
- **Address**: `Auto` or `Set`. `Auto` loads the binary file so that its last byte is at `$FFFF`. With `Set`, you specify the load address yourself.

#### [File] - [Make Disassemble File...]

Disassembles the binary and writes the result to a file. There are 10 options.

- **View Address**: Show the address as well.
- **View Machine code**: Show the machine code as well.
- **View Label Comment**: Show the comments attached to labels.
- **View EQU Comment**: Show the comments attached to `EQU` entries.
- **View Label Colon**: Include `:` after labels.
- **View Referenced From**: Show from which addresses a label is used, by `jmp`, `jsr`, etc.
- **Use DB (means FCB)**: Write `FCB` as `DB` (for those familiar with Intel CPUs).
- **Use DW (means FDB)**: Write `FDB` as `DW` (for those familiar with Intel CPUs).
- **Use DC (means FCC)**: Write `FCC` as `DC` (for those familiar with Intel CPUs).
- **Tab Size**: Choose `4` or `8`.

#### [File] - [Make Cross reference File...]

Creates a cross reference file.

#### [File] - [Make Binary dump File...]

Creates a binary dump file.

#### [File] - [Import Project File...]

Loads a project file.

#### [File] - [Export Project File...]

Writes a project file. Export is not possible unless a binary file is open.

#### [File] - [Exit]

Exits Torcular.

#### [Option] - [Select Font...]

Sets the display font.

#### [Help] - [About...]

Shows the version information.

### Project File

A project file (`.prj68`) stores your disassembly work (labels, comments and data region definitions) as plain text. Export it to save your work, and import it to pick up where you left off. Since it is a text file, you can also edit it by hand.

The format is described below, but we recommend that you first open a binary file, export a project file, and then edit that file.

#### Format

Lines starting with `;` or `#` are comments. Keywords are case-insensitive. Addresses are hexadecimal, and the `$` prefix is optional. Only `ORG` is different: without `$`, its value is read as decimal.

```text
BinFile : path\to\program.bin
ORG : $C000

LABEL :
$C000 : Reset        ; entry point
$C010 : MainLoop
$C010 : Loop0        ; alias for the same address

EQU :
$0080 : WorkBuf      ; zero-page work area

DATA :
$C100-$C1FF : DB
$C200-$C21F : DW
$C300-$C31F : DC
$C400 : DB
```

| Keyword | Description |
|---|---|
| `BinFile :` | Binary file to disassemble (loaded automatically on import) |
| `ORG :` | Start address (hex with `$`, decimal without) |
| `LABEL :` | `address : name  [; comment]` - labels in code |
| `EQU :` | `address : name  [; comment]` - definitions for I/O registers, RAM, etc. |
| `DATA :` | `start[-end] : type` - regions treated as data, not code (type defaults to DB) |

Data types:

| Type | Meaning |
|---|---|
| `DB` (FCB) | Byte data |
| `DW` (FDB) | Word (16-bit) data |
| `DC` (FCC) | String that ends by setting bit 7 of its last character, instead of a terminating `\0` |

In a project file, the type is always written as `DB` / `DW` / `DC`, regardless of the `Use DB / DW / DC` menu settings.

#### Notes

- Addresses range from 0 to 65535.
- Label names cannot contain spaces (the name ends at the first space, and everything after `;` is the comment). Labels and comments can each be up to 255 characters long.
- Multiple `LABEL` / `EQU` lines for the same address are all registered as aliases. A duplicate name is merged into one entry, and its comment is updated with the later one.
- An address with no registered name automatically gets a name such as `LC000` (`L` followed by the 4-digit address). Registering a name replaces this automatic name.
- If the built-in I/O registers are enabled, their definitions are included in `EQU`.
- Lines starting with `;` or `#` are not saved on export. If you export again, your handwritten notes are lost.
- The file uses the system ANSI code page (Shift_JIS on Japanese Windows). If you write non-ASCII comments, save the file in this encoding in your editor (saving as UTF-8 will garble them).
- Export writes the sections in the order `LABEL`, `EQU`, `DATA`. When editing by hand, write `EQU` before `DATA`.
- Importing discards the current labels and data definitions and replaces them with the contents of the file. `BinFile` is loaded automatically, so you do not need to open the binary file first.
