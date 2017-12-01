去る 2017/08/27 に [JTF 2017](http://2017.techfesta.jp/) というイベントがありました。

そのイベントで私は [cronやDHCPなど「あって当たり前な機能」の最新ツール事情2017](https://speakerdeck.com/habuka036/cronyadhcpnado-atutedang-tariqian-naji-neng-falsezui-xin-turushi-qing-2017) という発表を行いました。

これがまぁ、酷い資料でして、まぁ読んで頂ければわかるんですが「最新ツール事情」って題しているのに、取り上げたツールは全く触ってないんですよ。えぇ、「こんなイケてそうなツールがあるから皆触ってみるといいよ。俺はまだ触ってないけどなー」っていう丸投げ方式。世の SIer もびっくりするほどの丸投げ方式。

それでも会場の皆さんは優しい人達だったので、私の発表を暖かい目で見守ってくれたり、何故か笑ってくれたりもしました。一部の人達からは「おい、鰻の出番はいつだ？」とか、よくわからないことも訊かれました。「最新ツール事情」って題しているのに鰻ですって。ちょっと仕事のしすぎで疲れてるんじゃないでしょうか？技術イベントで鰻の話とか、正直言って病院に行くことを勧めるレベルです。

ってことで、今日はその丸投げしたお題のうちのひとつである Dkron を動かしてみて、伏線の回収とさせて頂こうと思います。

あ、言い忘れました。このエントリーは [鰻 Advent Calendar 2017](https://adventar.org/calendars/2628) の一日目のエントリーになります。そう、鰻のためのアドカレなのに技術の話をするという、「お前こそ病院に行けよ」っていう話です。 ✌(´◓q◔｀)✌

---

# 環境を作ってみる

ドキュメントでお勧めしている方法は apt リポジトリを使用する方法ですが、OS およびディストリビューションがある程度絞られてしまうため、一般的？なほうを試します。

Dkron を動かすためにはデータストアとして KVS を動かしておく必要があり、サポートしている KVS は etcd, Consul, Zookeeper だそうです。別の日のエントリーで Consul について触れようと思うので、今日は etcd を使うことにします。

あ、ちなみに今回 Dkron を動かす環境は packet 上に CoreOS 3台立てました。こんな感じで。
![3台](https://user-images.githubusercontent.com/369315/33471264-d925c08a-d6af-11e7-8088-f6961564c8b0.png)

| ホスト名 | Private IP |
|--------|------------|
| batch1 | 10.64.35.1 |
| batch2 | 10.64.35.3 |
| batch3 | 10.64.35.5 |

OpenVDC って書いてありますが、このエントリーでは気にしないでくださいwww

## etcd 環境

今回 CoreOS を使ってるので、etcd はもうインストール済み。なので、起動だけ。

```bash
$ etcd2 --name batch1 --initial-advertise-peer-urls http://10.64.35.1:2380 \
> --listen-peer-urls http://10.64.35.1:2380 \
> --listen-client-urls http://10.64.35.1:2379,http://127.0.0.1:2379 \
> --advertise-client-urls http://10.64.35.1:2379 \
> --initial-cluster-token etcd-cluster-1 \
> --initial-cluster batch1=http://10.64.35.1:2380,batch2=http://10.64.35.1:2380,batch3=http://10.64.35.1:2380 \
> --initial-cluster-state new
```

```bash
core@batch2 ~ $ etcd2 --name batch2 --initial-advertise-peer-urls http://10.64.35.3:2380 \
> --listen-peer-urls http://10.64.35.3:2380 \
> --listen-client-urls http://10.64.35.3:2379,http://127.0.0.1:2379 \
> --advertise-client-urls http://10.64.35.3:2379 \
> --initial-cluster-token etcd-cluster-1 \
> --initial-cluster batch1=http://10.64.35.1:2380,batch2=http://10.64.35.3:2380,batch3=http://10.64.35.5:2380 \
> --initial-cluster-state new &
```

```bash
core@batch3 ~ $ etcd2 --name batch3 --initial-advertise-peer-urls http://10.64.35.5:2380 \
> --listen-peer-urls http://10.64.35.5:2380 \
> --listen-client-urls http://10.64.35.5:2379,http://127.0.0.1:2379 \
> --advertise-client-urls http://10.64.35.5:2379 \
> --initial-cluster-token etcd-cluster-1 \
> --initial-cluster batch1=http://10.64.35.1:2380,batch2=http://10.64.35.3:2380,batch3=http://10.64.35.5:2380 \
> --initial-cluster-state new &
```

## dkron 環境

* まずバイナリを[ダウンロード](https://github.com/victorcoder/dkron/releases)します。
* ダウンロードしたファイルを展開します。

```bash
$ tar -xzvf dkron_0.9.6_linux_amd64.tar.gz 
dkron_0.9.6_linux_amd64/dkron-processor-syslog
dkron_0.9.6_linux_amd64/dkron-processor-files
dkron_0.9.6_linux_amd64/dkron-processor-log
dkron_0.9.6_linux_amd64/dkron
dkron_0.9.6_linux_amd64/README.md
dkron_0.9.6_linux_amd64/LICENSE
$ cd dkron_0.9.6_linux_amd64
$ mkdir -p config           
```
* 以下のコマンドを実行して Baes64 で暗号化された鍵を生成します。

```bash
$ ./dkron keygen
```

* 以下の設定ファイルを config/dkron.json として配置します。

```json
{
  "backend": "etcd",
  "backend_machine": "127.0.0.1:2379",
  "server": false,
  "debug": false,
  "tags": {
    "role": "web",
    "datacenter": "east"
  },
  "keyspace": "dkron",
  "encrypt": "前述で生成した鍵",
  "join": [
    "10.64.35.1",
    "10.64.35.3",
    "10.64.35.5"
  ],
  "webhook_url": "https://hooks.slack.com/services/XXXXXX/XXXXXXX/XXXXXXXXXXXXXXXXXXXX",
  "webhook_payload": "payload={\"text\": \"{{.Report}}\", \"channel\": \"#batch\"}",
  "webhook_headers": "Content-Type:application/x-www-form-urlencoded",
  "mail_host": "mx1.habuka.jp",
  "mail_port": 25,
  "mail_username": "dkron",
  "mail_password": "jka^fo4iej@vw32eo",
  "mail_from": "dkron@habuka.jp",
  "mail_subject_prefix": "[Dkron]"
}
```

* そして起動します

```bash
$ ./dkron agent -server
```

* Dkron のダッシュボード(:8080ポート)にアクセスし以下の画面が表示されれば成功です。

![Dkron のダッシュボード](https://user-images.githubusercontent.com/369315/33474978-fd6f9294-d6bf-11e7-9c6f-58ee49e154d1.png)

---

続きは別の日の [鰻 Advent Calendar 2017](https://adventar.org/calendars/2628) にて書きます。
