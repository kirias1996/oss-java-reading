# 設計（再実装方針）
- 入力: CharSequence (null許容)
- 出力: boolean
- 責務: nullまたは長さ0または全てが空白→true
- 例外: なし（判定系のため）
- 実装メモ:
  1. null/length==0 を早期return
  2. for i in [0..len): 1文字でも非空白あれば false
  3. 走査完了で true
