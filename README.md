Trying to organize my e-book collection and learn DBIx::Class at the same time

# Installation

## Perl dependencies

See [cpanfile](cpanfile).

### Debian/Ubuntu

* Runtime
```
sudo apt install libdbix-class-perl libdbd-sqlite3-perl libsql-translator-perl
```
* Development
```
sudo apt install libperl-critic-perl libdevel-cover-perl libtest-fatal-perl xclip
```

## Additional software used for development

* `checkmake` - linter/analyzer for Makefiles
```
go install github.com/checkmake/checkmake/cmd/checkmake@latest
```

Following software is required for `make prompt` target:

* `files-to-prompt` (original Python version) or `files-to-prompt-rust`
```
cargo install files-to-prompt
```
* `xclip`
