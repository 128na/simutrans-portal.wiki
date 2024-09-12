# 運用メモ

### 通常メンテ（リリース）
アプリケーション更新はGHA経由で自動デプロイされるためダウンタイム無し。


### サービス停止メンテ
レンサバ側のインフラ更新などでしばらく止める場合。
path_to_accessを指定するとそのパス経由ではアクセス可能になる。

```
php artisan down --secret path_to_access
php artisan up
```
