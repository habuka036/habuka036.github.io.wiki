このエントリーは [鰻 Advent Calendar 2017](https://adventar.org/calendars/2628) の8日目のエントリーになります。

もうね、正直導入部分に何かネタを書く余裕がなくなってきてます。

---

Ponzu っていう名前の CMS があります。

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

```bash
$ go get -u github.com/google/acme
```