# サードパーティ ソフトウェアとライセンス

このリポジトリには、以下の第三者ソフトウェア／モデルが含まれ、または実行時に読み込まれます。各ライセンスの条件はそれぞれの提供元の定めに従います。

## YOLOv8s ONNX モデル（`yolov8s_open.onnx`）

- 提供元: Ultralytics（https://ultralytics.com）
- ライセンス: **GNU AGPL-3.0**（モデルファイル内のメタデータに明記）
- ライセンス全文: [licenses/AGPL-3.0.txt](licenses/AGPL-3.0.txt)
- COCO データセットで学習された YOLOv8s を ONNX 形式にエクスポートしたものです。このモデルを再配布・改変する場合は AGPL-3.0 の条件が適用されます。

## ONNX Runtime Web

- 提供元: Microsoft / ONNX Runtime contributors（https://onnxruntime.ai）
- ライセンス: **MIT License**（[licenses/MIT.txt](licenses/MIT.txt)）
- 実行時に CDN（jsDelivr）から読み込まれます。このリポジトリには同梱していません。
