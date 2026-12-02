---
title: JmaFile Data v1
---

## リクエスト

`GET https://jmafiledata.api.dmdata.jp/v1/:id`

気象庁ファイル形式データを取得します。

### URLパラメータ

| パラメータ名 | 必須 | デフォルト | 説明                                                                                |
|:-------------|:----:|:----------:|:------------------------------------------------------------------------------------|
| id           | はい |            | **String** <br/> [JmaFile List v2](../v2/jmafile.list.md) items[].id に記載されたID |

### クエリパラメータ

| パラメータ名 |  必須  | デフォルト | 説明                                                                                                                                                                                                                                 |
|:-------------|:------:|:----------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| headers      | いいえ |   false    | **Boolean** <br/> レスポンスに、ヘッダー情報のJSONを含めるか<br/> ※response=redirect を指定した場合は無視される                                                                                                                      |
| response     | いいえ |   false    | **String** <br/> レスポンスの方法を指定する <br/>`redirect`: 署名付きURLへリダイレクトする（2026年12月03日以降に作成されたアカウントはデフォルトで有効）<br/> `redirect_json`: リダイレクトURLとヘッダ情報を含むJSONデータを返答する |

### APIに必要な権限

* jmafile.data

### 注意

同じ`id`に対して短期間にリクエストを繰り返さないように実装してください。

### その他

表示されるデータは、受信から1ヵ月以内のみとなります。

---

### レスポンス

#### リダイレクトモード

クエリパラメータに`response=redirect`を指定した場合か、2026年12月03日以降に作成されたアカウントはCloudFrontの署名付きURLへリダイレクトします。
なお、有効期間は発行後10秒となっています。

S3からCloudFrontへ直接転送するため、高速なダウンロードが可能です。

```http request
GET /~~~?response=redirect HTTP/1.1

HTTP/1.1 303 See Other

Date: Mon, 27 May 2024 12:19:05 GMT
Dmdata-Classification: jmafile.srf-rrp
Dmdata-Filename: Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.tar.gz
Dmdata-Format: concat
Location: https://****.cdn.dmdata.ne.jp/~~~
```

#### リダイレクトURL発行モード

クエリパラメータに`response=redirect_json`を指定した場合に、CloudFrontの署名付きURLを発行します。

```http request
GET /~~~?response=redirect_json HTTP/1.1

HTTP/1.1 200 OK

Date: Mon, 27 May 2024 12:19:05 GMT
Dmdata-Classification: jmafile.srf-rrp
Dmdata-Filename: Z__C_RJTD_20240527120000_OBS_SURF_Rjp_Opermin_jmasf.bin
Dmdata-Format: jmasf
Content-Type: application/json
```

```json
{
  "url": "https://****.cdn.dmdata.ne.jp/~~~",
  "headers": [
    {
      "time": "2024-05-27T12:00:00Z",
      "flags": {
        "oflag": "C",
        "product": "Z"
      },
      "author": "RJTD",
      "format": "jmasf",
      "length": 39525,
      "values": [
        "OBS",
        "SURF",
        "Rjp",
        "Opermin"
      ],
      "filename": "Z__C_RJTD_20240527120000_OBS_SURF_Rjp_Opermin_jmasf.bin"
    }
  ]
}
```

#### 従来型のレスポンスモード

APIはリクエストされたデータの受信バイナリ（format: concat のデータを除く）を返します。
また、レスポンスヘッダにデータの属性を含めています。

例1：

```http request
GET /~~~ HTTP/1.1

HTTP/1.1 200 OK

Date: Mon, 27 May 2024 12:19:05 GMT
Dmdata-Classification: jmafile.srf-sw
Dmdata-Filename: Z__C_RJTD_20240525083000_SRF_GPV_Ggis1km_Psw_Fper10min_FH01-06_grib2.bin
Dmdata-Format: grib2


DATA_BODY
```

例2：

```http request
GET /~~~ HTTP/1.1

HTTP/1.1 200 OK

Date: Mon, 27 May 2024 12:19:05 GMT
Dmdata-Classification: jmafile.srf-rrp
Dmdata-Compression: gzip
Dmdata-Filename: Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.tar.gz
Dmdata-Format: concat
Dmdata-Headers-Length: 1111


HEADERS_JSON\n
DATA_BODY
```

| ヘッダーフィールド名  |             出現             | 　 説明                                                                                                                                                                                      |
|:----------------------|:----------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dmdata-Classification |            いつも            | **String** <br/> データの配信区分（API名）                                                                                                                                                   |
| Dmdata-Compression    |          場合による          | **String** <br/> レスポンスのデータボディ(DATA_BODY)の圧縮エンコード種別で、`gzip`、`zip`がある                                                                                              |
| Dmdata-Filename       |            いつも            | **String** <br/> DMADATA.JP が受信したデータのファイル名                                                                                                                                     |
| Dmdata-Format         |            いつも            | **String** <br/> データのフォーマット <br/>取りうる値は、`grib2`、`bufr3`、`bufr4`、`xml`、`bpf`、`shx`、`pdf`、`png`、`jpeg`、`gif`、`concat` <br/> `concat` については、下記を参照         |
| Dmdata-Headers-Length | クリパラメータheaders=true時 | **Integer** <br/> データのヘッダー情報のJSON <br/> HEADERS_JSON の文字列と改行文字のバイト数を示す <br/> `Dmdata-Compression` が設定されていてもヘッダー情報JSONについては、非圧縮となります |

---

#### format: concat

TAR ファイル（拡張子が .tar または .tar.gz）について、DMDATA.JP
が受信した後、TAR形式のデータを解析しなく済むよう以下の通りデータボディを編集しています（以下の数値・データは、1つの受信データを使用して例示しています。）

:::caution
`Dmdata-Compression: gzip` 等で、圧縮されているデータが返答されている場合は、DATA_BODY を解凍してから利用してください。
:::

:::info
展開後のファイル数は、線状降水帯シェープファイルで3個、地域気象観測報の修正報で最大99個、流域雨量指数で13個、洪水警報の危険度分布（流路）で3個となります。
:::

ヘッダー情報の各配列の要素、1個目は受信ファイルの情報、2個目以降は展開後の個々のファイルの情報となります。`length`
のバイト数を抜き出し各ファイルのデータとして処理ができます。

各ファイルを分ける文字列等はありません。

![jmafile-format-concat.svg](/img/reference/jmafile-format-concat.svg)

**HEADERS_JSON を見やすいよう展開**

```json
 [
  {
    "time": "2024-05-25T09:20:00Z",
    "flags": {
      "oflag": "C",
      "product": "Z"
    },
    "author": "RJTD",
    "format": "concat",
    "length": 126,
    "values": [
      "MET",
      "INF",
      "Pslmcs",
      "Fper10min",
      "FH0000-0030"
    ],
    "filename": "Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.tar.gz"
  },
  {
    "time": "2024-05-25T09:20:00Z",
    "flags": {
      "oflag": "C",
      "product": "Z"
    },
    "author": "RJTD",
    "format": "dbf",
    "length": 226,
    "values": [
      "MET",
      "INF",
      "Pslmcs",
      "Fper10min",
      "FH0000-0030"
    ],
    "filename": "Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.dbf"
  },
  {
    "time": "2024-05-25T09:20:00Z",
    "flags": {
      "oflag": "C",
      "product": "Z"
    },
    "author": "RJTD",
    "format": "shp",
    "length": 100,
    "values": [
      "MET",
      "INF",
      "Pslmcs",
      "Fper10min",
      "FH0000-0030"
    ],
    "filename": "Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.shp"
  },
  {
    "time": "2024-05-25T09:20:00Z",
    "flags": {
      "oflag": "C",
      "product": "Z"
    },
    "author": "RJTD",
    "format": "shx",
    "length": 100,
    "values": [
      "MET",
      "INF",
      "Pslmcs",
      "Fper10min",
      "FH0000-0030"
    ],
    "filename": "Z__C_RJTD_20240525092000_MET_INF_Pslmcs_Fper10min_FH0000-0030_shape.shx"
  }
]
```

---

#### エラー

エラーの場合、プレーンテキストを返します。

**HTTPステータスコードのエラーとの対応**

* 401 - 認証関係のエラー
* 403 - 参照できる期間外
* 404 - データが見つからない
