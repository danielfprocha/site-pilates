# Jardim Pilates

Site institucional de um **estúdio de pilates fictício** no bairro Buritis, em Belo Horizonte. O projeto foi feito com HTML, CSS e JavaScript puros, sem frameworks, e reúne apresentação do estúdio, tabela de preços das aulas, localização, contatos, avaliações e botão de agendamento pelo WhatsApp.

🔗 **Demonstração:** https://danielfprocha.github.io/site-pilates/

> Todos os dados do site (nome, endereço, telefones, preços, redes sociais e avaliações) são **fictícios** e servem apenas como demonstração.

## Funcionalidades

- **Navegação fixa** com links de âncora para cada seção da página
- **Seção "Sobre Nós"** com texto, foto e vídeo institucional incorporado (Vimeo)
- **Catálogo de aulas** em cards com imagem, descrição e tabela de preços: Experimental (gratuita), Avulsa, Individual, em Grupo, Clínico e Gestacional
- **Localização** com mapa do Google Maps incorporado e horários de funcionamento
- **Contatos** com links para WhatsApp e e-mail, além de botão que **copia o telefone** para a área de transferência com feedback visual
- **Redes sociais** (Instagram, Facebook e TikTok)
- **Avaliações de clientes** em cartões com nota e data
- **Botão flutuante do WhatsApp** e chamadas para agendar a aula experimental, com mensagem pré-preenchida
- **Layout responsivo**, adaptado de desktop a celular com media queries

## Otimização para buscadores (SEO)

- Título, `meta description` e tag `canonical`
- Tags **Open Graph** para pré-visualização em redes sociais
- Dados estruturados **JSON-LD** (`schema.org/SportsActivityLocation`) com endereço, coordenadas, horários e catálogo de serviços com preços
- `robots.txt` e `sitemap.xml`
- Verificação de propriedade do Google Search Console
- Imagens em **WebP**, com `loading="lazy"` e dimensões declaradas para evitar saltos de layout

## Tecnologias

- **HTML5** semântico
- **CSS3**, com variáveis (custom properties) para cores, fontes, sombras e bordas, Flexbox, Grid e media queries
- **JavaScript** (vanilla), para a função de copiar o telefone
- **Google Fonts**: Goudy Bookletter 1911, DM Sans e Inter
- **Vimeo** (player) e **Google Maps** (embed)
- Hospedagem no **GitHub Pages**

## Estrutura do projeto

```
site-pilates/
├── index.html
├── style/
│   └── style.css
├── js/
│   └── main.js
├── images/
│   ├── geral/        # logo, favicon, ícones, foto do estúdio e imagem de compartilhamento
│   └── servicos/     # imagens de cada tipo de aula
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

## Autor

**Daniel** ([@danielfprocha](https://github.com/danielfprocha))
