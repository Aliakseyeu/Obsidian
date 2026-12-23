#mac #zsrhc 

[[Mac]]
[[zshrc]]
[[Docker]]

```bash
mkdir -p ~/.docker/completions

docker completion zsh > ~/.docker/completions/_docker

echo 'FPATH="$HOME/.docker/completions:$FPATH"' >> ~/.zshrc

echo 'autoload -Uz compinit && compinit' >> ~/.zshrc

source ~/.zshrc
```

[[Restart]]