# akubun-writing

『悪文』（岩淵悦太郎 編著）の考え方をもとに、日本語の文章を読者本位で診断・推敲・改稿するための Codex skill です。

この skill は、単なる誤字脱字チェックや文法検査ではなく、

- どこで読者が迷うか
- どこで文の筋が切れるか
- どこで修飾や接続が曖昧になるか
- どこで語の選び方や敬語が文章全体を損なうか

を見つけて、構成から語句まで順に立て直すことを目的にしています。

## できること

- 日本語の草稿レビュー
- 日本語の全文改稿
- わかりにくい説明文の整理
- 報告書、案内文、メール、Web コピー、スピーチ原稿の明晰化
- 翻訳調の日本語を、自然で通りのよい日本語へ改稿
- 敬語と文体の統一

## 向いている文章

- メール
- 案内文
- 報告書
- 論説・エッセイ
- マニュアル
- スピーチ原稿
- 広報文
- Web コピー
- 日本語訳の自然化

## 向いていない、または慎重に使うべき文章

- 詩
- 小説
- 意図的に晦渋さや揺れを残す文体
- 文章の「わかりにくさ」自体が表現上の効果になっている作品

その場合でも、構成整理や語感調整など一部だけ使うことはできます。

## 特徴

この skill は次の順で文章を見ます。

1. 目的・読者・媒体を定める
2. 段落構成と全体の並べ方を見る
3. 文の長さ、切れ目、接続を直す
4. 主述、省略、並列、助詞、副詞の収まりを直す
5. 修飾関係と句読点を整える
6. 語彙、敬語、文体をならす

つまり、語句の磨き込みより先に、文章の骨組みを直します。

## 含まれているもの

このリポジトリには、skill 本体と補助参照ファイルが入っています。

- `akubun-writing/SKILL.md`
  skill 本体。トリガー条件、作業方針、タスク別の使い方を記述。
- `akubun-writing/agents/openai.yaml`
  UI 向けメタデータ。
- `akubun-writing/references/book-analysis.md`
  本の全体整理、章ごとの要点、現代化の方針。
- `akubun-writing/references/diagnostic-checklist.md`
  標準診断チェックリスト。
- `akubun-writing/references/revision-patterns.md`
  実際の改稿パターン集。
- `akubun-writing/references/fifty-rules.md`
  『悪文』終章の「五十か条」を現代向けに言い換えた短い確認表。

## インストール

### 方法 1: 手動で入れる

Codex の user skills ディレクトリに `akubun-writing` フォルダを置きます。

```bash
mkdir -p ~/.codex/skills
cp -R akubun-writing ~/.codex/skills/
```

その後、Codex を再起動してください。

### 方法 2: GitHub 上のこのリポジトリから入れる

このリポジトリが `https://github.com/<owner>/akubun-writing-skill` に公開されていると仮定すると、リポジトリを clone して skill フォルダだけを配置できます。

```bash
git clone https://github.com/<owner>/akubun-writing-skill.git
mkdir -p ~/.codex/skills
cp -R akubun-writing-skill/akubun-writing ~/.codex/skills/
```

その後、Codex を再起動してください。

### 方法 3: GitHub URL から installer を使う

Codex 環境に `skill-installer` がある場合は、GitHub 上の skill パスを指定して入れられます。

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/akubun-writing-skill \
  --path akubun-writing
```

その後、Codex を再起動してください。

## 使い方の例

### 例 1: 草稿をレビューする

```text
$akubun-writing を使って、この案内文の問題点を重要度順に指摘し、必要なら改稿案も出してください。
```

### 例 2: 全文を改稿する

```text
$akubun-writing を使って、この報告書を、意味を変えずに、もっと通りのよい日本語に書き直してください。
```

### 例 3: 翻訳文を自然化する

```text
$akubun-writing を使って、この英語からの翻訳文を、直訳調を減らして自然な日本語に整えてください。
```

### 例 4: 敬語と文体だけ整える

```text
$akubun-writing を使って、このメールの敬語と文体の不統一だけを直してください。内容は変えないでください。
```

## この skill の編集方針

この skill は『悪文』の内容をそのまま写したものではありません。次の方針で再構成しています。

- 本の核にある「読者本位」の原則を残す
- 実務で使いやすい診断順に並べ替える
- 時代性の強い細目は固定化しない
- 現代日本語に合う判断へ更新する
- OCR ノイズのある行は逐語引用せず、章レベルの論点として整理する

## リポジトリ構成

```text
akubun-writing-skill/
├── README.md
└── akubun-writing/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── book-analysis.md
        ├── diagnostic-checklist.md
        ├── fifty-rules.md
        └── revision-patterns.md
```

## 検証

この skill は `quick_validate.py` で検証済みです。

検証時の観点:

- `SKILL.md` の frontmatter が正しいか
- `agents/openai.yaml` が読めるか
- skill フォルダとしての基本構成が整っているか

## 公開・再配布について

このリポジトリは GitHub 公開を前提にした構成ですが、`LICENSE` はまだ同梱していません。公開して継続配布する場合は、リポジトリ所有者が利用条件を決めたうえで `LICENSE` を追加してください。

## 由来

元資料は、手元で整理した『悪文』の章別テキストです。そこから、

- 章構成の要点
- 終章の「五十か条」
- 実務に持ち込みやすい診断順

を抽出し、agent skill として再設計しています。
