## Brew Mac
1. **Install Brew**
```
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. **Install Cask**
```
> brew install cask
```
```
> brew list --cask
```
3. **Install Java**
```
> brew install --cask java11
```
```
> export CPPFLAGS="-I/usr/local/opt/openjdk@11/include"
```
```
> export PATH="/usr/local/opt/openjdk@11/bin:$PATH"
```
```
> java -version
```
4. **Install Eclipse-JEE**
```
> brew install --cask eclipse-jee
```


