## 1. Download
### Clone the repository:
* Clone into `~/.zsh`
  ```zsh
  git clone git@github.com:lmllrjr/backbone-zsh-prompt.git ~/.zsh/backbone-zsh-prompt
  ```

or

* Clone into `~/.config/zsh`
  ```zsh
  git clone git@github.com:lmllrjr/backbone-zsh-prompt.git ~/.config/zsh/backbone-zsh-prompt
  ```

### Or for the purists, download the only relevant file `bb.zsh`:
* Download to `~/.zsh`:
  ```zsh
  curl -fLo ~/.zsh/backbone-zsh-prompt/bb.zsh --create-dirs \
  https://raw.githubusercontent.com/lmllrjr/backbone-zsh-prompt/main/bb.zsh
  ```

or

* Download to `~/.config/zsh`:
  ```zsh
  curl --create-dirs -o ~/.config/zsh/backbone-zsh-prompt/bb.zsh \
  https://raw.githubusercontent.com/lmllrjr/backbone-zsh-prompt/main/bb.zsh
  ```

or

* Simply just download the file without creating any directories:
  ```zsh
  curl -O https://raw.githubusercontent.com/lmllrjr/backbone-zsh-prompt/main/bb.zsh
  ```

## 2. Load the prompt in your `.zshrc` file:
* Load from `~/.zsh`:
  ```zsh
  # only load prompt if the `bb.zsh` file exists
  [ -f $HOME/.zsh/backbone-zsh-prompt/bb.zsh ] && \
  source $HOME/.zsh/backbone-zsh-prompt/bb.zsh
  ```

or

* Load from `~/.config/zsh`:
  ```zsh
  # only load prompt if the `bb.zsh` file exists
  [ -f $HOME/.config/zsh/backbone-zsh-prompt/bb.zsh ] && \
  source $HOME/.config/zsh/backbone-zsh-prompt/bb.zsh
  ```