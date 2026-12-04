# ダミー学生証をつくる

**本物の学生証と同じ位置・同じ高さ・同じ間隔で学籍番号を描いたダミー学生証を39枚作り、A4用紙に実物の大きさで並べたPDFを作る**  
印刷して切り取り、ケースに入れたものを、次回の時間にカメラで撮影して学習データにします。

**進め方**

- **JupyterLab**を想定しています。 ファイル名を`dummy_cards.ipynb` としています。

## 0. 準備

- 学籍番号は、**数字4桁 + 英字2文字 + 数字4桁** の10文字です。ダミーの番号はランダムに作り、数字の0〜9がまんべんなく出るように、そして英字のA〜Zが13枚ごとに1回ずつ出るようにします。13枚 × 3回 = **39枚**作ります。
- 本物と**正確に合わせる**のは、学籍番号の行です。番号を描く**位置**、文字の**高さ**、文字と文字の**間隔**の3つです。ここがずれると、本物の学生証を読むときに通用しません。
- 紫の帯やほかの文字は、**だいたい似ていれば**十分です。番号の読み取りには使わないからです。
- 学校のロゴは描きません。代わりに「**見本**」と入れて、本物の学生証と区別がつくようにします。
- 最後に、**A4用紙に実物の大きさで並べたPDF**と、**番号の一覧のCSV**を書き出します。

## 1. 本物の学生証を測る

ダミーの番号を本物と同じ場所に描くために、本物の学生証を定規で測ります。測るのは、ケースから出した**紙のカード**です。すべて**カードの左端・上端からの距離**で、単位はmmです。

| 変数名 | 測るところ | 仮の値 |
|---|---|---|
| `CARD_W_MM` | カードの横幅 | 86.0 |
| `CARD_H_MM` | カードの縦の長さ | 54.0 |
| `LABEL_LEFT_MM` | 左端から「学籍番号」という文字の左端まで | 15.2 |
| `ID_FIRST_LEFT_MM` | 左端から、番号の**1文字目**の左端まで | 34.4 |
| `ID_LAST_LEFT_MM` | 左端から、番号の**10文字目**の左端まで | 52.6 |
| `ID_TOP_MM` | 上端から、番号の文字の上端まで | 31.3 |
| `ID_HEIGHT_MM` | 番号の数字1文字の高さ | 3.1 |
| `ID_DIGIT_W_MM` | 番号の数字1文字(`0` など)の横幅 | 1.53 |

「仮の値」は写真から推定した値です。  
実際のサイズを最初のセルに入力します。

```python
# 測った値(単位: mm)
CARD_W_MM = 86.0
CARD_H_MM = 54.0
LABEL_LEFT_MM = 15.2
ID_FIRST_LEFT_MM = 34.4
ID_LAST_LEFT_MM = 52.6
ID_TOP_MM = 31.3
ID_HEIGHT_MM = 3.1
ID_DIGIT_W_MM = 1.53
```

### 演習 1-1 ・ 文字の間隔と、文字の下端の位置を計算する

測った値から、次の2つを計算して変数に入れ、表示してください。

- `PITCH_MM`: 番号の**1文字分の間隔**(1文字目の左端から2文字目の左端までの距離)
- `ID_BASELINE_MM`: 上端から番号の文字の**下端**までの距離

<details><summary>ヒント</summary>

1文字目の左端から10文字目の左端までの間には、間隔が**9つ**あります(10個ではありません)。

文字の下端は、「文字の上端」に「文字の高さ」を足した位置です。

</details>

## 2. mm をピクセルに変える

**1インチ(25.4mm)の中に何個の点を打つか**を **DPI** と言います。  
実際の印刷された学生証に合わせるため、 **300 DPI** で画像を作ります。

つまり、25.4mm が 300ピクセルになります。mm をピクセル数に変える関数を作っておきます。

```python
DPI = 300

def mm(v):
    """mm をピクセル数に変える"""
    return round(v / 25.4 * DPI)

print(mm(25.4))   # 300 になればOK
```

### 演習 2-1 ・ A4用紙とカードは何ピクセル？

A4用紙(横210mm × 縦297mm)と、カード(`CARD_W_MM` × `CARD_H_MM`)が、それぞれ何ピクセルになるかを表示してください。

## 3. カードの土台と紫の帯を描く

今回は **Pillow**(`PIL`)という画像のライブラリを使います。  
matplotlibと一緒にインストールされているので、追加のインストールは不要です。

OpenCVの画像は色の順番がBGRでしたが、**Pillowの画像はRGB**です。なので、matplotlibにそのまま渡して表示できます。

```python
from PIL import Image, ImageDraw, ImageFont
import matplotlib.pyplot as plt

def show(img, title=""):
    plt.figure(figsize=(6, 4))
    plt.imshow(img)          # Pillow の画像は RGB なので、そのまま表示できる
    plt.title(title)
    plt.axis("off")
    plt.show()

PAPER = (255, 255, 255)      # 紙の色(白)
MAGENTA = (165, 45, 125)     # 帯の色(紫)

w, h = mm(CARD_W_MM), mm(CARD_H_MM)
card = Image.new("RGB", (w, h), PAPER)     # 白いカード
draw = ImageDraw.Draw(card)                # このカードに描くための道具
show(card, "blank card")
```

本物の学生証の紫の帯は、上の端に細い帯があり、左上が大きな曲線になっています。この形を、次の3つの図形を重ねて作ります。

1. カード全体を紫で塗る
2. 右側の四角い部分を白で塗る(上の細い帯だけ紫が残る)
3. 大きな楕円を白で塗る(楕円の左上の曲線が、帯の曲線になる)

数字の 0.45 や 0.07 などは、本物の写真から測った「カードの幅・高さに対する割合」です。

```python
def draw_band(draw, w, h):
    draw.rectangle([0, 0, w, h], fill=MAGENTA)                                   # 1. 全体を紫に
    draw.rectangle([round(w * 0.45), round(h * 0.07), w, h], fill=PAPER)         # 2. 右側を白に
    draw.ellipse([round(w * 0.07), round(h * 0.07), round(w * 0.83), round(h * 1.93)],
                 fill=PAPER)                                                     # 3. 楕円を白に

draw_band(draw, w, h)
show(card, "band")
```

### 演習 3-1 ・ 楕円の形を確かめる

新しい白いカードを作り、3で使った楕円を、塗りつぶさずに**黒い線だけ**で描いて表示してください。楕円の下半分はどうなっていますか。

<details><summary>ヒント</summary>

`draw.ellipse` に `fill` ではなく `outline=(0, 0, 0)` と `width=5` を渡すと、線だけで描けます。新しいカードには、新しい `ImageDraw.Draw(...)` が必要です。

</details>

## 4. 日本語の文字を描く

OpenCVの `putText` は日本語を描けませんでした。Pillowは、**日本語のフォントファイル**を指定すれば日本語を描けます。自分のPCに合わせて `FONT_PATH` を書いてください。

| PC | `FONT_PATH` |
|---|---|
| Windows | `"C:/Windows/Fonts/msgothic.ttc"`(MSゴシック) |
| Mac | `"/System/Library/Fonts/ヒラギノ角ゴシック W3.ttc"` |

Windowsでも、区切りは `\` ではなく `/` で書きます。

文字を描く位置は `anchor` で決めます。`anchor="ls"` は、指定した点が文字の**左端(left)**で、**ベースライン(baseline)**になる、という意味です。ベースラインは、文字が乗っている線のことです。

```python
FONT_PATH = "C:/Windows/Fonts/msgothic.ttc"
INK = (20, 20, 20)     # 文字の色
STROKE = 1             # 本物の印字は少し太いので、文字を1ピクセル太らせる

def jp_font(size_px):
    return ImageFont.truetype(FONT_PATH, size_px)

text_font = jp_font(mm(3.8))
draw.text((mm(LABEL_LEFT_MM), mm(24.7)), "サンプル学科", font=text_font, fill=INK,
          anchor="ls", stroke_width=STROKE, stroke_fill=INK)
draw.text((mm(LABEL_LEFT_MM), mm(29.8)), "見本専攻", font=text_font, fill=INK,
          anchor="ls", stroke_width=STROKE, stroke_fill=INK)
show(card, "text")
```

### 演習 4-1 ・ 残りの文字を描く

同じ `card` に、次の3つを描き足して表示してください。

| 描く文字 | 位置(mm) | フォントの大きさ | 色 | anchor |
|---|---|---|---|---|
| `学籍番号` | 横 `LABEL_LEFT_MM`、縦 `ID_BASELINE_MM` | `text_font` | `INK` | `"ls"` |
| `見本 太郎` | 横 `LABEL_LEFT_MM + 3`、縦 44.0 | `jp_font(mm(6.0))` | `INK` | `"ls"` |
| `見本` | 横 `CARD_W_MM * 0.80`、縦 `CARD_H_MM * 0.28` | `jp_font(mm(7.0))` | `(150, 150, 150)` | `"ms"` |

`見本` は、本物ではロゴがある場所です。`anchor="ms"` は、指定した点が文字の**横の中央(middle)**で、ベースラインになる、という意味です。

<details><summary>ヒント</summary>

上のお手本の `draw.text(...)` と同じ形で、位置・文字・フォント・色・anchorを入れ替えます。位置は `mm()` でピクセルに変えるのを忘れずに。

</details>

## 5. 番号の文字の高さを、本物に合わせる

フォントの大きさ(ピクセル)は、文字そのものの高さではありません。数字の高さは、フォントの大きさよりも小さくなります。そこで、**実際に描いてみて、インクが付いた部分の大きさを測る**関数を用意します。

```python
def ink_size(ch, font):
    """1文字を実際に描いて、インクが付いた部分の幅と高さ(ピクセル)を測る"""
    left, top, right, bottom = font.getbbox(ch, anchor="ls")     # だいたいの大きさ
    img = Image.new("L", (right - left + 4, bottom - top + 4), 0)   # 黒い小さな画像
    ImageDraw.Draw(img).text((2 - left, 2 - top), ch, font=font, fill=255, anchor="ls",
                             stroke_width=STROKE, stroke_fill=255)    # 白で1文字描く
    x0, y0, x1, y1 = img.getbbox()                                   # 白い部分を囲む四角
    return x1 - x0, y1 - y0

print(ink_size("0", jp_font(50)))
```

`Image.new("L", ...)` の `"L"` は、白黒(明るさだけ)の画像という意味です。`img.getbbox()` は、黒(0)以外の部分を囲む四角形を返します。

### 演習 5-1 ・ ちょうどよいフォントの大きさを探す

数字 `"0"` の高さが `target_px` ピクセル以上になる、**一番小さいフォント**を返す関数 `font_for_height(target_px)` を作ってください。そして、本物の数字の高さ(`mm(ID_HEIGHT_MM)`)に合うフォントを変数 `id_font` に入れ、フォントの大きさと、数字 `"0"` の幅と高さを表示してください。

<details><summary>ヒント</summary>

フォントの大きさを `target_px` から始めて、1ずつ大きくしながら `ink_size("0", jp_font(大きさ))` で高さを測り、目標に届いたらそのフォントを返します。`while` を使うと書けます。

フォントの大きさは `id_font.size` で確かめられます。

</details>

## 6. 学籍番号を等間隔に描く

本物の学籍番号は、10文字が**等間隔**に並んでいます。ところが、普通にフォントで文字列を描くと、`1` は細く `A` は太い、というように文字ごとに幅が違い、間隔がそろいません。

そこで、**1文字ずつ**、決まった位置に描きます。i文字目(0から数える)の**中心**の位置は、次の式で決まります。

```
1文字目の左端 + 数字の幅の半分 + 間隔 × i
```

文字の中心に描くので、`anchor="ms"`(横の中央・ベースライン)を使います。こうすると、細い `1` や `I` もマスの中央に描かれます。本物の学生証も同じ並び方です。

### 演習 6-1 ・ 番号を描く関数を作る

学籍番号を1文字ずつ描く関数 `draw_id(draw, student_id, font)` を作ってください。描く位置の縦は `ID_BASELINE_MM` です。作ったら、`card` に `"2502AI1234"` を描いて表示しましょう。

<details><summary>ヒント</summary>

`for i, ch in enumerate(student_id):` で、何文字目か(`i`)と、その文字(`ch`)を順番に取り出せます。

中心の位置は `mm(ID_FIRST_LEFT_MM + ID_DIGIT_W_MM / 2 + PITCH_MM * i)` です。文字の太さ(`stroke_width`)も、ほかの文字と同じにしましょう。

</details>

### 演習 6-2 ・ 1枚のカードを作る関数にまとめる

ここまでの3〜6章の手順(白いカード → 帯 → 文字 → 番号)を、関数 `make_card(student_id, id_font)` にまとめてください。学籍番号を受け取って、**新しいカードの画像を返す**関数です。2つの番号で作って、並べて確かめましょう。

<details><summary>ヒント</summary>

関数の中で `Image.new(...)` と `ImageDraw.Draw(...)` から始めて、最後に `return card` します。`text_font` も関数の中で作り直すと、関数だけで完結します。

</details>

## 7. (発展)番号の文字の横幅を、本物に合わせる

本物の学生証の番号は、縦に細長い書体です。フォントによっては、本物より横に太く見えることがあります。そこで、1文字ずつ別の小さな画像に描き、**横幅だけ縮めて**から、カードに貼り付けます。縮める割合は、「本物の数字の幅 ÷ このフォントの数字の幅」で決めます。

時間がない人は、この章を飛ばして8章に進んでもかまいません。

```python
def glyph_image(ch, font):
    """1文字だけを白黒の画像に描き、インクのある横の範囲だけを残す"""
    left, top, right, bottom = font.getbbox(ch, anchor="ls")
    glyph = Image.new("L", (right - left, bottom - top), 0)
    ImageDraw.Draw(glyph).text((-left, -top), ch, font=font, fill=255, anchor="ls",
                               stroke_width=STROKE, stroke_fill=255)
    x0, _, x1, _ = glyph.getbbox()
    return glyph.crop((x0, 0, x1, glyph.height)), top    # top: ベースラインから文字の上端まで(マイナスの値)

def draw_id_condensed(card, student_id, font):
    zero, _ = glyph_image("0", font)
    scale = mm(ID_DIGIT_W_MM) / zero.width              # 本物の数字の幅 ÷ このフォントの数字の幅
    for i, ch in enumerate(student_id):
        glyph, top = glyph_image(ch, font)
        glyph = glyph.resize((max(1, round(glyph.width * scale)), glyph.height))   # 横だけ縮める
        cx = mm(ID_FIRST_LEFT_MM + ID_DIGIT_W_MM / 2 + PITCH_MM * i)
        ink = Image.new("RGB", glyph.size, INK)
        card.paste(ink, (cx - glyph.width // 2, mm(ID_BASELINE_MM) + top), mask=glyph)   # 白い部分だけ貼る
```

`card.paste(ink, 位置, mask=glyph)` は、`glyph` の白い部分の形だけ、`ink`(文字の色で塗った画像)を貼り付ける、という意味です。

### 演習 7-1 ・ make_card を横幅を合わせる版にする

6-2で作った `make_card` の中の `draw_id(draw, student_id, id_font)` の行を、`draw_id_condensed(card, student_id, id_font)` に書き換えて、同じ番号で作り直して表示してください。6-2のカードと比べて、番号の文字の形はどう変わりましたか。

## 8. 番号を39枚分つくる

ダミーの番号は、次のルールで作ります。

- 数字8桁(1〜4文字目、7〜10文字目)は、すべてランダムにする。
- 英字2文字(5〜6文字目)は、A〜Zの26文字を並べ替えて2文字ずつ使う。こうすると、**13枚でA〜Zがちょうど1回ずつ**出る。これを3回くり返して39枚にする。

`random.Random(0)` の `0` は乱数の種です。同じ値にしておけば、何回実行しても同じ番号の並びになります。

```python
import random
import string

def make_dummy_ids(rounds=3, seed=0):
    rng = random.Random(seed)
    ids = []
    for _ in range(rounds):
        letters = list(string.ascii_uppercase)     # ['A', 'B', ..., 'Z']
        rng.shuffle(letters)                        # 並べ替える
        for i in range(0, 26, 2):                   # 2文字ずつ取り出す(13回)
            digits = "".join(rng.choice("0123456789") for _ in range(8))
            ids.append(digits[:4] + letters[i] + letters[i + 1] + digits[4:])
    return ids

ids = make_dummy_ids()
print(len(ids), "枚:", ids[:3], "...")
```

### 演習 8-1 ・ 本当にまんべんなく出ているか確かめる

`ids` の中で、**英字のそれぞれ**と**数字のそれぞれ**が何回出てくるかを数えて表示してください。英字はすべて3回ずつになっていますか。

toy/realのときに「データの偏りを確かめる」ことを学びました。学習データを作ったら、まず偏りを確かめる習慣をつけましょう。

<details><summary>ヒント</summary>

`from collections import Counter` を使うと数えられます。英字は各番号の `[4:6]`、数字は `[:4]` と `[6:]` です。

</details>

## 9. A4用紙に並べて、PDFにする

カードをA4用紙に何枚並べられるかを計算します。用紙の端には余白(`MARGIN_MM`)を、カードとカードの間にはすき間(`GAP_MM`)をとります。

### 演習 9-1 ・ 1ページに何枚並ぶか計算する

余白12mm、すき間6mmのとき、A4用紙に**横に何枚**(`cols`)、**縦に何枚**(`rows`)並ぶかを計算して、1ページの枚数 `per_page` とあわせて表示してください。

<details><summary>ヒント</summary>

横の場合、使える幅は「210 − 余白×2」です。カード1枚とすき間1つで「カードの幅 + すき間」を使いますが、最後のカードの右にはすき間がいりません。なので、「(使える幅 + すき間)÷(カードの幅 + すき間)」の整数部分が枚数になります。

整数部分は `//` で求められます。結果は `int()` で整数にしておきましょう。

</details>

切り取るための目印(トンボ)は、カードの**四隅の外側**にだけ描きます。カードの周りを線で囲むと、切ったあとのカードの縁に線が残ることがあります。本物の学生証には縁の線がないので、余計な線があると、あとでカードの形を見つけるときにその線を拾ってしまうおそれがあります。

```python
def draw_crop_marks(draw, x, y, w, h):
    """カードの四隅の外側に、切り取り用の短い線を描く"""
    length, offset, color = mm(3), mm(1), (120, 120, 120)
    for cx, sx in ((x, -1), (x + w, 1)):           # 左の角(-1: 左へ)と右の角(+1: 右へ)
        for cy, sy in ((y, -1), (y + h, 1)):       # 上の角(-1: 上へ)と下の角(+1: 下へ)
            draw.line([(cx + sx * offset, cy), (cx + sx * (offset + length), cy)], fill=color, width=2)
            draw.line([(cx, cy + sy * offset), (cx, cy + sy * (offset + length))], fill=color, width=2)
```

### 演習 9-2(チャレンジ) ・ ページにカードを並べる

次のコードを入力し、`___` の部分を埋めて完成させてください。k枚目のカードを貼る位置 `x`, `y`(ピクセル)を計算します。

<details><summary>ヒント</summary>

横の位置は「余白 + c枚分の(カードの幅 + すき間)」です。縦も同じ考え方で、r行分を足します。

すべてピクセルで計算するので、`mm(MARGIN_MM)`、`card_w`、`mm(GAP_MM)` を使います。

</details>

```python
def layout_pages(ids, id_font):
    card_w, card_h = mm(CARD_W_MM), mm(CARD_H_MM)
    pages = []
    for start in range(0, len(ids), per_page):           # per_page 枚ずつ1ページにする
        page = Image.new("RGB", (mm(210), mm(297)), "white")
        draw = ImageDraw.Draw(page)
        for k, student_id in enumerate(ids[start:start + per_page]):
            r, c = divmod(k, cols)                        # k枚目は r行目・c列目(0から数える)
            x = ___
            y = ___
            page.paste(make_card(student_id, id_font), (x, y))
            draw_crop_marks(draw, x, y, card_w, card_h)
        pages.append(page)
    return pages

pages = layout_pages(ids, id_font)
print(len(pages), "ページ")
show(pages[0], "page 1")
```

### 演習 9-3 ・ PDFとCSVに保存する

1. `pages` を、1つのPDFファイル `dummy_cards.pdf` に保存してください。
2. カードの番号(1から)、学籍番号、何ページ目か、の3列を、CSVファイル `dummy_cards.csv` に保存してください。撮影のときに、このCSVを見ながら全部のカードを撮れたか確かめます。

<details><summary>ヒント</summary>

複数ページのPDFは、1ページ目の `save` に `save_all=True` と `append_images=残りのページ` を渡すと作れます。さらに `resolution=DPI` を渡すと、PDFに「300 DPIの画像」という情報が入り、実物の大きさで印刷されます。`quality=95` も渡すと、画像の圧縮による文字の縁のにじみが減ります。

CSVは `import csv` して、`csv.writer` の `writerow` で1行ずつ書きます。何ページ目かは `i // per_page + 1` で求められます。

</details>

## 10. 印刷して、本物と比べる

1. `dummy_cards.pdf` を開いて印刷します。用紙はA4、**カラー**で印刷します。
2. 印刷の設定で、大きさを「**実際のサイズ**」または「**100%**」にします。「用紙に合わせる」になっていると、少し縮小されて、本物と大きさが合わなくなります。
3. 印刷したら、**定規でカードの横幅を測ります**。`CARD_W_MM` と同じになっていればOKです。
4. 1枚を切り取り、本物の学生証と並べて、**番号の位置・文字の高さ・間隔**が合っているか確かめます。ずれていたら1章の値を直して、もう一度PDFを作ります。
5. 合っていたら、全部のカードをトンボに沿って切り取り、**本物と同じ種類のビニールケース**に入れます。本物はケースに入った状態で撮影するので、ダミーも同じ条件にそろえます。

## 11. 次は撮影

次の時間は、ケースに入れたダミー学生証を、Webカメラで撮影します。撮影した画像は、**学籍番号ごとにフォルダを分けて**保存します(例: `captures/2502AI1234/`)。フォルダの名前がそのまま正解ラベルになるので、あとで学習データとして使いやすくなります。

撮影するときは、1コマ目で話した「データ設計の3原則」の3つ目を思い出してください。**角度・明るさ・距離を変えて**、1枚のカードを何回も撮ります。

## まとめ

- 本物と正確に合わせるのは、番号の**位置・高さ・間隔**だけ。測った値から計算して描いた。
- mm を DPI でピクセルに変えると、**実物の大きさで印刷**できる。
- 等間隔の番号は、**1文字ずつマスの中央に**描くと作れる。
- 番号は、数字はランダム、英字は**13枚でA〜Zが1回ずつ**出るように作り、偏りを数えて確かめた。
- 切り取りの目印はカードの**外側**に描く。本物にない線をカードに付けない。
