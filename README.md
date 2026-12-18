MeteFlix

Projeto I de Design Hipermédia. Este projeto é uma aplicação de streaming parecida com a Netflix, feita só com HTML e CSS, sem JavaScript.

Ficheiros

O projeto tem dois ficheiros. O index.html tem a estrutura da página e o styleola.css tem o estilo.

Desenho da interface

Usei a abordagem mobile first. Comecei por fazer o CSS para ecrãs de 320 pixeis e depois usei min width para os ecrãs maiores. Escolhi um fundo escuro com o vermelho como cor de destaque. As cores e os espaços estão guardados em variáveis CSS no início do ficheiro, e o CSS está dividido em secções com comentários e sem usar important.

Estrutura do HTML

A página está em português de Portugal e usa as etiquetas header, nav, main, section, article e footer. No início tem um link para saltar para o conteúdo principal. A página tem uma landing page, um mosaico de vídeos por categoria, o detalhe de cada vídeo e uma página de configurações.

Como funciona cada parte

Menu. Tem as cinco categorias, séries, filmes, curtas, originais e documentários, e abre e fecha sem JavaScript. Usei um checkbox escondido e uma label que funciona como botão. Quando o checkbox está marcado o CSS mostra o menu. Em ecrãs a partir de 768 pixeis o menu fica sempre visível na horizontal.

Landing page. Tem o título principal, o slogan, uma imagem de destaque com texto alternativo e um botão que leva ao catálogo.

Mosaico de vídeos. Cada categoria tem um mosaico feito com CSS Grid. Cada cartão tem miniatura, título e ano. Usei container queries para o mosaico ter uma coluna em contentores pequenos, duas colunas a partir de 500 pixeis e quatro colunas a partir de 850 pixeis.

Detalhe do vídeo. Ao clicar num cartão abre um pop up no meio do ecrã com a sinopse, a avaliação e o ano. Cada cartão tem um link para o id de um pop up e o CSS usa a pseudo classe target para mostrar só o pop up que corresponde ao link. O pop up tem position fixed, fica centrado por cima da página e escurece o fundo. O link de fechar volta à categoria e o pop up desaparece. Usei também a pseudo classe has para bloquear o scroll da página enquanto o pop up está aberto.

Avaliação em estrelas. Cada pop up tem uma variável CSS com a nota. O CSS calcula a percentagem de estrelas preenchidas com calc e pinta as estrelas com um linear gradient. O texto alternativo está num aria label.

Configurações. Tem cinco toggles que não são funcionais, legendas, controlo de velocidade, atalhos, comandos de voz e resolução 2K ou 4K. Cada toggle é um checkbox escondido com uma label associada, e o CSS muda a cor e move a bolinha quando está marcado. Estão agrupados num fieldset com legend.

Link para saltar o cabeçalho. No início da página existe um link escondido com o texto Saltar para o conteúdo principal. Fica fora do ecrã com position absolute e um valor de top negativo, e só aparece no topo quando recebe foco, ou seja, quando se carrega na tecla Tab, porque é o primeiro elemento da página. Serve para quem navega só com o teclado passar o cabeçalho e o menu e ir direto ao conteúdo sem ter de carregar em Tab em todos os links. O link aponta para o id conteudo do elemento main.

Acessibilidade

Todas as imagens têm texto alternativo e a navegação funciona só com o teclado, com foco visível. Corrigi o contraste do texto vermelho criando uma variável nova com um vermelho mais claro. Depois do teste no Monitor de Acessibilidade corrigi as labels dos toggles, o nome do logótipo, retirei o formulário que não tinha botão de submeter e acrescentei o link para saltar para o conteúdo. A página não tem scroll horizontal aos 320 pixeis e lê se bem com zoom de 200 por cento.

Teste de acessibilidade

Publiquei a página no GitHub Pages e analisei no Monitor de Acessibilidade. Esqueci me de guardar o relatório de antes das correções, por isso só tenho o relatório do produto final, feito depois de corrigir os erros que o Monitor indicou. O relatório de depois está incluído na entrega.

Resultado depois da correção, (adicionado ao repositorio:eval.csv).

Links

Repositório GitHub, https://github.com/CiscoSonic13/DH-Projeto1-MeteFlix

Página publicada, https://ciscosonic13.github.io/DH-Projeto1-MeteFlix/
