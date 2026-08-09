# Como usar este repositório no dia a dia

Guia rápido para configurar o notebook e trabalhar neste planejamento de qualquer lugar
(empresa, casa, celular).

## 1. Instalar o Git (uma vez só)

- **Windows:** baixe em https://git-scm.com/download/win e instale com as opções padrão. Isso
  também instala o "Git Bash", um terminal que pode ser usado para os comandos abaixo.
- **Mac:** rode `git --version` no Terminal — se não tiver instalado, o macOS oferece pra
  instalar. Ou use `brew install git`.
- **Linux:** `sudo apt install git` (Debian/Ubuntu).

Verifique com:
```bash
git --version
```

## 2. Configurar seu usuário no Git (uma vez só)

```bash
git config --global user.name "Cleverson Tertuliano"
git config --global user.email "SEU_EMAIL_DO_GITHUB@exemplo.com"
```
Use o mesmo e-mail associado à sua conta do GitHub.

## 3. Configurar autenticação com o GitHub (uma vez só)

Instale o GitHub CLI:
- Windows: `winget install --id GitHub.cli` (ou https://cli.github.com)
- Mac: `brew install gh`
- Linux: `sudo apt install gh` (ou instruções em https://cli.github.com)

Depois autentique:
```bash
gh auth login
```
Escolha `GitHub.com` → `HTTPS` → `Login with a web browser` e siga as instruções no navegador.

> Alternativa mais visual, sem terminal: instalar o **GitHub Desktop**
> (https://desktop.github.com) — faz login e clonagem com poucos cliques.

## 4. Clonar o repositório (uma vez só, por máquina)

```bash
cd ~/projetos          # ou a pasta onde você organiza seus projetos
git clone https://github.com/Cleverson74/Cleverson74.git
cd Cleverson74
```

## 5. Editor recomendado

Instale o [VS Code](https://code.visualstudio.com) (gratuito) e abra a pasta clonada:
```bash
cd ~/projetos/Cleverson74
code .
```
Os arquivos `.md` podem ser vistos com visual bonito no modo "Preview" do VS Code, inclusive as
caixinhas de tarefa (`- [ ]`).

## 6. Fluxo do dia a dia (sempre que for mexer no planejamento)

**Antes de editar**, sempre traga o que mudou em outro lugar (ex.: se você editou pelo celular
durante a semana):
```bash
git pull
```

**Depois de editar** os arquivos (marcar tarefas, adicionar ideias, preencher o log semanal):
```bash
git add .
git commit -m "atualiza tarefas da semana"
git push
```

Repita sempre: `pull` → editar → `add` + `commit` + `push`.

## 7. Editando pelo celular (sem instalar nada)

Acesse `github.com/Cleverson74/Cleverson74` pelo navegador ou pelo app oficial do GitHub, entre
na pasta `chimba-fishing/`, abra o arquivo desejado, toque no ícone de lápis ✏️ e edite — isso
já cria um commit automaticamente. Na próxima vez que for usar o notebook, rode `git pull` antes
de continuar editando por lá.

## Resumo dos comandos mais usados

| Comando | Para que serve |
|---|---|
| `git pull` | Traz as últimas alterações antes de começar a trabalhar |
| `git add .` | Marca todos os arquivos alterados para serem salvos |
| `git commit -m "mensagem"` | Salva as alterações localmente com uma descrição |
| `git push` | Envia as alterações salvas para o GitHub |
| `git status` | Mostra o que foi alterado e ainda não foi enviado |
