# DermaPlus: Site de Clínica Dermatológica

Site em **HTML e CSS** para uma clínica dermatológica, com menu lateral, apresentação da clínica, tabela de serviços com preços, área de contatos com mapa e um formulário de mensagem.

Projeto feito para praticar a estrutura de uma página institucional e o layout com CSS.

## O que tem no site

| Seção | Conteúdo |
|---|---|
| Início | título da clínica, imagem da recepção e mensagem de boas-vindas |
| Quem Somos | missão e proposta da clínica, com imagem |
| Nossos Serviços | texto de apresentação, imagem e tabela com serviço, descrição e preço |
| Contatos | telefone, e-mail, endereço, mapa incorporado, link para a página de agendamento e formulário de mensagem |

A página de agendamento (`siteagendamento.html`) ainda é um aviso de "em desenvolvimento".

## Como a página funciona

- **Menu lateral:** uma lista (`<ul>`) de links que levam às seções Início, Sobre, Serviços e Contato, por âncoras (`#sobre`, `#contato`...).
- **Layout em duas colunas:** o `.wrapper` usa `display: flex` com largura fixa de 1200px; o menu ocupa 15% e o conteúdo (`.main`) 85%, empilhando header, conteúdo e rodapé em coluna.
- **Tabela de serviços:** `<table>` com cabeçalho (`<th>`) e três serviços.
- **Mapa:** um `<iframe>` do Google Maps no rodapé.
- **Formulário:** campos de nome, e-mail, telefone e mensagem, todos com `required`, e botões de enviar e limpar. O envio ainda não está ligado a nenhum serviço.
- **Voltar ao topo:** o link no fim da página aponta para `#menu`.

## O que pratiquei

- Estrutura de um documento HTML e divisão da página em blocos com `<div>` e classes
- Hierarquia de títulos, parágrafos e ênfase com `<b>` e `<i>`
- Imagens com texto alternativo (`alt`)
- Tabelas
- Formulários com `<label>`, tipos de `<input>` (`text`, `email`, `tel`) e validação `required`
- Incorporação de conteúdo externo com `<iframe>`
- Links internos por âncora e link para outra página
- CSS em arquivo separado, cores de fundo por seção e layout com Flexbox

## Tecnologias

`HTML` `CSS`

## Como ver o projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/gabinasciment/site-dermaplus.git
   ```

2. Abra o arquivo `index.html` no navegador.

Não é preciso instalar nada.

## Estrutura

```
site-dermaplus/
├── index.html              ← página principal com menu, seções e formulário
├── siteagendamento.html    ← página de agendamento (em desenvolvimento)
├── base.css                ← layout e cores das seções
├── assets/
│   ├── headerecepcao.png   ← imagem do topo
│   ├── sobre.png           ← imagem da seção Quem Somos
│   ├── servicos.png        ← imagem da seção Nossos Serviços
│   └── footer.png          ← imagem da seção Contatos
└── README.md
```

Feito por **Gabriela Nascimento**, estudante de Ciência da Computação na FAESA.
[GitHub](https://github.com/gabinasciment) · [LinkedIn](https://www.linkedin.com/in/gabrielanasciment/)
