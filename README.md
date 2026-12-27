# aspeddro.github.io

Site pessoal desenvolvido com Jekyll.

## Requisitos

- Ruby 3.3 (definido em `.ruby-version`)
- Bundler

## Executar localmente

Na pasta do projeto, instale as dependências:

```sh
bundle config set --local path vendor/bundle
bundle install
```

Inicie o servidor:

```sh
bundle exec jekyll serve --livereload
```

Abra <http://localhost:4000>. Para encerrar, pressione `Ctrl+C`.
Após alterar `_config.yml`, reinicie o servidor.

## Conteúdo e layout

- `index.md`: conteúdo da página inicial. Mantenha o frontmatter YAML no início.
- `_layouts/default.html`: estrutura HTML das páginas.
- `assets/css/style.css`: arquivo para adicionar os estilos do site.
- `_config.yml`: título, descrição, URL e configurações do Jekyll.
- `404.html`: página de erro.

O layout usa os estilos nativos do navegador como ponto de partida.
Para criar outra página, adicione um arquivo Markdown com frontmatter YAML.

## Build

```sh
bundle exec jekyll build
```

Os arquivos para publicação são gerados em `_site/`.

## GitHub Pages

O workflow `.github/workflows/deploy.yml` instala as dependências Ruby, gera o
site e publica `_site/` a cada push na branch `main`. Também pode ser iniciado
manualmente na aba **Actions**.
