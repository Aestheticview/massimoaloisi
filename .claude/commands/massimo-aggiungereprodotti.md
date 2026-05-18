# massimo-aggiungereprodotti

納品書（イタリア語・英語）の画像から商品情報を抽出し、products.json に追記するコマンド。

**引数**: `$ARGUMENTS` = 納品書画像のパス

---

## 処理手順

### Step 1 — 画像解析

`$ARGUMENTS` のパスにある画像ファイルを Read ツールで読み込み、以下のフィールドを抽出せよ。

| フィールド | 内容 | 備考 |
|---|---|---|
| `nome` | 商品名 | イタリア語そのまま |
| `prezzo` | 販売価格（€） | 数値のみ（integer） |
| `costo` | 仕入れ価格（€） | 数値のみ（integer） |
| `data_acquisto` | 仕入れ日 | YYYY-MM-DD 形式 |
| `fornitore` | 発行元のサプライヤー名 | |
| `fattura_n` | インボイス番号 | |
| `colore` | カラー（イタリア語） | |
| `materiale` | 素材（例: 100% Lino） | |
| `paese_origine` | 原産国 | "Made in" / "Paese d'origine" から |
| `stock` | サイズ別数量 | 通常: `{"XS":0,"S":0,"M":0,"L":0,"XL":0}`、パンツ系: `{"42":0,"44":0,"46":0,"48":0,"50":0}` |

`categoria` は商品名から以下で判断する:
- Giacca → Jacket（コード: GC）
- Blazer → Blazer（コード: BZ）
- Abito → Dress（コード: AB）
- Camicia → Shirt（コード: CM）
- Top → Top（コード: TP）
- Pantaloni → Pants（コード: PN）
- Gonna → Skirt（コード: GN）
- Cardigan → Cardigan（コード: CD）
- Polo → Polo（コード: PL）
- Completo → Suit（コード: CO）
- Maglione → Sweater（コード: MG）
- Cappotto → Coat（コード: CP）

`collezione` は `data_acquisto` の月から推定する:
- 1〜6月 → `SS {YYYY}`（例: SS 2025）
- 7〜12月 → `FW {YYYY}`（例: FW 2025）

---

### Step 2 — 対話確認

抽出が完了したら、以下の項目をユーザーに確認する。抽出できた項目は省略してよい。

**確認リスト:**

1. **linea**: `D`（Donna/Women）、`U`（Uomo/Men）、`US`（Unisex）のどれか
2. **colore_code**: 抽出した `colore` に基づき以下の表から自動マッピングし、合っているか確認する  
   NA=Naturale / AV=Avorio / BI=Bianco / EC=Écru / SA=Sabbia / BE=Beige / CA=Cammello / GR=Grigio / NR=Nero / BL=Blu / MR=Marrone / VE=Verde / RS=Rosso / RP=Rosa / GI=Giallo / AR=Arancione / VI=Viola / BG=Borgogna / TC=Turchese
3. **cura**: 洗濯・ケア方法（例: Lavaggio a mano / Lavaggio in lavatrice a 30° / Solo lavaggio a secco）。納品書に記載があればスキップ。
4. **note_ai**: AI説明文生成用の特徴メモ（例: oversize, artigianale, destrutturato）。3〜5ワード程度。
5. **immagine**: 対応する画像ファイル名（例: p04.jpeg）。`images/prodotti/` 以下のファイルを参照。
6. **stato**: 公開ステータス（デフォルト: "公開"）。変更が必要な場合のみ確認する。

---

### Step 3 — SKU 自動生成

以下のルールで SKU を生成する:

```
MA-{SEASON}-{LINEA}-{CATCODE}-{NUM:02d}-{SIZE}-{COLOR}
例: MA-PE25-D-GC-01-M-NA
```

- **SEASON**: data_acquisto の月で判定
  - 1〜6月 → `PE{年2桁}`（例: 2025年3月 → `PE25`）
  - 7〜12月 → `AI{年2桁}`（例: 2025年9月 → `AI25`）
- **LINEA**: D / U / US
- **CATCODE**: GC / BZ / AB / CM / TP / PN / GN / CD / PL / CO / MG / CP
- **NUM**: `/Users/coco/dev-projects/cult-fashion/products.json` を読み込み、同一ライン（linea）×同一カテゴリコード（CATCODE）の既存 SKU から最大番号を取得し +1 する。存在しない場合は `01`。
- **SIZE**: デフォルトは `M`。カテゴリが PN または CO の場合は `46`。
- **COLOR**: colore_code

---

### Step 4 — products.json 追記

1. `/Users/coco/dev-projects/cult-fashion/products.json` が存在するか確認する
2. 存在しない場合は `[]` を内容として新規作成する
3. 既存 JSON を Read して配列にパースし、新規レコードを push する
4. 以下のスキーマで Write する（フィールド順を守ること）:

```json
{
  "sku": "...",
  "nome": "...",
  "prezzo": 0,
  "costo": 0,
  "data_acquisto": "YYYY-MM-DD",
  "fornitore": "...",
  "fattura_n": "...",
  "categoria": "...",
  "linea": "D",
  "collezione": "SS 2025",
  "colore": "...",
  "colore_code": "...",
  "materiale": "...",
  "cura": "...",
  "paese_origine": "Italy",
  "note_ai": "...",
  "descrizione": "",
  "stato": "公開",
  "immagine": "...",
  "stock": {}
}
```

> `descrizione` は常に空文字列で追記する（別途 AI 生成ステップで埋める）。

---

### Step 5 — sku-master.md 再生成

`/Users/coco/dev-projects/cult-fashion/products.json` の全件から以下のマークダウンを生成し、`/Users/coco/dev-projects/cult-fashion/sku-master.md` を上書きする。

**フォーマット:**

```markdown
# Massimo Aloisi — SKU Master

_最終更新: {今日の日付}_

---

## Donna

| SKU | 商品名 | 価格 | 仕入れ | サイズ展開 | カラー | 素材 | コレクション | 在庫合計 | ステータス |
|-----|--------|------|--------|-----------|--------|------|------------|---------|---------|
| ... | ... | €... | €... | S/M/L... | ... | ... | SS 2025 | ... | ... |

---

## Uomo

（同形式）

---

## Unisex

（同形式）

---

## ⚠️ 要確認リスト

### descrizione 未記入

| SKU | 商品名 |
|-----|--------|
| ... | ... |

### 非公開

| SKU | 商品名 | ステータス |
|-----|--------|-----------|
| ... | ... | ... |
```

- 「在庫合計」は stock の全サイズの数量を合算した整数
- linea が D → Donna セクション、U → Uomo、US → Unisex に配置
- 該当するセクションに商品が 0 件の場合はセクション自体を省略する
- ⚠️ 要確認リストに該当がなければそのサブセクションも省略する

---

### Step 6 — 完了レポート

追記した商品の全フィールドをイタリア語ラベルで見やすく表示し、完了を伝える。

例:
```
✅ Prodotto registrato con successo.

SKU: MA-PE25-D-GC-01-M-NA
Nome: Giacca Lino
Prezzo di vendita: €220 / Costo: €95
Categoria: Jacket（GC）| Linea: Donna
Collezione: SS 2025
Colore: Naturale（NA）| Materiale: 100% Lino
Cura: Lavaggio a mano
Paese d'origine: Italy
Fattura n.: INV-2025-0312（Tessuti Milano S.r.l.）
Data acquisto: 2025-03-10
Stock: S×3 / M×5 / L×2（totale 10 pezzi）
Immagine: p04.jpeg
Stato: 公開

sku-master.md è stato rigenerato.
```
