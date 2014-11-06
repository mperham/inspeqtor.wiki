Inspeqtor is written in Go 1.3.  The following commands should get you passing tests:

```
brew update
brew install go
export GOPATH=~
mkdir -p ~/src/github.com/mperham/inspeqtor
git clone git://github.com/mperham/inspeqtor ~/src/github.com/mperham/inspector
cd ~/src/github.com/mperham/inspeqtor
make prepare
make

ok  	inspeqtor	0.029s
ok  	inspeqtor/conf/global	0.012s
ok  	inspeqtor/conf/inq	0.009s
ok  	inspeqtor/metrics	0.032s
ok  	inspeqtor/services	0.048s
ok  	inspeqtor/util	0.006s
```

## Submitting a Pull Request

Here's a checklist for submitting any non-trivial pull request:

* do you have a test to verify proper behavior?
* did you update Changes.md with a one-line description and give yourself credit?
* do you need to update any wiki content once the PR has been accepted?

## Dependencies

I make every effort to avoid dependencies.  If you want to submit a pull request which would introduce a 3rd party dependency, I'd suggest you open an issue so we can discuss it first.