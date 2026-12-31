# Guia do conteúdo do site

Leia este arquivo antes de editar. Ele serve para pessoas e para sessões de IA.

Este repositório tem **só o conteúdo** do site de um departamento do San Mateo Research Complex (SMRC), uma comunidade de roleplay da SCP Foundation no Roblox. Layout, estilo e testes ficam em [TAYSEC-LEnOS/SiteTemplate](https://github.com/TAYSEC-LEnOS/SiteTemplate) e valem para todos os departamentos: não crie CSS, layouts ou `package.json` aqui.

Cada push na `main` testa e publica o site. Se um teste falhar, o site antigo continua no ar e o motivo aparece na aba Actions.

## Editor visual (Pages CMS)

A equipe edita em <https://app.pagescms.org>, sem mexer em arquivos. Cada **Save** é um commit na `main` e já publica.

- O que aparece lá está em `.pages.yml`. Uma seção nova precisa entrar nesse arquivo: copie um bloco parecido, com `name` próprio. Um campo novo no topo das páginas também.
- Convide pessoas em **Collaborators**, pelo e-mail. Elas podem editar tudo deste site, inclusive pôr HTML nele: convide só quem é de confiança. Os convites valem só para este repositório.
- Os commits delas aparecem em nome do aplicativo, sem dizer quem editou. `settings.commit.identity: user` mostraria o nome, mas também o **e-mail** de cada uma, no histórico público.
- O editor não mostra erros de publicação. Se a mudança não aparecer no site em alguns minutos, veja a aba Actions. As causas mais comuns são link quebrado e travessão no texto.
- Imagens escolhidas no editor precisam estar em `img/`; ele recusa salvar com uma de `/assets/img/`.
- Botões e outros HTML se editam no modo **Source**.

## Arquivos

| Arquivo | O que é |
|---|---|
| `site.json` | Nome, lema, emblema, capa e links |
| `news.json` | Notícias. `[]` esconde a área da página inicial |
| `.pages.yml` | O que o editor visual mostra |
| `<seção>/index.md` | Capa da seção. Obrigatória: sem ela, a seção não entra no menu |
| `<seção>/<página>.md` | Página da seção |
| `img/` | Imagens do departamento |
| `.github/workflows/pages.yml` | Publicação. Não mude |

A página inicial é montada sozinha a partir das seções. Os `.md` da raiz, como este, não viram página. Não crie seções chamadas `news` ou `search`: esses endereços já são do site.

`site.json`:

- `main`: endereço do site principal, com `https://` e sem barra no final. Os botões de inscrição abrem `<main>/applications/`.
- `discord`: convite do servidor. Opcional: só mostra o ícone no rodapé.
- `group`: grupo do Roblox. O exemplo usa o grupo principal; troque pelo do departamento.
- `emblem`: uma imagem quadrada, com pelo menos 420 px: `/img/emblem.png`. Sem ela, fica o selo da Foundation.

- `motto`: lema, embaixo do nome. Opcional.
- `cover`: foto de fundo da página inicial, deitada, com pelo menos 1920 px de largura e o assunto à direita: `/img/cover.jpg`. Sem ela, fica a do site principal.

Com `main` vazio, os botões de inscrição ficam desligados. Um endereço sem `https://`, como o do `localhost`, é recusado na publicação.

`news.json`: promoções, mudanças de regra, eventos passados. A página inicial mostra as 3 primeiras e `/news/` mostra todas, então não apague as antigas. A data é `ano-mês-dia` e decide a ordem.

```json
{ "date": "2026-12-20", "title": "Escorts come first", "text": "Uma ou duas frases, em inglês.", "link": "/documents/report-001/" }
```

`title` e `link` são opcionais.

## Trocar os exemplos

Os textos que vêm no começo são **inventados**: não são regras, cargos ou anomalias oficiais.

- Troque todos antes de publicar, inclusive as notícias de `news.json` e a foto da galeria.
- **Peça ao usuário o que faltar.** Nunca invente regras, cargos, nomes ou links. Cargo sem ninguém fica `Vacant`.
- Apague as seções que o departamento não usa. O menu se ajusta; o teste aponta os links que sobraram.

| Tipo de site | Seções que mais importam |
|---|---|
| Departamento de pesquisa | `getting-started`, `records`, `code-of-conduct`, `subdivisions` |
| Código de regras (ética, justiça) | `code-of-conduct`, com mais partes e capítulos, e `faq` |
| Auditoria, corregedoria | `documents`, `staff`, `faq` |

## Páginas

Uma pasta com `index.md` é uma seção. Cada outro arquivo da pasta entra sozinho na capa, no menu lateral e nos botões Previous e Next.

```markdown
---
title: "SCP-049: The Doctor"
summary: Uma frase sobre a página, em inglês.
category: Euclid
order: 2
facts:
  - label: Class
    value: Euclid
  - label: Testing clearance
    value: SC-2
---
## Description

Texto.
```

| Campo | Uso |
|---|---|
| `title` | Obrigatório. Entre aspas se tiver `:` |
| `summary` | Uma frase. Aparece no topo da página, na lista e no Google |
| `order` | Posição. Com o mesmo número, vale a ordem do título (SCP-131 antes de SCP-1068) |
| `category` | Título que agrupa páginas ("Part I. Introduction", "Euclid") |
| `facts` | Ficha no topo da página. Número entre aspas: `"12"` |
| `questions` | Perguntas que abrem ao clicar, com `question` e `answer`; veja `faq/index.md` |
| `team` | Pessoas com foto, em grupos; veja abaixo |
| `gallery` | Fotos e vídeos com crédito; veja abaixo |

- Páginas da mesma `category` precisam ficar em sequência no `order`, senão o título se repete. Em `records`, use o mesmo `order` para toda a classe: 1 Safe, 2 Euclid, 3 Keter.
- Links internos começam e terminam com `/`: `[texto](/records/example-001/)`. Imagens: `![descrição](/img/foto.png)`.
- Todo título ganha uma âncora: `## 2. Uniform` vira `#2-uniform`. Mudar o texto do título muda a âncora.
- Uma página também pode ser `.html`, com os mesmos campos no topo e só o miolo, sem `<html>` nem `<body>`.

- Páginas com 4 ou mais títulos `##` ganham um índice no topo. A busca acha todas as páginas sozinha.

### Equipe e histórico

```yaml
team:
  - name: Department Command
    members:
      - { role: Director of Research, name: NomeNoRoblox }
      - { role: Deputy Director, name: Vacant }
```

- Um grupo para cada nível, do mais alto para o mais baixo. `name` é o **usuário do Roblox**: a foto vem dele na publicação. Para usar outra, ponha `photo: /img/foto.png`.
- Em `staff/command-history.md`, cada pessoa tem `period: March 2026 to July 2026`. Quando alguém sair do cargo, passe a pessoa para lá em vez de apagar.

### Galeria

```yaml
gallery:
  - { image: /img/foto.jpg, title: Squad in the snow, credit: NomeDoAutor }
  - { video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ", title: Breach drill, credit: NomeDoAutor }
```

`video` é o endereço do vídeo no YouTube. Publique só o que o autor autorizou, sempre com `credit`.

### Manual do novato e subdivisões

- `getting-started/new-member-handbook.md`: o que fazer do primeiro turno à primeira promoção. A lista de "Your first promotion" precisa bater com `ranks-and-promotions.md`.
- `subdivisions/`: uma página por equipe, com requisitos, vagas (`Places` em `facts`), liderança e perguntas. As vagas são escritas à mão.

## Botões

São os do site principal. Em Markdown, escreva o HTML:

```html
<p class="actions">
	<a class="button solid" href="/getting-started/">Get started</a>
	<a class="button" href="/faq/">Questions</a>
</p>
```

`solid` é a ação principal, já branca: só uma por grupo.

## Regras

- O site é em inglês simples; este guia é em português.
- Sem travessão (`—` ou `–`): o teste recusa. Use vírgula, dois pontos ou ponto.
- **Tudo aqui é público**, inclusive o repositório e o histórico dele. Nada de chaves, dados pessoais, investigações abertas ou documentos internos. Nunca chame a API do ORACLE daqui.
- Não copie textos ou imagens de outras comunidades. Os sites que inspiraram a estrutura (`scd`, `coe` e `aac` em `paragon.directory`) são só referência de organização.
- Textos da SCP Wiki são CC BY-SA 3.0: dê o crédito ao autor e o link do artigo na própria página.

## Ver no PC

Precisa do Node 24. O conteúdo fica dentro da pasta `content` do template:

```bash
git clone https://github.com/TAYSEC-LEnOS/SiteTemplate
cd SiteTemplate
git clone <este repositório> content
npm install
npm start     # http://localhost:8091
npm test      # o mesmo teste da publicação
```
