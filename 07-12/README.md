# ArtSpace — Where creativity finds its place.

## 1. Análise do filme

**1. Por que o Facebook se tornou tão popular?**

O Facebook se tornou popular porque facilitou a comunicação entre as pessoas. A plataforma permitia compartilhar fotos, conversar, conhecer pessoas e manter contato com amigos em um só lugar. Além disso, era fácil de utilizar e ajudava a conectar diferentes grupos.

**2. Qual necessidade das pessoas a rede social atendia?**

Atendia à necessidade de comunicação e interação social. As pessoas podiam manter contato com amigos e familiares, conhecer novas pessoas e compartilhar acontecimentos, mesmo estando longe umas das outras.

**3. O que faz uma pessoa querer continuar utilizando uma aplicação?**

Uma pessoa continua utilizando uma aplicação quando ela é útil, fácil de entender, agradável e oferece recursos interessantes. Uma boa experiência, novidades e a possibilidade de interagir com outras pessoas também ajudam a manter o interesse.

**4. O que vocês fariam de diferente se fossem os criadores do Facebook?**

Criaríamos uma plataforma com mais controle sobre a privacidade, menos pressão por curtidas e maior liberdade para personalizar o conteúdo. Também daríamos mais espaço para comunidades com interesses específicos.

**5. Qual a importância da experiência do usuário para o sucesso de uma rede social?**

A experiência do usuário é importante porque influencia a vontade de continuar utilizando a plataforma. Uma interface organizada, bonita e fácil de entender facilita a navegação e torna a utilização mais agradável.

---

## 2. Planejamento da rede social

**Nome:** ArtSpace.

**Slogan:** Where creativity finds its place.

**Público-alvo:**

Artistas, ilustradores, designers, estudantes de arte e pessoas interessadas em desenho, pintura, ilustração e criação de personagens.

**Objetivo:**

Criar um espaço onde artistas possam compartilhar suas criações, apresentar seus trabalhos, trocar experiências e conhecer outras pessoas com interesses semelhantes.

**Principais funcionalidades:**

- Publicação de desenhos, pinturas e ilustrações.
- Portfólios individuais para apresentar trabalhos.
- Sistema de hashtags para encontrar temas, estilos e fandoms.
- Curtidas e comentários nas publicações.
- Possibilidade de acompanhar outros artistas.
- Comunidades organizadas por interesses artísticos.
- Espaço dedicado à valorização da arte feita por pessoas.

**Diferencial:**

O ArtSpace valoriza a criatividade e a autoria humana, propondo uma comunidade que não permite a publicação de imagens produzidas por inteligência artificial generativa. Além disso, oferece portfólios individuais e um sistema de hashtags que facilita encontrar artistas, estilos e fandoms específicos.

**Paleta de cores:**

- Roxo: #7652C8
- Lilás: #BDA6ED
- Fundo claro: #F5F1FA
- Texto escuro: #292333
- Branco: #FFFFFF

**Identidade visual:**

A interface utiliza um estilo moderno, criativo e elegante. O roxo representa criatividade e personalidade, enquanto os tons claros deixam a navegação mais leve e organizada.


---

## 3. Desenvolvimento

O projeto foi feito apenas com HTML e CSS (sem JavaScript, banco de dados ou servidor). Curtir, seguir, comentar, editar e os filtros do portfólio funcionam só com recursos do CSS (checkbox escondido, `:target` e `:has`). Os dados não são salvos: ao recarregar a página, voltam ao estado inicial.

| Arquivo | Função |
|---|---|
| `index.html` | Página de login (identidade visual, e-mail, senha e botão de entrar) |
| `feed.html` | Página principal: menu, informações do usuário, campo de publicação, três publicações e botões de curtir, comentar e compartilhar |
| `explore.html` | Explorar categorias, hashtags e comunidades |
| `portfolio.html` | Portfólio individual do artista |
| `style.css` | Estilos de todas as páginas |
| `imagens/` | Imagens locais: `login.jpg`, `feed1.jpg` a `feed3.jpg` (feed) e `post1.jpg` a `post3.jpg` (portfólio) |

Todas as páginas estão conectadas por links (login → feed → explorar → portfólio → sair).

---

## 4. Heurísticas de Nielsen

### 1ª — Visibilidade do estado do sistema

**Exemplo 1 — Página atual destacada no menu.** O item ativo (Início, Explorar, Portfólio) e o filtro selecionado ficam em roxo e em negrito, com `aria-current="page"`. *Justificativa:* a pessoa sempre sabe em que parte da rede está.

**Exemplo 2 — Notificações não lidas.** O sino mostra um contador vermelho com o número de notificações novas. *Justificativa:* informa que há novidades sem precisar abrir nada.

**Exemplo 3 — Publicações curtidas x não curtidas.** "Curtir" vira "Curtido", com coração preenchido e cor diferente. O botão "+ Seguir" também vira "✓ Seguindo". *Justificativa:* a ação recebe resposta visível imediata (feito com CSS).

**Exemplo 4 — Filtros do portfólio.** Ao escolher uma categoria, só os trabalhos dela aparecem e o filtro fica destacado. Os corações das obras também mudam de cor ao curtir.

### 2ª — Correspondência entre o sistema e o mundo real

**Exemplo 1 — Ícones familiares.** Coração (curtir), balão (comentar), lupa (buscar), sino (notificações), casa (início), bússola (explorar), imagens (portfólio). *Justificativa:* são símbolos conhecidos de outras redes e do dia a dia.

**Exemplo 2 — Linguagem do público-alvo.** Termos como *portfólio*, *sketchbook*, *fanart*, *OC*, *hashtags* e *comunidades* fazem parte do universo de quem desenha. Os textos de uso estão em português.

**Exemplo 3 — Datas e horários em formato conhecido.** O feed mostra "há 2 horas" e "ontem", e ao passar o mouse aparece a data completa no padrão brasileiro (ex.: 10/12/2026 às 10:30, relógio de 24 horas).

**Exemplo 4 — Cabeçalho de data.** O feed exibe o dia da semana por extenso ("QUINTA-FEIRA, 10 DE DEZEMBRO"), como em uma agenda.

### 3ª — Controle e liberdade do usuário

**Exemplo 1 — Cancelar uma publicação.** O campo de criar publicação tem o botão "Cancelar", que limpa o texto antes de publicar. *Justificativa:* a pessoa pode desistir sem ficar presa à ação.

**Exemplo 2 — Comentar, editar e excluir.** O botão "Comentar" abre a caixa de comentário (com "Cancelar" e "Enviar"). Depois de enviado, o comentário próprio mostra "Editar" (com "Salvar" e "Cancelar") e "Excluir". Ao salvar aparece a marca "(editado)". *Justificativa:* a pessoa pode desistir, corrigir ou apagar o que escreveu. Tudo é feito só com HTML e CSS (cada botão é um `label` ligado a um `checkbox` ou `radio` escondido), por isso o texto exibido é um exemplo fixo.

**Exemplo 3 — Desfazer curtidas e seguir.** Clicar de novo em "Curtido" ou "Seguindo" desfaz a ação (há uma dica na curtida).

**Exemplo 4 — Sair da conta.** O link "Sair" está disponível em todas as páginas.

### 4ª — Consistência e padrões

**Exemplo 1 — Mesmo cabeçalho e logo em todas as páginas.** O logo "ArtSpace." usa o mesmo roxo e a mesma fonte (Playfair Display) no login, feed, explorar e portfólio. As páginas Explorar e Portfólio têm a mesma altura, espaçamento, tamanho de fonte e ícones no menu.

**Exemplo 2 — Mesmos nomes para as mesmas ações.** "Início", "Explorar", "Portfólio", "Sair" e "Voltar ao início" aparecem sempre com o mesmo nome e o mesmo ícone, sem alternar entre "Feed" e "Início".

**Exemplo 3 — Botões padronizados.** Os botões principais (Entrar, Publicar, Salvar) são roxos e os secundários (Cancelar) têm contorno, com o mesmo arredondamento e a mesma fonte.

**Exemplo 4 — Paleta, fontes e ícones únicos.** Todas as páginas usam as mesmas variáveis de cor, Playfair Display nos títulos, Poppins nos textos e ícones Font Awesome.

---

## 5. Por que escolher o ArtSpace?

Porque é uma rede feita para artistas, e não uma rede genérica onde a arte se perde no meio de outros conteúdos. No ArtSpace a arte feita por pessoas é protegida, não há imagens de IA generativa, cada artista tem seu próprio portfólio e as hashtags e comunidades ajudam a encontrar estilos e fandoms específicos. Também há menos pressão por curtidas e mais espaço para mostrar processo criativo e trocar experiências.
