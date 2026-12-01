# Visual Sinalização — Obras

Aplicação web estática para pesquisa e conferência de logradouros e planejamento de roteiros de serviços.

## Publicação com GitHub Pages

1. Envie os arquivos desta pasta para a raiz do repositório (incluindo `index.html`, `roteirizador.html`, `README.md` e `.nojekyll`).
2. No repositório, acesse **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/(root)` e clique em **Save**.
5. Aguarde a publicação e abra o endereço mostrado nas configurações do GitHub Pages.

## Roteirizador V1

- Abre pelo botão **Abrir roteirizador** na página inicial.
- Permite duas formas de entrada: colar várias coordenadas (uma por linha, no formato `latitude, longitude` ou `latitude longitude`) ou pesquisar logradouros pelo nome e adicioná-los individualmente à lista de serviços.
- A pesquisa de logradouros consulta primeiro o Photon e usa o Nominatim como alternativa quando o primeiro serviço falha ou não encontra resultados. A cidade/bairro informado é usado como contexto da busca. Os resultados mostram tipo de elemento, bairro, município, estado e CEP quando disponíveis, além de permitir pré-visualizar cada opção no mapa antes de adicionar. Os pontos podem representar uma posição aproximada da rua, não necessariamente o número ou o lado exato da via. A busca pública possui limites de uso e depende de internet.
- É possível combinar coordenadas coladas e logradouros pesquisados no mesmo roteiro.
- Permite informar a quantidade de equipes e usa a base configurada no projeto.
- Agrupa os pontos geograficamente, calcula uma sequência de visita com matriz de tempos/distâncias viárias e tenta melhorar a ordem com 2-opt.
- Gera um link individual por equipe. O link contém os dados do roteiro e pode ser aberto no celular, sem login ou instalação.
- Mostra todos os pontos e o percurso completo no mapa do encarregado. O botão **Começar rota** ativa o modo de execução: destaca o próximo atendimento, permite abrir esse destino no Google Maps, marcar cada serviço como concluído e avançar automaticamente para o próximo. Ao concluir todos, apresenta a etapa de retorno à base.
- O progresso das marcações fica salvo localmente no navegador/celular que abriu o link. Não é sincronizado com outros aparelhos; cada encarregado mantém seu próprio andamento.

## Limitações importantes da V1

- A hospedagem é estática e os roteiros são transportados no próprio link. Não existe sincronização centralizada entre celulares nem histórico compartilhado nesta versão.
- O cálculo viário usa o servidor público de demonstração OSRM (`router.project-osrm.org`), que depende de internet, pode impor limites e não oferece garantia de disponibilidade. Não representa trânsito em tempo real.
- A distribuição entre equipes é uma heurística geográfica (agrupamento por proximidade), seguida de otimização local da sequência. Não é uma solução matemática global ótima para todos os cenários.
- Por limite do serviço público de matriz usado nesta versão, cada equipe pode receber até 95 serviços por cálculo. Aumente o número de equipes se necessário.
- Os links de roteiro não são privados: qualquer pessoa que receber o link poderá visualizar os pontos. Não inclua informações pessoais ou sigilosas.
- O site publicado pelo GitHub Pages é público. Não coloque informações internas ou dados pessoais neste repositório.

## Dependências externas

Leaflet e tiles públicos do ArcGIS World Street Map para o mapa; Photon e Nominatim públicos para busca de logradouros; OSRM público para cálculo de rotas; Google Maps para navegação individual até o próximo destino. É necessário acesso à internet no computador e no celular.


### Pesquisa com sugestões (autocomplete)

As barras de logradouro e cidade/bairro oferecem sugestões enquanto o usuário digita (a partir de 3 caracteres), com seleção por clique ou teclado. A busca usa Photon/OpenStreetMap e continua permitindo a pesquisa manual pelo botão quando as sugestões não estiverem disponíveis.


### Links compartilháveis das equipes

Os links individuais agora compactam os dados do roteiro em formato gzip quando o navegador oferece suporte, reduzindo bastante o tamanho. O botão de WhatsApp envia uma mensagem com o endereço completo em uma linha separada, para facilitar a identificação automática como link clicável. Em navegadores sem suporte à compactação, o sistema usa o formato anterior sem compactação.
