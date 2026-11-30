# FRAME

Repositório de **produtos em código** desenvolvidos pelo **setor de Chassi (Frame)** da equipe **FormulaCEM**, da **UFSC Joinville**.

Aqui ficam os scripts, modelos de análise e a documentação ligados à estrutura do carro: chassi tubular, rigidez, segurança estrutural e verificação do regulamento. O objetivo é manter tudo versionado, com histórico, para que qualquer integrante consiga encontrar, reproduzir e evoluir o trabalho dos colegas.

---

## O que entra neste repositório

Exemplos do que faz sentido guardar aqui:

- Scripts de cálculo estrutural (rigidez torcional, flexão, esforços em suportes) em Python ou MATLAB/Octave.
- Arquivos de configuração de análises de elementos finitos (Ansys, Abaqus) em texto, e scripts de pré e pós-processamento.
- Listas de tubos, cortes, espessuras e materiais em CSV, geradas por script ou planilha.
- Scripts de verificação do regulamento (distâncias, diâmetros, espessuras mínimas, envelopes).
- Parâmetros de geometria em texto (coordenadas de nós, dimensões) que alimentam o CAD.
- Documentação técnica: premissas, cargas, condições de contorno, resultados e como reproduzi-los.

O que **não** deve entrar (ou deve ser tratado à parte):

- Arquivos de CAD nativos pesados (SolidWorks, CATIA, Inventor) e resultados completos de FEA. Combine com a liderança se precisam ir para Git LFS ou para outro local de armazenamento.
- Arquivos temporários e de recuperação do CAD ou do solver.
- Senhas, chaves ou dados pessoais.

---

## Estrutura do repositório

Cada produto fica em **uma pasta própria na raiz**, com o nome do produto em MAIÚSCULAS e sem espaços nem acentos.

```
FRAME/
├── README.md
├── RIGIDEZ_TORCIONAL/      <- exemplo: cálculo de rigidez do chassi
│   ├── scripts/
│   ├── dados/              <- entradas leves (CSV, parâmetros)
│   ├── docs/
│   └── README.md           <- o que é, como rodar, premissas
├── VERIFICACAO_REGULAMENTO/
├── LISTA_DE_TUBOS/
└── NOME_DO_PROJETO/
```

Regras da estrutura:

- Uma pasta por produto. Não misture dois projetos na mesma pasta.
- Cada pasta tem seu próprio `README.md` com descrição, ferramentas, versões usadas e como rodar.
- Resultados devem trazer a **data**, as **cargas e condições de contorno**, o **software e a versão**, e a **versão do código** que os gerou.

---

## Visão geral do fluxo de trabalho

```mermaid
flowchart TD
    A([Começar a trabalhar]) --> B[Atualizar o repositório<br/>git pull]
    B --> C[Criar ou editar arquivos<br/>na pasta do seu projeto]
    C --> D{Testou e rodou<br/>sem erros?}
    D -- Não --> C
    D -- Sim --> E[Ver o que mudou<br/>git status]
    E --> F[Selecionar os arquivos<br/>git add]
    F --> G[Registrar a versão<br/>git commit -m 'mensagem']
    G --> H[Enviar ao GitHub<br/>git push]
    H --> I{Push aceito?}
    I -- Sim --> J([Pronto! Aparece no GitHub])
    I -- Não, rejeitado --> K[git pull<br/>resolver conflitos se houver]
    K --> H
```

Resumo: **puxar → editar → adicionar → commitar → enviar.** Sempre faça o `pull` antes de começar, para não trabalhar em cima de uma versão antiga.

---

## Antes de tudo (só na primeira vez)

1. **Conta no GitHub** e acesso à organização **FormulaCEMcodigo**. Peça a um owner para te convidar e aceite o convite.
2. **Instale o Git**: <https://git-scm.com/downloads>
3. **Configure seu nome e e-mail** (aparecem nos commits):

   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu-email@exemplo.com"
   ```

4. **Clone o repositório** numa pasta de sua escolha:

   ```bash
   git clone https://github.com/FormulaCEMcodigo/FRAME.git
   cd FRAME
   ```

   Evite clonar dentro de outro repositório ou dentro de um workspace de outra ferramenta, para o Git não se confundir.

---

## Opção 1: dar commit fora do VS Code (terminal)

Funciona em qualquer terminal: Git Bash, PowerShell ou CMD. Dentro da pasta do repositório:

```bash
# 1. Atualize antes de começar
git pull

# 2. Copie ou edite os arquivos do seu projeto em FRAME/NOME_DO_PROJETO/

# 3. Veja o que mudou
git status

# 4. Escolha o que entra no commit
git add NOME_DO_PROJETO              # só a pasta do seu projeto (recomendado)
# git add .                          # tudo que mudou (use com cuidado)

# 5. Registre a versão com uma mensagem clara
git commit -m "Adiciona script de rigidez torcional do chassi"

# 6. Envie para o GitHub
git push origin main
```

### Adicionando um projeto novo que está em outro lugar

```bash
# dentro da pasta do repositório
mkdir NOME_DO_PROJETO
# copie os arquivos do projeto para dentro dela, SEM pastas de build ou arquivos temporários
```

Crie um `.gitignore` dentro da pasta do projeto, ajustando ao que você usa:

```
# CAD e FEA pesados ou temporários
*.sldprt
*.sldasm
*.slddrw
*.rst
*.rth
*.odb
*.bak
*.tmp
~$*

# Python
__pycache__/
*.pyc
.ipynb_checkpoints/

# MATLAB
*.asv
*.autosave
slprj/
```

Depois siga os passos `git add`, `git commit` e `git push` acima.

---

## Opção 2: dar commit pelo VS Code (interface gráfica)

O VS Code já traz suporte a Git. Opcionalmente, instale as extensões **GitHub Pull Requests** e **GitLens** para ver histórico e autoria direto no editor, mas o fluxo abaixo não depende delas.

```mermaid
flowchart TD
    A([Abrir a pasta do repositório<br/>File > Open Folder]) --> B[Clicar nos 3 pontinhos<br/>do painel Source Control<br/>e escolher Pull]
    B --> C[Editar ou adicionar arquivos]
    C --> D[Abrir Source Control<br/>ícone de ramificação ou Ctrl+Shift+G]
    D --> E[Clicar no + ao lado dos arquivos<br/>Stage Changes]
    E --> F[Escrever a mensagem<br/>na caixa de texto]
    F --> G[Clicar em Commit]
    G --> H[Clicar em Sync Changes<br/>ou Push]
    H --> I([Conferir no GitHub])
```

Passo a passo:

1. **Abra a pasta do repositório** (`File > Open Folder`).
2. **Atualize**: no painel *Source Control*, clique nos três pontinhos (`...`) e escolha **Pull**.
3. **Edite ou adicione** os arquivos do seu projeto. Eles aparecem na lista de alterações.
4. **Stage**: clique no **+** ao lado de cada arquivo (ou no **+** de *Changes* para todos). Evite fazer stage de arquivos de build ou dados pesados.
5. **Mensagem**: escreva uma mensagem curta e clara na caixa acima da lista.
6. **Commit**: clique no botão **Commit**.
7. **Envie**: clique em **Sync Changes** (ou nos `...` > **Push**).
8. Na primeira vez, o VS Code abre o navegador para você **entrar na sua conta do GitHub**. Autorize.

Dica: se o VS Code perguntar *"There are no staged changes. Would you like to stage all?"*, clique em **Always** só se tiver certeza de que não há arquivos indesejados na lista.

---

## Boas práticas de commit

- Um commit = uma mudança com sentido. Evite "vários assuntos num commit só".
- Mensagem no imperativo e objetiva:
  - `Adiciona lista de tubos com diâmetros e espessuras`
  - `Corrige carga aplicada no suporte da suspensão`
  - `Atualiza verificação de distâncias do regulamento`
- Rode o script ou a análise **antes** de enviar. O `main` deve sempre funcionar.
- Sempre faça `git pull` antes de começar e antes de enviar.
- Trabalhou em um projeto? Mexa só na pasta dele. Isso evita conflitos com os colegas.
- Mudou geometria, material ou carga? Escreva na mensagem do commit o **motivo** e o **efeito esperado** na rigidez ou no peso, e atualize o README do projeto.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `rejected ... fetch first` ou `non-fast-forward` | Alguém enviou antes. Rode `git pull`, resolva conflitos se houver, e depois `git push`. |
| `Permission denied` ou erro 403 | Sua conta não tem permissão de escrita. Peça acesso a um owner da organização. |
| `Author identity unknown` | Faltou configurar nome e e-mail (veja a seção "Antes de tudo"). |
| `fatal: not a git repository` | Você está fora da pasta do repositório. Entre nela com `cd`. |
| Arquivo `.lock` impedindo o git (`File exists`) | Garanta que nenhum git está rodando e apague o arquivo `.lock` indicado na mensagem. |
| Subiram arquivos pesados ou gerados sem querer | Adicione-os ao `.gitignore` e rode `git rm -r --cached NOME_DA_PASTA` antes do próximo commit. |

---

## Contato

Dúvidas sobre acesso ou organização do repositório: procure a liderança do setor de Chassi (Frame) da **FormulaCEM, UFSC Joinville**.
