これは [Gentoo Advent Calendar 2017](https://adventar.org/calendars/2532) の3日目のエントリーです。

# Pygoscelis Papua Linux

Amazon EC2 で Gentoo イメージを探してみると Pygoscelis Papua Linux っていうイメージが目につきます。これは [Dowd and Associates](http://www.dowdandassociates.com/) っていうサイトが提供している Gentoo Linux のイメージらしいです。

このイメージを利用するには EC2 に登録されているイメージを選択するだけという素晴しく簡単な方法で利用できます。

![Pygoscelis Papua Linux](https://user-images.githubusercontent.com/369315/33540224-783daf20-d90d-11e7-8436-4410d852d8db.png)

起動した Pygoscelis Papua Linux に ssh でログインするには ec2-user っていうユーザでログインします。

/etc/gentoo-release を見ると Gentoo Base System release 2.4.1 のようです。(って、この番号って昔からでしたっけ？)

```bash
ec2-user@ip-172-31-28-94 ~ $ cat /etc/gentoo-release 
Gentoo Base System release 2.4.1
```

インストールされているパッケージを /var/lib/portage/world で確認すると以下のようです。

```bash
ec2-user@ip-172-31-28-94 ~ $ cat /var/lib/portage/world
app-admin/logrotate
app-admin/mcelog
app-admin/sudo
app-admin/syslog-ng
app-arch/unzip
app-editors/nano
app-editors/vim
app-misc/screen
app-portage/eix
app-portage/gentoolkit
dev-vcs/git
mail-mta/ssmtp
net-misc/curl
net-misc/dhcpcd
net-misc/ntp
sys-boot/grub-static
sys-fs/lvm2
sys-fs/mdadm
sys-kernel/gentoo-sources
sys-process/atop
sys-process/fcron
sys-process/htop
```

ディスクの使用状況を確認すると…

```bash
ec2-user@ip-172-31-28-94 ~ $ df -h
ファイルシス   サイズ  使用  残り 使用% マウント位置
/dev/xvda1       9.8G  3.1G  6.2G   34% /
devtmpfs          10M     0   10M    0% /dev
tmpfs            100M  428K  100M    1% /run
none             499M     0  499M    0% /dev/shm
cgroup_root       10M     0   10M    0% /sys/fs/cgroup
```

あれ？思ったより使ってる？って思って各ディレクトリを確認すると… 

```bash
ec2-user@ip-172-31-28-94 ~ $ sudo du /*/ -sh
8.8M	/bin/
4.3M	/boot/
0	/dev/
11M	/etc/
28K	/home/
32M	/lib/
16K	/lost+found/
4.0K	/media/
4.0K	/mnt/
4.0K	/opt/
0	/proc/
4.0K	/root/
428K	/run/
11M	/sbin/
0	/sys/
12K	/tmp/
3.0G	/usr/
50M	/var/
```

安定の /usr/ 配下が結構使ってて…

```bash
ec2-user@ip-172-31-28-94 ~ $ du /usr/*/ -sh
39M	/usr/bin/
157M	/usr/include/
517M	/usr/lib/
94M	/usr/libexec/
16K	/usr/local/
732M	/usr/portage/
3.8M	/usr/sbin/
314M	/usr/share/
1.2G	/usr/src/
4.0K	/usr/tmp/
15M	/usr/x86_64-pc-linux-gnu/
```

Portage ツリーとカーネルソースが大部分を占めているので納得の使用量でした。 Portage ツリーが残っているので逆にパッケージ入れるためにすぐ emerge まわせて嬉しいですね。

GLSA を確認するとセキュリティアップデートはまだ大丈夫な様子。

```bash
ec2-user@ip-172-31-28-94 ~ $ glsa-check -t affected
This system is not affected by any of the listed GLSAs
```

試しに XFCE4 環境を作成

```bash
ip-172-31-28-94 /home/ec2-user # USE="X" emerge xfce4-meta x2goserver
```
…とやってからもう9時間以上経ちますが、全然終わりません。やっぱり t2.micro ではスペックが低すぎて時間かかりすぎました…orz

ビルドが終わったらまた更新します ><。
