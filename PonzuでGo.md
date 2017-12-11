このエントリーは [鰻 Advent Calendar 2017](https://adventar.org/calendars/2628) の8日目のエントリーになります。

もうね、正直導入部分に何かネタを書く余裕がなくなってきてます。

---

Ponzu っていう名前の CMS があります。 go 1.8 以降の環境で `go get github.com/ponzu-cms/ponzu/...` って実行するだけでビルドできるようです。

```bash
$ go get github.com/ponzu-cms/ponzu/...
# cd /home/osamu/go/src/golang.org/x/crypto; git pull --ff-only
From https://go.googlesource.com/crypto
   5ef0053..94eea52  master     -> origin/master
You are not currently on a branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

package github.com/ponzu-cms/ponzu/cmd/ponzu
	imports golang.org/x/crypto/acme/autocert: exit status 1
package github.com/ponzu-cms/ponzu/cmd/ponzu/vendor/golang.org/x/crypto/autocert
	imports golang.org/x/crypto/acme: cannot find package "golang.org/x/crypto/acme" in any of:
	/home/osamu/.anyenv/envs/goenv/versions/1.8.3/src/golang.org/x/crypto/acme (from $GOROOT)
	/home/osamu/go/src/golang.org/x/crypto/acme (from $GOPATH)

```

…あれ？

```bash
$ go get golang.org/x/crypto/acme
# cd /home/osamu/go/src/golang.org/x/crypto; git pull --ff-only
You are not currently on a branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

package golang.org/x/crypto/acme: exit status 1
```

あれ？何か間違ったかな？

ってことでメッセージに従って

```bash
$ cd /home/osamu/go/src/golang.org/x/crypto
$ git branch -a
* (HEAD detached at c8b9e63)
  master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master

$ git checkout master
Previous HEAD position was c8b9e63... x/crypto: Add pkcs12 package for reading pkcs12 data
Switched to branch 'master'
このブランチは 'origin/master' に比べて56コミット遅れています。fast-forwardすることができます。
  (use "git pull" to update your local branch)
osamu@osamu-ThinkPad-X230 ~/go/src/golang.org/x/crypto $ git pull
Updating 5ef0053..94eea52
Fast-forward
(以下、省略
```

で、もう一度

```bash
$ go get github.com/ponzu-cms/ponzu/...
$ ls -al ~/go/bin/ponzu 
-rwxr-xr-x 1 osamu osamu 15243916 12月 12 01:10 /home/osamu/go/bin/ponzu
```

ってことで、無事にバイナリができました。続きは明日以降にて。
