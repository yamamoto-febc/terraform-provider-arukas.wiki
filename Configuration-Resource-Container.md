# コンテナ(arukas_container)

### 設定例

```
resource "arukas_container" "foobar" {
    name = "terraform_for_arukas_test_foobar"
    image = "nginx:latest"
    instances = 2
    memory = 512
    endpoint = "terraform-for-arukas-test-endpoint-upd"
    ports = {
        protocol = "tcp"
        number = "80"
    }
    ports = {
        protocol = "tcp"
        number = "22"
    }
    environments {
        key = "ENV_KEY_ONE"
        value = "value"
    }
    environments {
        key = "ENV_KEY_TWO"
        value = "value2"
    }
    cmd = "/foo/bar.sh"
}
```

### パラメーター

|パラメーター      |必須  |名称                |初期値     |設定値 |補足                                          |
|----------------|:---:|--------------------|:--------:|------|----------------------------------------------|
| `name`         | ◯   | アプリケーション名    | -   | 文字列 | - |
| `image`        | ◯   | コンテナイメージ      | -   | `(リポジトリ/)コンテナ:タグ` | [DockerHub](https://hub.docker.com/)上のイメージ |
| `instances`    | -   | インスタンス数   | `1`   | 数値 | `1`〜`10`の整数 |
| `memory`       | -   | メモリ(MB単位)       | `256`  | `256`<br />`512` | - |
| `endpoint`     | - | エンドポイント | - | 文字列 |`.arukascloud.io`上で一意な値である必要があります。<br />空の場合はArukas側で自動割り当てされます。<br />エンドポイントは一番目のポートのみ対応します。複数のポートには対応していません。 |
| `ports`        | ◯ | ポート | - | リスト(マップ) | コンテナで利用するポート。20個まで。<br />詳細は[`ports`](#ports)を参照 |
| `environments` | - | 環境変数 | - | リスト(マップ) | コンテナで利用する環境変数。20個まで。<br />詳細は[`environments`](#environments)を参照 |
| `cmd`          | - | コマンド | - | 文字列 | コンテナで実行するコマンド |
| `timeout`      | - | タイムアウト(秒) | 300 | 数値 | Arukas API呼び出しのタイムアウト秒数 |


#### ports
|パラメーター      |必須  |名称                |初期値     |設定値 |補足                                          |
|----------------|:---:|--------------------|:--------:|------|----------------------------------------------|
| `protocol`     | -   | プロトコル    | `tcp`   | `tcp`<br />`udp` | - |
| `number`       | -   | ポート番号    | `80`    | 数値 | `1` 〜 `65535` |

#### environments

|パラメーター      |必須  |名称                |初期値     |設定値 |補足                                          |
|----------------|:---:|--------------------|:--------:|------|----------------------------------------------|
| `key`          | -   | キー    | -   | 文字列 | - |
| `value`        | -   | 値      | -   | 文字列 | - |


### 属性

|属性名                    | 名称                  | 補足                                        |
|-------------------------|----------------------|--------------------------------------------|
| `id`                    | ID                   | -                                          |
| `name`                  | アプリケーション名      | -                                          |
| `image`                 | コンテナイメージ        | -                                          |
| `instances`             | インスタンス数         | -                                          |
| `memory`                | メモリ(MB単位)         | -                                          |
| `endpoint`              | エンドポイント         | -                                          |
| `ports`                 | ポート                | 詳細は[`ports`](#ports)を参照                |
| `environments`          | 環境変数              | 詳細は[`environments`](#environments)を参照  |
| `cmd`                   | コマンド              | -                                          |
| `timeout`               | タイムアウト(秒)       | -                                          |
| `endpoint_full_hostname`| エンドポイント ホスト名 | エンドポイントのFQDN                          |
| `endpoint_full_url`     | エンドポイント URL     | エンドポイントのURL                           |
| `app_id`                | Arukas APP ID        | -                                          |
| `port_mappings`         | ポートマッピング       | コンテナ/公開ポートのマッピング情報              |
| - `host`                | 格納先ホスト名         | コンテナが稼働しているホストのFQDN              |
| - `ipaddress`           | 格納先ホストIP         | コンテナが稼働しているホストのIP(v0.0.2で導入)    |
| - `container_port`      | コンテナ側ポート       | [`ports`](#ports)パラメータで指定したポート    |
| - `service_port`        | 公開ポート            | コンテナ上で実際に公開しているポート             |

