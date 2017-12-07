このエントリーは [鰻 Advent Calendar 2017](https://adventar.org/calendars/2628) の7日目のエントリーになります。

[6日目](http://tsukaman.hateblo.jp/entry/2017/12/06/130744)のエントリーで [@tsukaman](https://twitter.com/tsukaman) さんが技術系に起動修正してくれたので、僕も技術系の話をまた書くことにします。そして今日のエントリーは失敗談なので、読むだけ時間の無駄ですよ？

何度も言うけど「ここは鰻だぜ？」

---

# AWS EC2 のインスタンス起動ウィザードにある「クイックスタート」に表示される AMI の ID が知りたい

僕の検索能力が乏しいので、実はどこかで AWS さんが公開していてくれてるのかもしれない。そうだったらいいなぁ…。って思いながら書いてます。

![クイックスタート](https://user-images.githubusercontent.com/369315/33704955-cadb99a2-db71-11e7-9edd-339a6cf93713.png)

そう、これだよこれ、この一覧に出てくる AMI が欲しいんです。

ってことで、 `aws ec2 describe-images` で何とか取得できないかな？と思って、

* State は available
  * State が available じゃないやつは当然ながらクイックスタートの一覧には存在しない (と思う)
* Public は true
  * クイックスタートの一覧にあるのはパブリックイメージなので
* VirtualizationType は hvm
  * クイックスタートの一覧には paravirtual なイメージが1つだけ確認できてるけど、今回は対象外にする。(理由は後述)
* ImageType が machine なもの (kernel や ramdisk)は取得したくない

これ以外に「AMI のオーナーが amazon なもの」っていう縛りを入れようとしたんですが、RHEL のイメージのオーナーは amazon さんじゃなかったので…

で、そんな条件を filter オプションにちりばめたワンライナーがこちら。(改行してなくてごめんなさい)

```bash
aws ec2 describe-images --filters "Name=state,Values=available,Name=is-public,Values=true,Name=virtualization-type,Values=hvm,Name=image-type,Values=machine" | jq -r '.Images[] | [ .OwnerId, .Name, .CreationDate, .Description, .ImageLocation, .ImageId, .VirtualizationType, .Hypervisor, .State, .Public, .ImageType ]' | tr -d '[]' | sed -z "s/,\n/,/g" | grep -v "^$" | sort > all-public-list.csv
```

が、これで取得しても AMI が6万個以上ヒットします。片やクイックスタートにある AMI は36個。

と思って取得したリストを眺めていると…

```json
[
  "013907871322",
  "suse-sles-11-sp4-v20160214-pv-ssd-x86_64",
  "2016-02-14T15:09:20.000Z",
  "SUSE Linux Enterprise Server 11 SP4 (PV, 64-bit, SSD-Backed)",
  "amazon/suse-sles-11-sp4-v20160214-pv-ssd-x86_64",
  "ami-0c535562",
  "paravirtual",
  "xen"
]
```

あれ？ VirtualizationType が paravirtual なものもヒットしてる…。 Filter オプションで `Name=virtualization-type,Values=hvm` って指定したのに…。

ってことで、先程のワンライナーを以下のように変更

```bash
aws --profile=gocid ec2 describe-images --filters "Name=state,Values=available,Name=is-public,Values=true,Name=virtualization-type,Values=hvm,Name=image-type,Values=machine" | jq -r '.Images[] | [ .OwnerId, .Name, .CreationDate, .Description, .ImageLocation, .ImageId, .VirtualizationType, .Hypervisor, .State, .Public, .ImageType ]' | tr -d '[]' | sed -z "s/,\n/,/g" | grep -v "^$" | grep -v paravirtual | sort > all-public-list.csv
```

これで約3万5千個…。なるべく同じイメージは日付を見て新しいものだけにすれば何とかなるのかな…？と思い、例えば SUSE Linux Enterprise Server を見てみると…

```bash
$ grep "SUSE Linux Enterprise Server" all-public-list.csv | grep "013907871322"| sed -e "s/.*\(\"SUSE .*\"\),  \"amazon.*/\1/"|sort -u
"SUSE Linux Enterprise Server 11 SP 4 for SAP CAL (HVM, 64-bit, SSD Backed)"
"SUSE Linux Enterprise Server 11 SP 4 with RightLink 6.3 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 11 SP4 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 11 SP4 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 11 Service Pack 3 (HVM, 64-bit, SSD-backed)"
"SUSE Linux Enterprise Server 11 Service Pack 3 with RightLink 6.1 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 11 Service Pack 4 (HVM, 64-bit, SSD-backed)"
"SUSE Linux Enterprise Server 11 Service Pack 4 for SAP CAL (HVM, 64-bit, Magnetic-Backed)"
"SUSE Linux Enterprise Server 11 Service Pack 4 for SAP CAL (HVM, 64-bit, SSD Backed)"
"SUSE Linux Enterprise Server 11 Service Pack 4 with RightLink 6.3 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 11 Service Pack 4 with RightLink 6.3 (HVM, 64-bit, SSD-backed)"
"SUSE Linux Enterprise Server 12 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 ECS Optimized (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP1 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP1 ECS Optimized (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP1 For SAP Applications (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP1 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP2 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP2 ECS Optimized (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP2 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP3 (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP3 ECS Optimized (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 SP3 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server 12 Service Pack 1 for SAP CAL (HVM, 64-bit, SSD Backed)"
"SUSE Linux Enterprise Server 12 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server for SAP Applications 12 SP2 for BYOS (HVM, 64-bit, SSD-Backed)"
"SUSE Linux Enterprise Server for SAP Applications 12 SP3 for BYOS (HVM, 64-bit, SSD-Backed)"
```

27種類…いや、ここからクイックスタートに登録されている2種類「SUSE Linux Enterprise Server 12 SP3 (HVM), SSD Volume Type」と「SUSE Linux Enterprise Server 11 SP4 (HVM), SSD Volume Type」をどう「それだ」と結びつけたらいいのか…

ってことで、この方法で絞っていくのは無理そうでした…orz

