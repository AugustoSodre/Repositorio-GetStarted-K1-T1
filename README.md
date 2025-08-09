git init                 -> Inicializa um repositório Git.

git status               -> Exibe o estado atual do repositório, mostrando arquivos
modificados, preparados para commit e não rastreados.

git add <arquivo>        -> Adiciona um arquivo na área preparação, preparando-o para
commit.

git add .                -> Adiciona todos os arquivos na área preparação, preparando-o
para commit.

git commit -m “mensagem” -> Registra as mudanças adicionadas ao repositório com uma
mensagem.

git rm --cached -r .     -> Remove arquivos e diretórios da área de preparação,
mantendo-os no diretório de trabalho.

git restore <arquivo>    -> Restaura um arquivo modificado para a versão do último
commit.

git restore --stage <arquivo> -> Retira um arquivo do staging sem perder as alterações.

git checkout <arquivo>   -> Restaura um arquivo para a versão do último commit.

git clean -f             -> Remove arquivos não rastreados do diretório de trabalho.

git reset --hard         -> Descarta todas as alterações locais e volta ao último
commit
