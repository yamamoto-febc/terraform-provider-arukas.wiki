# プロバイダ設定

### 設定例
```
provider "arukas" {
    token = "your API token"
    secret = "your API secret"
}
```

### パラメーター

以下のパラメーターをサポートしています。

|パラメーター|必須  |名称                |初期値     |設定値 |説明                                          |
|----------|:---:|--------------------|:--------:|------|----------------------------------------------|
|`token`   | ◯  |APIキー<br />(トークン)     | -        |文字列|環境変数`ARUKAS_JSON_API_TOKEN`での指定も可         |
|`secret`  | ◯  |APIキー<br />(シークレット)  | -        |文字列|環境変数`ARUKAS_JSON_API_SECRET`での指定も可  |
|`api_url`    | -   | API RUL           | `https://app.arukas.io/api/`   |文字列|環境変数`ARUKAS_JSON_API_URL `での指定も可|
|`trace`   | -   | トレースフラグ       | `false`     |`true`<br />`false`|(開発者向け)詳細ログの出力ON/OFFを指定します。 <br />環境変数`ARUKAS_DEBUG`での指定も可|

各パラメータとも環境変数での指定が可能です。

`token`と`secret`を環境変数で指定した場合、プロバイダ設定の記述は不要です。

#### 環境変数の指定例

```bash
$ export ARUKAS_JSON_API_TOKEN="取得したAPIトークン"
$ export ARUKAS_JSON_API_SECRET="取得したAPIシークレット"
```