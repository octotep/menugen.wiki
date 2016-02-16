## Dependencies
In order to get `menugen` working on OS X, you're going to need [homebrew](brew.sh) installed. This can be done as following:

``` sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Once homebrew is installed, you'll need to install a few packages. First up is `bash`, since `menugen` requires a much more modern version than what OS X comes with by default.

``` sh
brew install bash
```

Next, since `md5sum` doesn't exist on OS X, you'll need to install `md5sha1sum`:

``` sh
brew install md5sha1sum
```

Finally, since BSD `sed` has different flags from GNU `sed`, you'll need to install GNU `sed` so that it replaces BSD `sed` on your system:

``` sh
brew install gnu-sed --with-default-names
```

## Interfaces
Now that you have the dependencies installed, you can install `fzf` for the terminal interface, and/or `xmenu` for a graphical one.

### fzf
To install `fzf`, you simply need to use Homebrew again:

``` sh
brew install fzf
```

### xmenu
Since neither `rofi` or `dmenu` work outside of Linux (being dependent on X), you'll have to use `xmenu`, which is a `dmenu` inspired application for OS X.

It can be found [here](https://github.com/uluyol/xmenu), simply follow the instructions in the README to install it.