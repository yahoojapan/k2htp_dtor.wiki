# 使い方 [![To English](../wiki/images/jp.png)](Usage)

## サンプルコンフィグレーション
K2HTPDTORとK2HTPDTORSVRの利用するコンフィグレーションのサンプルを示します。

### 再転送された終端サーバー上のコンフィグレーション
#### K2HTPDTORSVR
- INI形式
[dtor_test_trans_server.ini](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_server.ini)
- YAML形式
[dtor_test_trans_server.yaml](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_server.yaml)
- JSON形式
[dtor_test_trans_server.json](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_server.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/test_json_string.data) ファイルの中の "DTOR_TEST_TRANS_SERVER_JSON=" の以降の文字列

#### CHMPX
K2HTPDTORSVRと同じコンフィグレーションです。

### 再転送する中継サーバー上のコンフィグレーション
#### K2HTPDTORSVR
- INI形式
[dtor_test_server.ini](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_server.ini)
- YAML形式
[dtor_test_server.yaml](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_server.yaml)
- JSON形式
[dtor_test_server.json](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_server.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/test_json_string.data) ファイルの中の "DTOR_TEST_SERVER_JSON=" の以降の文字列

#### CHMPX（スレーブノード：再転送先への接続）
- INI形式
[dtor_test_trans_slave.ini](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_slave.ini)
- YAML形式
[dtor_test_trans_slave.yaml](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_slave.yaml)
- JSON形式
[dtor_test_trans_slave.json](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_trans_slave.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/test_json_string.data) ファイルの中の "DTOR_TEST_TRANS_SLAVE_JSON=" の以降の文字列

#### CHMPX（サーバーノード：転送元からの接続）
K2HTPDTORSVRと同じコンフィグレーションです。

### 転送元のK2HTPDTORが使用するコンフィグレーション
#### K2HTPDTOR
- INI形式
[dtor_test_slave.ini](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_slave.ini)
- YAML形式
[dtor_test_slave.yaml](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_slave.yaml)
- JSON形式
[dtor_test_slave.json](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/dtor_test_slave.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/k2htp_dtor/blob/master/tests/test_json_string.data) ファイルの中の "DTOR_TEST_SLAVE_JSON=" の以降の文字列

## 簡単な動作確認
K2HTPDTORおよびK2HTPDTORSVRをビルドした後で、簡単な動作確認をします。  
動作確認は、トランザクションを再転送する動作を確認します。

1. ビルド成功

1. 終端ホストのCHMPXサーバーノードを起動
 ```
$ chmpx -conf dtor_test_trans_server.ini
 ```

1. 終端ホストのK2HTPDTORSVRを起動
 ```
$ k2htpdtorsvr -conf dtor_test_trans_server.ini
 ```

1. 中継ホスト上の終端CHMPXと接続するCHMPX（スレーブノード）を起動
 ```
$ chmpx -conf dtor_test_trans_slave.ini
 ```

1. 中継ホスト上の転送元が接続するCHMPX（サーバーノード）を起動
 ```
$ chmpx -conf dtor_test_server.ini
 ```

1. 中継ホストのK2HTPDTORSVRを起動
 ```
$ k2htpdtorsvr -conf dtor_test_server.ini
 ```

1. 転送元ホスト上の中継CHMPXと接続するCHMPX（スレーブノード）を起動
 ```
$ chmpx -conf dtor_test_slave.ini
 ```

1. 転送元ホスト上のトランザクションを発生させるテストプログラムを起動
 ```
	$ k2htpdtorclient -f dtor_test_archive.data -l k2htpdtor.so -p dtor_test_slave.ini -c 1
 ```
_このプログラムはテスト専用プログラムです。_

以上のようにして、トランザクションが転送できていることが確認できます。
各プログラムは、シグナルHUPを送ることにより終了できます。
