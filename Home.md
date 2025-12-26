• EMSVfilter.py の使い方

  目的: best_dml_all.pth（ResNet/Swin/ViTの3モデルまとめ）で、sample_* / control_* ペアを自動マッチし OR アンサンブル分
  類するツール。run_dml_folder_infer2.py と同等機能のリネーム版です。

  基本コマンド例

  python EMSVfilter.py \
    --data_root /path/to/pairs_folder \
    --ckpt outputs_dml_e3_200/best_dml_all.pth \
    --out_tsv pred_from_best_dml.tsv \
    --out_json pred_from_best_dml.json

  主な引数

  - path (位置引数, 任意): 推論対象パス。指定すると --data_root を上書き。単一ファイルを渡した場合はその親ディレクトリを
    対象に。
  - --data_root: sample_*.png と control_*.png が同サフィックスで揃うフォルダ（再帰探索）。
  - --ckpt: 3モデルまとめの checkpoint。未指定ならスクリプト横→カレント→outputs_dml_e3_pl1/ を順に探索。
  - --thresholds t1 t2 t3: ResNet/Swin/ViT の閾値を明示指定。
  - --tune_root DIR: ラベル付きデータ(noise/signal)がある場合、各モデルの最適閾値を 401 ステップで自動探索。未指定ならデ
    フォルト [0.7, 0.075, 0.975]。
  - --limit N: 処理するペア数を上限 N 件に制限（0 で無制限）。
  - --image_size 224, --batch_size 64, --num_workers 0: 前処理・DataLoader 設定。
  - --out_tsv: suffix<TAB>ensemble_pred を保存（デフォルトあり）。
  - --out_json: 詳細結果（各モデルの確率・判定、閾値、パスなど）を JSON 保存。不要なら空文字で無効化。

  動作概要

  1. フォルダを再帰走査し、`sample_*/control_*` のペアを抽出。
  2. ckpt から3モデルを復元（ImageNet 正規化フラグに従って前処理）。
  3. 各バッチで3モデルの signal 確率を計算 → 閾値判定 → OR アンサンブル判定。
  4. TSV を出力しつつ、標準出力にも suffix\tensemble_pred を逐次表示。JSON を指定した場合は詳細も保存。

  最小実行例（デフォルト閾値）

  python EMSVfilter.py /data/pairs

  閾値を自動チューニングしてから推論

  python EMSVfilter.py /data/unlabeled \
    --tune_root dataset_split \
    --ckpt outputs_dml_e3_200/best_dml_all.pth

  （dataset_split/noise と dataset_split/signal にラベル付きデータが必要）

• --ckpt を省略した場合、次の順で最初に見つかった best_dml_all.pth を使います（EMSVfilter.py 内の探索順）:

  1. スクリプトと同じディレクトリ (EMSVfilter.py の隣) の best_dml_all.pth
  2. カレントディレクトリ（実行時の CWD）の best_dml_all.pth
  3. outputs_dml_e3_pl1/best_dml_all.pth

オプション未指定時のデフォルト挙動は以下のとおりです。

  - data_root: カレントディレクトリ (.)。ここから再帰的に sample_*/control_* を探します。
  - ckpt: 前述の探索順で見つけた best_dml_all.pth。
  - thresholds: デフォルト [0.7, 0.075, 0.975]（ResNet/Swin/ViT）。--tune_root が指定されていなければこれを使用。
  - tune_root: 空（チューニングしない）。
  - limit: 0（無制限）。
  - image_size: 224
  - batch_size: 64
  - num_workers: 0
  - out_tsv: pred_from_best_dml.tsv
  - out_json: pred_from_best_dml.json（JSON を出力する。空文字を渡すと無効化可能）

  つまり、python EMSVfilter.py だけで実行すると「カレント配下を探索 → デフォルト閾値で推論 → TSV/JSON を保存」する動作に
  なります。
