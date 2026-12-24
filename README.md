# site-robson

Site biográfico de **Robson Araújo**, publicado como site estático no domínio [sourobsonaraujo.com.br](https://sourobsonaraujo.com.br).

## Estrutura

```
.nojekyll       # publicação estática sem processamento Jekyll (GitHub Pages)
CNAME           # domínio personalizado: sourobsonaraujo.com.br
index.html      # página biográfica (HTML com CSS embutido)
assets/         # fotos e logos usados pela página
```

A página carrega as fontes Poppins e Newsreader pelo Google Fonts.

## Como visualizar

Abra o arquivo `index.html` diretamente no navegador ou sirva a pasta com um servidor estático local, por exemplo:

```bash
python3 -m http.server 8000
```

Não há etapa de build nem dependências para instalar.

## Publicação

O site é estático e usa o domínio definido em `CNAME`. Não altere `CNAME` nem `.nojekyll` sem ok explícito do Rob, porque isso pode tirar o site do ar ou quebrar o domínio.

## Para agentes de IA

Leia [AGENTS.md](./AGENTS.md) antes de alterar qualquer coisa. Toda mudança entra por Pull Request em uma branch `agent/<agente>-<nome-da-tarefa>`, e o merge em `main` depende do ok explícito do Rob. Este repositório é público: nunca versione segredos ou dados pessoais.
