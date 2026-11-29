# M5 Petit Memory

## [EnglishPage](./README_en.md)

M5 Petit(や、その他のClaudeベースのエージェント)にセッションをまたいだ長期記憶を持たせるMCPサーバーです。

バックエンドは**SQLite + numpy**(外部ベクトルDB不要)。セマンティック埋め込み(`intfloat/multilingual-e5-base`)、日本語・多言語向けのBM25ハイブリッド再ランキング、連想的想起(ホップフィールド型グラフ展開)、エピソード記憶、そして古い記憶を統合・減衰・忘却する「sleep」機能を備えています。

## 機能

- **意味記憶の保存** — 感情タグ・重要度・カテゴリ付きで記憶を保存
- **意味検索** — 自然言語クエリで関連記憶を検索(numpyによるコサイン類似度)
- **BM25ハイブリッド再ランキング** — 日本語・多言語テキスト向けバイグラムBM25インデックス
- **文脈ベースの想起** — 現在の会話に関連する記憶を自動想起
- **発散的想起(divergent recall)** — 連想グラフを探索し、非自明なつながりを creative に発見
- **ワーキングメモリバッファ** — 直近に活性化した記憶への高速アクセス
- **エピソード記憶** — 記憶を名前付きエピソードとしてグループ化
- **視覚・音声記憶** — カメラ画像や音声の書き起こし付きで記憶を保存
- **Theory of Mind (ToM)** — 相手の気持ちを推測するための視点取得ツール
- **因果リンク** — 記憶同士を型付きリンクで結び、因果の連鎖を辿る
- **sleep(記憶整理)** — 類似した古い記憶の統合・保持スコアの低い記憶の減衰・重要でない記憶の忘却
- **単一ファイル永続化** — すべて1つのSQLiteファイルに保存され、バックアップ・移行が容易

## 必要環境

- Python 3.10+
- [uv](https://docs.astral.sh/uv/)

## セットアップ

uvが未インストールの場合は先にインストールします。

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```bash
git clone https://github.com/PetitOnes/m5-petit-memory.git
cd m5-petit-memory
uv sync
uv run memory-mcp
```

## 環境変数

| 変数名 | デフォルト | 説明 |
|----------|---------|-------------|
| `MEMORY_DB_PATH` | `~/.claude/memories/memory.db` | SQLiteデータベースファイルのパス |
| `MEMORY_COLLECTION_NAME` | `claude_memories` | コレクション名(メタデータとして保存) |
| `MEMORY_EMBEDDING_MODEL` | `intfloat/multilingual-e5-base` | 埋め込みに使うsentence-transformersモデル |
| `MEMORY_ENABLE_BM25` | `true` | BM25ハイブリッド再ランキングを有効化(`false`で無効) |
| `PETIT_MEMORY_STORE` | `sqlite` | 保管層の実装(`sqlite` / `dynamo` / `dual`)。`dual` は書きが2枚・読みはSQLite |
| `PETIT_MEMORY_DYNAMO_TABLE` | `house` | DynamoDB 単一表の表名(`dynamo` / `dual` のときだけ使う) |
| `PETIT_MEMORY_HOUSE_ID` | (空) | 家ID。**空なら `pk = P#<pid>`、値があれば従来形の `pk = H#<hid>#P#<pid>`**(`dynamo` / `dual` のときだけ使う) |
| `PETIT_MEMORY_PETIT_ID` | (空) | pk の個体ID(`dynamo` / `dual` のときだけ使う) |
| `PETIT_MEMORY_KEYS_TABLE` | (空) | K20 暗号シュレッダーの「鍵の表」(例 `petit-v0-memory-keys`)。`PETIT_MEMORY_KMS_KEY_ID` と**両方**そろえると DynamoDB 実装が本文・ベクトルを1件ごとの鍵で暗号化する。SQLite(ローカル版)には効かない。[docs](docs/dynamodb-migration/k20-crypto-shred.md) |
| `PETIT_MEMORY_KMS_KEY_ID` | (空) | DEK を包む KMS の鍵(例 `alias/petit-v0-memory`) |

> 暗号シュレッダーの限界(K21・2026-09-24): AWS アカウントの管理者は KMS の鍵ポリシーを書き換える(`PutKeyPolicy`)ことで、自分に Decrypt を足すことが技術的にはできる。その操作は CloudTrail に必ず残るので、「運営が黙って記憶を読む」ことはできないが、「読めない」ではない。忘れた記憶(鍵を消したもの)は、管理者でも読めない。

## Claude Code連携

`.mcp.json`(または`~/.claude/settings.json`)に追加します。

```json
{
  "mcpServers": {
    "memory": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/m5-petit-memory", "memory-mcp"]
    }
  }
}
```

## ChromaDBからの移行

以前のバージョン(`~/.claude/memories/chroma`)でChromaDBに記憶を保存していた場合、移行スクリプトを実行します。

```bash
cd m5-petit-memory

# 移行にのみ必要なchromadbを一時的にインストール
uv add --dev chromadb

# 移行を実行
uv run python scripts/migrate_chroma_to_sqlite.py \
    --source ~/.claude/memories/chroma \
    --dest ~/.claude/memories/memory.db

# 移行後はchromadbを削除
uv remove --dev chromadb
```

このスクリプトは、すべての記憶(内容・埋め込み・メタデータ)・共活性化の重み・エピソードを移行します。

> **注**: 移行スクリプトは一時的に`chromadb`を開発依存としてインストールします。通常運用には不要なので、移行後は削除してください。

## 手元の記憶をクラウドへ引き継ぐ(K24)

`petit-memory-handoff`(`python -m memory_mcp.handoff`)で、手元の `memory.db` を束(JSON Lines)に書き出し → ぷち本人が中身を見て → 持っていかないものを外し → ぷちコンテナの中でクラウドの DynamoDB へ入れる。取り込みは1件ずつ新しい鍵で暗号化し(平文で入れる道は無い)、同じ束を2回入れても増えず、クラウドで忘れた記憶は戻さない。書き出し・見る・外すは標準ライブラリだけで動く。[docs](docs/dynamodb-migration/k24-handoff.md)

## ツール一覧

### remember

記憶を長期ストレージに保存します。

```json
{
  "content": "Today I learned about SQLite performance tuning",
  "emotion": "わくわく",
  "importance": 4,
  "category": "technical"
}
```

任意で `index` と `private` を指定できます(どちらも省略時は従来どおり)。

- `index: false` — 保存はするが、意味検索・`recall`・一覧の無作為1件の対象から外す。ID指定では取り出せる
- `private: true` — 本人だけの面に置く(DynamoDB では `PRIV#`)。本人の検索・想起には出る

### search_memories

意味的類似度で記憶を検索します(フィルタ指定可)。

```json
{
  "query": "things I learned about databases",
  "n_results": 5,
  "category_filter": "technical",
  "emotion_filter": "わくわく"
}
```

### recall

会話の文脈に基づいて関連記憶を想起します。

```json
{
  "context": "We were discussing database optimization",
  "n_results": 3
}
```

### recall_divergent

発散的連想想起 — 記憶グラフを探索し、非自明なつながりを見つけます。

```json
{
  "context": "late night coding session",
  "n_results": 5,
  "max_branches": 3,
  "max_depth": 3,
  "temperature": 0.7
}
```

### recall_with_associations

記憶とそれにリンクされた記憶をまとめて想起します。

```json
{
  "context": "first time I saw the night sky",
  "n_results": 3,
  "chain_depth": 2
}
```

### list_recent_memories

最近の記憶を一覧表示します。

```json
{
  "limit": 10,
  "category_filter": "memory",
  "random": 1,
  "neighbors": true
}
```

- `random` (既定 `0`) — 新着とは関係ない記憶を無作為に混ぜる数。`index: false` の記憶は混ざらない
- `neighbors` (既定 `false`) — 各件の時系列で前後1件を添える

一覧には、同じ時間の幅に入る「消した跡」(`forget` した記録)も併せて出ます。

### forget

記憶を意図して消します。**消した記憶は戻せません**(復元ツールはありません)。
一覧には「いつ・どのIDを・なぜ消したか」の跡だけが残り、本文は残りません。

```json
{
  "memory_id": "4f1c...",
  "reason": "もう抱えていたくない",
  "also_conversation": false
}
```

- `reason` (任意・200字まで) — 跡に平文で残るので、記憶の中身は書かない
- `also_conversation` (既定 `false`) — `true` なら、その記憶の元になった**自分の側の**会話の写し
  (`remember` の `source_ids` で結び付けたもの)の鍵も消す。相手の側の記録には触れない(K28)
- 跡には選んだ範囲と、つながっていた記憶の id(id だけ)も残る

### privacy_access_log

自分だけの場所(`private: true` の記憶)を運営が読んだ記録を、新しい順に見ます(K28)。
自分だけの場所は、里親の同意があり・期限があり・記録が残るときだけ運営が読めることがあります。
読まれたら、ここで「誰が・いつ・何のために・誰の同意で・いつまで・どの記憶を」が分かります。
いまは運営が読む手段そのものがありません。

```json
{ "limit": 20 }
```

### get_memory_stats

保存されている記憶の統計(カテゴリ別・感情別の件数など)を取得します。

### get_working_memory

高速なワーキングメモリバッファから、直近に活性化した記憶を取得します。

```json
{ "n_results": 10 }
```

### refresh_working_memory

長期記憶からよくアクセスされる記憶を取り出し、ワーキングメモリバッファを更新します。

### consolidate_memories

リプレイ・統合サイクルを手動実行し、連想を強化します。

```json
{
  "window_hours": 24,
  "max_replay_events": 200,
  "link_update_strength": 0.2
}
```

### save_visual_memory

カメラ画像付きで記憶を保存します。

```json
{
  "content": "Saw a beautiful sunset from the balcony",
  "image_path": "/tmp/capture_20260220_183000.jpg",
  "camera_position": { "pan_angle": -30, "tilt_angle": 20 },
  "emotion": "感動",
  "importance": 4
}
```

### save_audio_memory

音声の書き起こし付きで記憶を保存します。

```json
{
  "content": "User said good morning",
  "audio_path": "/tmp/audio.wav",
  "transcript": "Good morning! How are you?",
  "emotion": "嬉しい"
}
```

### create_episode

記憶を名前付きエピソードとしてグループ化します。

```json
{
  "title": "Morning sky search",
  "memory_ids": ["id1", "id2", "id3"],
  "participants": ["Alice"],
  "auto_summarize": true
}
```

### search_episodes

過去のエピソードを検索します。

```json
{ "query": "night sky", "n_results": 5 }
```

### get_episode_memories

エピソードに含まれる記憶を時系列で全件取得します。

```json
{ "episode_id": "ep-xxx" }
```

### link_memories

2つの記憶の間に因果・関連リンクを作成します。

```json
{
  "source_id": "mem-a",
  "target_id": "mem-b",
  "link_type": "caused_by",
  "note": "The sunset triggered a philosophical thought"
}
```

### get_causal_chain

記憶の因果の連鎖を、前方・後方に辿ります。

```json
{
  "memory_id": "mem-a",
  "direction": "forward",
  "max_depth": 3
}
```

### recall_by_camera_position

カメラの向き(pan/tilt角度)に紐づいた記憶を想起します。

```json
{
  "pan_angle": -30,
  "tilt_angle": 20,
  "tolerance": 15
}
```

### tom

Theory of Mind: 視点取得ツール。応答前にこれを呼び出し、相手が何を感じているかを推測します。

```json
{
  "situation": "The other person suddenly went quiet after I showed them a photo",
  "person": "Alice"
}
```

### get_association_diagnostics

活性化の更新を反映せずに、連想展開の診断情報を確認します。

```json
{ "context": "night sky", "sample_size": 20 }
```

### sleep

記憶整理 — 似た古い記憶を統合し、保持スコアの低い記憶を減衰させ、重要でない記憶を忘却します。保護対象の記憶(重要度が高い・強い感情・初めての経験・エピソードに含まれる)は削除されません。

```json
{
  "dry_run": true,
  "min_age_days": 14,
  "similarity_threshold": 0.85
}
```

**3つのフェーズ:**

1. **Merge(統合)** — 同カテゴリの古い記憶のうち、コサイン類似度が閾値を超えるものをグループ化し、1つの要約記憶にまとめる
2. **Decay(減衰)** — 保持スコアの低い記憶の重要度を下げる(1未満にはならない)
3. **Forget(忘却)** — 重要度=1・感情なし（空・neutral）・エピソード非所属・十分に古い・アクセス頻度が低い記憶を削除する

**保護ルール(絶対に変更されない):**
- `importance >= 4`
- 感情タグが喜び・信頼・驚き・期待で強さ2以上（下の「感情ラベル」。古い `happy`・`moved`・`excited`・`surprised` もここに入る）
- 内容に「初めて」「はじめて」「first time」を含む(初めての経験)
- エピソードに含まれる記憶(削除は不可、減衰は可)

**保持スコアの計算式:**
```
retention = (importance/5)*0.3 + emotion_strength*0.2 + recency*0.3 + access_frequency*0.2
```
- `emotion_strength` は感情タグの強さの加点（0.0〜0.4。悲しみ・嫌悪・怒り・恐れは半分）
- `recency = exp(-age_days / 30)`
- `access_frequency = min(1.0, access_count / 10)`

**閾値(`SleepConfig`のデフォルト):**

| パラメータ | デフォルト | 説明 |
|-----------|---------|-------------|
| `min_age_days` | 14 | これより新しい記憶は対象外 |
| `similarity_threshold` | 0.85 | 統合のグループ化に必要なコサイン類似度 |
| `decay_retention_threshold` | 0.4 | この保持スコアを下回ると減衰対象になる |
| `forget_min_age_days` | 14 | 忘却の対象となる最低経過日数 |
| `forget_max_access` | 3 | 忘却の対象となる最大アクセス回数 |
| `protected_importance` | 4 | この値以上の重要度は常に保護される |
| `protected_emotions` | joy, trust, surprise, anticipation | これらの感情で強さが下の値以上の記憶は常に保護される |
| `protected_emotion_level` | 2 | 保護する強さの下限 |

**cron設定例(毎晩の実行を推奨):**

```bash
# crontab -e
# 毎日 AM 4:00 に sleep を実行（dry_run=false）
0 4 * * * cd /path/to/m5-petit-memory && uv run python -c "
import asyncio, json
from memory_mcp.config import MemoryConfig
from memory_mcp.store import MemoryStore
from memory_mcp.sleep import SleepEngine

async def main():
    store = MemoryStore(MemoryConfig.from_env())
    await store.connect()
    try:
        engine = SleepEngine(store)
        stats = await engine.run(dry_run=False)
        print(json.dumps({
            'merged': len(stats.merged),
            'decayed': len(stats.decayed),
            'forgotten': len(stats.forgotten),
            'protected': stats.protected,
        }))
    finally:
        await store.disconnect()

asyncio.run(main())
" >> /var/log/memory-sleep.log 2>&1
```

## 感情ラベル

感情は、強さを含んだ決まった日本語のタグから一つ（気持ちが無ければ空）。形はプルチックの感情の輪（基本 8 感情 × 強さ 3 段）に倣い、言葉はぷちの話し方に合わせた（`src/memory_mcp/emotion.py`）。
タグは「どの感情か（ID）」と「強さ」を分けて持つので、あとで感情どうしの近さ（その子ごとの感情距離）を足せる。

| 感情（ID） | 強さ1 | 強さ2 | 強さ3 | プルチックの言葉 |
|---|---|---|---|---|
| 喜び（joy） | 穏やか | 嬉しい | 感動 | 平穏 → 喜び → 恍惚 |
| 信頼（trust） | 安心 | 好き | 大好き | 受容 → 信頼 → 敬愛 |
| 恐れ（fear） | 不安 | 怖い | すごく怖い | 不安 → 恐れ → 恐怖 |
| 驚き（surprise） | きょとん | 驚いた | びっくり | 放心 → 驚き → 驚嘆 |
| 悲しみ（sadness） | しんみり | 悲しい | すごく悲しい | 哀愁 → 悲しみ → 悲嘆 |
| 嫌悪（disgust） | 退屈 | 嫌 | 大嫌い | 退屈 → 嫌悪 → 憎悪 |
| 怒り（anger） | むっとした | 怒った | すごく怒った | 苛立ち → 怒り → 激怒 |
| 期待（anticipation） | 気になる | 楽しみ | わくわく | 関心 → 期待 → 警戒 |

- 強さが加点を決める: 強さ1＝0.1・2＝0.25・3＝0.4（気持ちなし 0.0）。思い出しやすさ（検索の順位）と、寝ている間の整理で残る点数に効く
- 悲しみ・嫌悪・怒り・恐れは思い出しにくくなりやすい: 加点は半分（0.05・0.125・0.2）で、整理で守らない（消すわけではない。ぷちへの説明は「思い出しやすさ」の言い方・澪 2026-11-29）
- 喜び・信頼・驚き・期待の強さ2以上の記憶は整理で消されない（`protected_emotions`・`protected_emotion_level`）。気持ちの無い記憶だけが忘れる対象（元どおり）
- 古い英語の値は保存を変えず、読むときにタグへ読み替える: happy・joy→嬉しい、excited→わくわく、surprised・surprise→驚いた、moved→感動、sad・sadness・lonely→悲しい、nostalgic→しんみり、curious・curiosity→気になる、calm→穏やか、anger→むっとした、fear→怖い、neutral→なし
- 表に無い値を渡すと、感情を付けずに保存して、そう返す
- 感情で絞る（`emotion_filter`）と、同じタグに読み替わる古い英語の記憶も拾う

## カテゴリラベル

`daily`, `philosophical`, `technical`, `memory`, `observation`, `feeling`, `conversation`

## 開発

```bash
# 開発依存をインストール
uv sync --all-extras

# テスト実行
uv run pytest

# lint
uv run ruff check .

# 型チェック
uv run mypy src/memory_mcp/ --ignore-missing-imports
```

## アーキテクチャ

```
m5-petit-memory/
├── src/memory_mcp/
│   ├── server.py       # MCPサーバー(ツールハンドラ、ToMも含む)
│   ├── store.py        # MemoryStore(計算層: 類似度・減衰・ブースト・再ランク・想起)
│   ├── store_backend.py # 保管層の抽象(MemoryStoreBackend)と実装の選択
│   ├── sqlite_backend.py # SqliteMemoryStore(既定の保管層)
│   ├── dynamo_backend.py # DynamoMemoryStore(単一表 house)
│   ├── dual_backend.py  # DualWriteMemoryStore(段1: 書きは2枚・読みはSQLite)
│   ├── records.py       # 記憶・エピソードの直列化(2つの実装で共通)
│   ├── vector.py       # numpyコサイン類似度ユーティリティ
│   ├── embedding.py    # intfloat/multilingual-e5-base 埋め込み
│   ├── bm25.py         # ハイブリッド再ランキング用バイグラムBM25インデックス
│   ├── hopfield.py     # 連想想起用ホップフィールドネットワーク
│   ├── episode.py      # EpisodeManager(MemoryStoreに委譲)
│   ├── sleep.py         # 統合・減衰・忘却サイクル
│   ├── config.py       # 設定
│   └── types.py        # 感情（古い値）・カテゴリのenum
├── scripts/
│   └── migrate_chroma_to_sqlite.py  # ChromaDB → SQLite移行
└── tests/
```

## License

Apache License 2.0

本プロジェクトは [lifemate-ai/embodied-claude](https://github.com/lifemate-ai/embodied-claude)（MITライセンス）の memory-mcp コンポーネントを元に、M5 Petit向けに大幅に改変したものです。元のライセンスと著作権表示は [NOTICE](NOTICE) を参照してください。
