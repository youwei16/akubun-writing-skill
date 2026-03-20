# akubun-writing

『悪文』（岩淵悦太郎 編著）の考え方をもとに、日本語の文章を読者本位で診断・推敲・改稿するための agent 用ライティングパッケージです。

単なる誤字脱字チェックや文法検査ではなく、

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

このパッケージは次の順で文章を見ます。

1. 目的・読者・媒体を定める
2. 段落構成と全体の並べ方を見る
3. 文の長さ、切れ目、接続を直す
4. 主述、省略、並列、助詞、副詞の収まりを直す
5. 修飾関係と句読点を整える
6. 語彙、敬語、文体をならす

つまり、語句の磨き込みより先に、文章の骨組みを直します。

## 含まれているもの

このリポジトリには、agent が読み込める本体ファイルと補助参照ファイルが入っています。

- `akubun-writing/SKILL.md`
  中核ガイド。トリガー条件、作業方針、タスク別の使い方を記述。
- `akubun-writing/agents/openai.yaml`
  OpenAI/Codex 系 UI 向けメタデータ。
- `akubun-writing/references/book-analysis.md`
  本の全体整理、章ごとの要点、現代化の方針。
- `akubun-writing/references/diagnostic-checklist.md`
  標準診断チェックリスト。
- `akubun-writing/references/revision-patterns.md`
  実際の改稿パターン集。
- `akubun-writing/references/fifty-rules.md`
  『悪文』終章の「五十か条」を現代向けに言い換えた短い確認表。

## 使い方

### 方法 1: 任意の agent に読み込ませる

このリポジトリは、特定の agent 実装に閉じないように作ってあります。最低限、次のファイルを agent の system prompt / skill prompt / reference files に渡せば使えます。

- `akubun-writing/SKILL.md`
- 必要に応じて `akubun-writing/references/*.md`

一番単純な使い方は、agent に次のように指示することです。

```text
このリポジトリの akubun-writing/SKILL.md を方針として使い、
必要に応じて references 内のファイルも参照しながら、
以下の日本語文を診断・改稿してください。
```

### 方法 2: OpenAI / Codex 系の skill として使う

`akubun-writing/` フォルダは、そのまま skill ディレクトリとして使える構成になっています。

```bash
mkdir -p ~/.codex/skills
cp -R akubun-writing ~/.codex/skills/
```

その後、環境を再起動してください。

### 方法 3: GitHub から clone して使う

このリポジトリが `https://github.com/<owner>/akubun-agent-kit` に公開されている場合:

```bash
git clone https://github.com/<owner>/akubun-agent-kit.git
```

以後は、使いたい agent 環境に応じて `akubun-writing/` を読み込ませて使ってください。

## OpenAI / Codex 系での導入

### 手動で入れる

OpenAI / Codex 系の skill ディレクトリに `akubun-writing` フォルダを置きます。

```bash
mkdir -p ~/.codex/skills
cp -R akubun-writing ~/.codex/skills/
```

その後、環境を再起動してください。

### GitHub 上のこのリポジトリから入れる

このリポジトリを clone して `akubun-writing` フォルダだけを配置できます。

```bash
git clone https://github.com/<owner>/akubun-agent-kit.git
mkdir -p ~/.codex/skills
cp -R akubun-agent-kit/akubun-writing ~/.codex/skills/
```

その後、環境を再起動してください。

### GitHub URL から installer を使う場合

OpenAI / Codex 系の `skill-installer` がある場合は、GitHub 上の skill パスを指定して入れられます。

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/akubun-agent-kit \
  --path akubun-writing
```

その後、環境を再起動してください。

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
- 個々の例文よりも、再利用しやすい原則と改稿手順を優先する

## リポジトリ構成

```text
akubun-agent-kit/
├── README.md
├── AGENT_PROMPT_TEMPLATE.md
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

## 任意の agent で使うときのコツ

- まず `SKILL.md` だけ読み込ませる
- 追加の判断が必要になった段階で `references/*.md` を読ませる
- レビュー依頼なら「重要度順に指摘」、改稿依頼なら「改稿本文を先に出す」と指示する
- 翻訳文なら「忠実寄り」「自然寄り」「意図明示型」のどれを優先するかを先に決める

## 検証

OpenAI / Codex 系の skill としても使えるよう、同系統の skill 構成として検証済みです。

## 公開・再配布について

このリポジトリは GitHub 公開を前提にした構成ですが、`LICENSE` はまだ同梱していません。公開して継続配布する場合は、リポジトリ所有者が利用条件を決めたうえで `LICENSE` を追加してください。
