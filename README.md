# Parallel World AI Agent Demo

## 概要

このプロジェクトは、**Parallel World Pattern（並列世界パターン）** を用いたAIエージェントによる記事生成システムです。複数のLLM（大規模言語モデル）出力を並列生成し、人間の判断を組み込むことで、より高品質な記事を作成します。

Parallel World Patternの特徴：
- **並列生成**: 複数のアウトライン・結末を同時生成し、多様な選択肢を提供
- **Human-in-the-Loop**: 重要な決定ポイントで人間が介入し、最適な選択を行う
- **LLM-as-a-Judge**: AIが各記事バリアントを評価し、品質スコアを付与
- **反復改善ループ**: 承認されるまで記事を再生成し、品質を段階的に向上

## 機能

- **マルチプロバイダー対応**: OpenAI GPT-4oとGoogle Gemini 2.5 Flashの両方をサポート
- **並列世界パターン実装**:
  - フェーズ1: 複数アウトラインの並列生成（3バリアント）
  - フェーズ2: 人間によるアウトライン選択
  - フェーズ3: 選択されたアウトラインに基づく前半部分の生成
  - フェーズ4: 複数の後半部分の並列生成（3バリアント）
  - フェーズ5: LLM-as-a-Judgeによる全記事の評価
  - フェーズ6: 人間による最終記事の選択
  - フェーズ7: 人間による承認/却下判定
  - フェーズ8: 却下時の再生成とフィードバックループ
  - フェーズ9: 最終記事と全バリアントの保存
- **構造化出力**: Pydanticモデルを活用した型安全なLLM応答処理
- **非同期処理**: async/awaitパターンによる効率的なAPI呼び出し
- **インタラクティブCLI**: Clickライブラリを使用した使いやすいコマンドラインインターフェース
- **自動モード**: `--auto-select`フラグで人間の介入なしに自動実行
- **多言語対応**: 英語と日本語の両方で記事生成が可能
- **レビューループ**: 品質が基準を満たすまで自動的に再生成
- **バリアント保存**: 選択された記事だけでなく、全バリアントも比較用に保存
- **詳細なログ出力**: 各フェーズの実行状況と結果を可視化

## プロジェクト構成

### ディレクトリ構成

```
parallel-world-ai-agent-demo/
├── src/
│   ├── __init__.py               # パッケージ初期化
│   ├── config.py                 # 設定管理（APIキー読み込み）
│   ├── logger.py                 # ロギング設定
│   ├── main.py                   # メインエントリーポイント（CLI）
│   ├── client/
│   │   ├── __init__.py
│   │   └── llm_client.py         # LLMクライアント初期化
│   ├── model/
│   │   ├── __init__.py
│   │   └── parallel_world_model.py  # データモデル定義
│   ├── prompt/
│   │   ├── __init__.py
│   │   └── parallel_world_prompt.py # プロンプト生成ロジック
│   └── service/
│       ├── __init__.py
│       ├── generation_service.py # AI記事生成サービス
│       ├── runner_service.py     # パイプライン実行サービス
│       └── helper.py             # ヘルパー関数（表示・入力・保存）
├── outputs/                      # 生成結果の保存先（自動作成）
├── .envrc.example                # 環境変数設定のサンプル
├── .gitignore                    # Git除外設定
├── .python-version               # Python バージョン指定
├── Makefile                      # 開発用コマンド
├── pyproject.toml                # プロジェクト依存関係
├── uv.lock                       # 依存関係ロックファイル
└── README.md                     # このファイル
```

### アーキテクチャ

このプロジェクトは、以下の多層アーキテクチャで構成されています：

```
┌─────────────────────────────────────────────────────────────┐
│              CLI Layer (main.py)                            │
│   - コマンドライン引数解析                                    │
│   - LLMプロバイダー・モデルバリデーション                      │
│   - 出力ディレクトリ管理                                      │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│      Runner Service Layer (runner_service.py)              │
│   - パイプライン全体のオーケストレーション                      │
│   - フェーズ管理（Phase 1-9）                                │
│   - Human-in-the-Loop統合                                   │
│   - 状態管理（ParallelWorldState）                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│    Generation Service Layer (generation_service.py)        │
│   - アウトライン生成                                          │
│   - 記事前半・後半生成                                        │
│   - LLM-as-a-Judgeレビュー                                  │
│   - 却下後の再生成ロジック                                    │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│         Helper Layer (helper.py)                            │
│   - UI表示（アウトライン・レビュー）                          │
│   - ユーザー入力処理                                          │
│   - ファイル保存（JSON・Markdown）                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│      Infrastructure Layer                                   │
│   - Pydanticモデル (parallel_world_model.py)               │
│   - プロンプトテンプレート (parallel_world_prompt.py)        │
│   - LLMクライアント (llm_client.py)                         │
│   - 設定管理 (config.py)                                    │
│   - ログ管理 (logger.py)                                    │
│   - 外部API (OpenAI, Gemini)                               │
└─────────────────────────────────────────────────────────────┘
```

## 使い方

### 環境構成

- **Python**: 3.13.6以上
- **依存ライブラリ**:
  - click>=8.3.0
  - google-genai>=1.46.0
  - openai>=2.6.1
  - pydantic>=2.12.3
  - python-dotenv>=1.1.1

### セットアップ

1. **環境変数ファイルの作成**

```bash
# .envrc.exampleをコピーして.envrcを作成
cp .envrc.example .envrc

# エディタで.envrcを開き、APIキーを設定
# .envrc
export OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxx
export GEMINI_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXX
```

2. **依存関係のインストール**

```bash
# uvを使用する場合（推奨）
uv sync --all-packages
```

### 使用方法、実行方法

#### 基本的な使い方

```bash
# Gemini 2.5 Flashを使用して日本語記事を生成
uv run python -m src.main \
  --theme "人工知能の未来" \
  --language ja \
  --llm-provider gemini \
  --model gemini-2.5-flash

# OpenAI GPT-4oを使用して英語記事を生成
uv run python -m src.main \
  --theme "The Future of Artificial Intelligence" \
  --language en \
  --llm-provider openai \
  --model gpt-4o

# 短縮オプションを使用
uv run python -m src.main \
  -t "量子コンピューティング入門" \
  -l ja \
  -lp gemini \
  -m gemini-2.5-flash
```

#### バリアント数の指定

```bash
# アウトラインを5つ、後半バリアントを4つ生成
uv run python -m src.main \
  -t "気候変動と持続可能性" \
  -l ja \
  -lp gemini \
  -m gemini-2.5-flash \
  --num-outline-variants 5 \
  --num-second-half-variants 4

# 短縮オプション
uv run python -m src.main \
  -t "Climate Change and Sustainability" \
  -l en \
  -lp openai \
  -m gpt-4o \
  -no 5 \
  -ns 4
```

#### 自動モード

```bash
# 人間の介入なしで自動実行（最高評価のバリアントを自動選択）
uv run python -m src.main \
  -t "ブロックチェーン技術の応用" \
  -l ja \
  -lp gemini \
  -m gemini-2.5-flash \
  --auto-select

# 短縮オプション
uv run python -m src.main \
  -t "Applications of Blockchain Technology" \
  -l en \
  -lp openai \
  -m gpt-4o \
  -a
```

#### 出力先の指定

```bash
# カスタム出力ディレクトリを指定
uv run python -m src.main \
  -t "宇宙探査の歴史" \
  -l ja \
  -lp gemini \
  -m gemini-2.5-flash \
  --output-directory ./my_articles

# 短縮オプション
uv run python -m src.main \
  -t "History of Space Exploration" \
  -l en \
  -lp openai \
  -m gpt-4o \
  -od ./custom_output
```

#### ヘルプの表示

```bash
uv run python -m src.main --help
```

**出力例**:
```
Usage: python -m src.main [OPTIONS]

  Generate an article using parallel world pattern with human-in-the-loop.

  This tool implements the parallel world pattern described in CLAUDE.md: 1.
  Generate multiple outline variants in parallel 2. User selects the best
  outline (human-in-the-loop) 3. Generate first half based on selected outline
  4. Generate multiple second half variants in parallel 5. Review all variants
  using LLM-as-a-Judge 6. User selects the best complete article (human-in-
  the-loop)

Options:
  -t, --theme TEXT                Article theme/topic.  [required]
  -l, --language [en|ja]          Article language (en: English, ja:
                                  Japanese).  [required]
  -lp, --llm-provider [openai|gemini]
                                  The LLM provider to use (openai or gemini).
                                  [required]
  -m, --model [gpt-5|gpt-5-mini|gpt-5-nano|gpt-4.1|gpt-4.1-mini|gpt-4.1-nano|gpt-4o|gpt-4o-mini|gemini-2.5-pro|gemini-2.5-flash|gemini-2.5-flash-lite]
                                  The model to use (e.g., gpt-4o,
                                  gemini-2.5-flash).  [required]
  -od, --output-directory PATH    The directory to save output files.
  -no, --num-outline-variants INTEGER
                                  Number of outline variants to generate
                                  (default: 3).
  -ns, --num-second-half-variants INTEGER
                                  Number of second half variants to generate
                                  (default: 3).
  -a, --auto-select               Automatically select best options without
                                  human interaction.
  --help                          Show this message and exit.
```

### 出力例

実行すると、以下のような構造でファイルが生成されます：

**ディレクトリ構造**:
```
outputs/
└── parallel_world_article_abc123def456/
    ├── parallel_world_article_abc123def456.json    # 選択された記事（JSON）
    ├── parallel_world_article_abc123def456.md      # 選択された記事（Markdown）
    └── all_variants/                                # 全バリアント
        ├── variant_1_grade_4.md
        ├── variant_2_grade_5.md
        └── variant_3_grade_3.md
```

[出力例の記事](./parallel_world_example.md)
