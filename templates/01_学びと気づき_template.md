# StringUtils.isBlank — 学びと気づき
- 目的: 先頭からホワイトスペース以外の文字があるかを走査して判定
- 設計意図: CharSequence対応／nullセーフ／早期return
- 代替案: trim比較は一時文字列生成のため非採用（パフォーマンス配慮）
- 気づき: length取得とnullチェックの順序に一貫性がある … など
