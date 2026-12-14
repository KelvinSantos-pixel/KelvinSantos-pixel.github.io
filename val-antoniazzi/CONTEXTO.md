# Site da Dra. Val Antoniazzi (cliente)

Página única em `index.html` (HTML, CSS e JS no mesmo arquivo), publicada pelo GitHub Pages em
https://kelvinsantos-pixel.github.io/val-antoniazzi/

## Dados confirmados
- Dra. Val Antoniazzi, biomédica, CRBM 21641, mais de 14 anos (Instagram, nov/2026).
- Av. Sinfrônio Brochado, 624, sala 109, Barreiro, Belo Horizonte, MG, 30640-000.
- WhatsApp (31) 99711-9993, links via api.whatsapp.com/send.
- Google: nota 5,0 com 30 avaliações (dez/2026).

## A confirmar com a Val
- Horário (seg a sex 9h–18h, sáb 9h–12h), tirado do resumo do Google.
- Nomes de cursos e pós-graduações para a linha do tempo.
- Autorização das pacientes das fotos de antes e depois.
- Textos das explicações dos tratamentos na galeria.

## Não usar (sem fonte)
Do site antigo (esteticavalantoniazzi.vercel.app): "+500 pacientes", "4,9 de satisfação",
"+13 anos" e as 6 avaliações com nomes (não batem com o Google).

## Pastas
- `val.jpg`: foto de jaleco (Instagram).
- `galeria/`: fotos da vitrine (Instagram).
- `midia/`: vídeos e fotos do site antigo, já comprimidos.
- `fonts/`: Playfair Display (títulos) e Figtree (texto) hospedadas aqui (não usar Google Fonts). Os arquivos Fraunces ficaram na pasta, mas não são mais usados.

## Estado em 06/12/2026 (12h)
Ordem: topo com o nome dela, confiança, resultados (comparador), teste "Qual tratamento é para você?" e planejador de pós,
tratamentos, oferta de pós, fios de PDO, avaliações, sobre (vídeo), vitrine, como funciona, por que biomédica, dúvidas, contato.
Cores: rosê da marca + azul-marinho só nos detalhes; brilho de fundo bem fraco (pedido da Emanuelly).
A confirmar com a Val: textos dos benefícios na vitrine e sugestões do teste de tratamento.

## Mudança em 07/12/2026
- Topo: a foto `val.jpg` ocupa a tela toda. No computador, ela vai até as bordas de cima, da direita e de baixo e se funde com o creme à esquerda. No celular, fica atrás do texto branco. O arco e a grade de pontos saíram.
- Títulos: Playfair Display no lugar da Fraunces "soft".
- A foto tem 720×960. Para o fundo inteiro no computador, falta uma foto deitada de 1920 px ou mais.
- O CSS novo está no fim do `<style>`, no bloco "hero com a foto em tela cheia".

## Desempenho (07/12/2026)
- Bloco "desempenho no computador" no fim do `<style>`. A borda que gira (`.glow`) só anda ao passar o mouse, a luz de fundo (`body::before`) ficou parada e o vidro sobre fundo liso não usa mais desfoque. A legenda da vitrine também perdeu o desfoque e ganhou um fundo 88% branco.
- Ao criar efeito novo, evitar desfoque (`backdrop-filter`) sobre coisas que se mexem e animação infinita de variável CSS.

## Vitrine (07/12/2026)
- No computador, há setas ‹ › ao lado do título "O cuidado em cada detalhe". Cada clique passa uma foto, e depois a vitrine espera 2,5 s para voltar a andar sozinha. Com o mouse em cima, ela fica parada. No celular não há setas: o cliente arrasta com o dedo.

## Avaliações (07/12/2026)
- Só a Euniceia tem foto (`midia/euniceia.jpg`). As outras três têm um círculo (`.rev-av`): "P" para a Dra. Patrícia Bragança e um ícone neutro para as duas "Cliente".
- Não usar foto de perfil do Google ou do Instagram. A Val pede a foto e a autorização à cliente; com isso, trocar o `.rev-av` por `<img>`, como no cartão da Euniceia.

## Regras de publicação
Ajustes pequenos podem ir direto; mudanças grandes, mostrar prévia antes.

## CX + motion 3D (10/12/2026, branch `val/cx-motion-3d`, ainda não publicado)
Referências: Pinterest (pele em camadas 3D, esferas de vidro, creme e rosê).
- Topo: as pérolas de vidro saíram em 12/12/2026 (ficavam soltas em cima da foto). Não recolocar.
- Seção nova `#como-age` (depois de Tratamentos): pele em 3D com 4 camadas. Cada aba (Botox, labial, bioestimulador, fios, drenagem) abre as camadas de cima e mostra onde age, quando aparece, quanto dura, volta à rotina e retorno. Dados no objeto `T` do script.
- Seção nova `#cuidado` (depois de "Como funciona"): procedimento e data → marcos de revisão e retoque, um arquivo .ics gerado no aparelho (só os lembretes futuros) e o WhatsApp com a mensagem pronta. Dados no objeto `P`.
- Avaliações: faixa "Avaliar no Google".
- Etapas com 01–04, entrada das seções com giro 3D leve e cartões que inclinam com o mouse. Com movimento reduzido no sistema, fica só a opacidade.

## A confirmar com a Val (novo)
Prazos das abas da pele e do calendário (efeito, duração, revisão em 15 dias, retoques). São valores comuns de mercado, não dela.

## Pele em 3D v2 (11/12/2026, branch `val/pele-3d-v2`)
- As placas empilhadas viraram um corte de pele em SVG, desenhado pelo script (bloco "pele em 3D v2"): epiderme com pelos, derme com colágeno, capilares, artéria e veia com sangue correndo, gordura com células e vaso linfático, e músculo com fibras.
- Cada aba é uma animação com passos numerados e uma barra para arrastar: Botox (agulha até o músculo, que para de contrair, e a ruga do topo some), labial (gel na derme e volume), bioestimulador (partículas e colágeno novo), fios (cânula leva o fio roxo pela gordura e a pele sobe) e drenagem (ondas das mãos, gotas de inchaço somem e a linfa acelera).
- Os quadros-chave ficam em `T[...].k`, e os parâmetros (W ruga, K contração, G gel, C colágeno, F fio, S inchaço...) ficam em `D`.
- Só anima com a seção na tela. Com movimento reduzido no sistema, mostra direto o resultado final.
- No celular, as abas vêm antes do desenho.

## Rolagem mais lisa (12/12/2026)
Bloco "rolagem mais lisa" no fim do `<style>`: sem desfoque de fundo no cabeçalho, no menu, no selo CRBM e nos botões sobre fotos; a foto do topo não guarda mais filtro depois de entrar; as luzes com `filter: blur` viraram degradês; o recorte da seção de contato anima uma vez ao aparecer (não a cada rolagem).
No script: a pele 3D só refaz as formas quando elas mudam e lê os trajetos de uma tabela; a vitrine não faz nada fora da tela; o vídeo dos fios só toca visível.
Regra: nada de `filter`/`backdrop-filter` em coisa que se mexe ou fica fixa na tela.

## Menu em tablet (12/12/2026)
Bug antigo: entre 761 e 1020px o menu em linha não cabia (logo quebrava e "Agendar" saía cortado). O botão de menu agora vale até 1020px (bloco "menu em tablet" no fim do `<style>`).

## Origem do WhatsApp + "Aberto agora" (14/12/2026, branch `val/whatsapp-origem`)
- Cada botão de WhatsApp manda uma mensagem diferente (`data-msg`), para a Val saber de onde veio o contato, sem custo e sem rastreador. Não repetir mensagem entre botões (checar: 0 repetidas).
  - Topo "Agendar": "Quero agendar uma avaliação." · Hero: "Vi o seu site e quero agendar a minha avaliação." · Faixa: "Quero marcar um horário para avaliação." · Contato: "...no consultório do Barreiro." · Botão flutuante: "Tenho uma dúvida sobre os procedimentos." · Barra fixa (celular): "Vim pelo site e quero agendar uma avaliação." · Foto da Val na vitrine: "...uma avaliação com você."
  - Tratamentos: "Quero agendar {botox/preenchimento labial/drenagem linfática}." · Catálogo e vitrine: "Quero saber mais sobre...". Teste: "Fiz o teste no site...". Pele 3D: "Vi no site onde/como...". Calendário: "Fiz {procedimento} em {data} e quero agendar meu retorno."
- Aviso `.open-now` (hero e faixa): calcula pelo horário de Brasília (Intl, America/Sao_Paulo), atualiza a cada minuto. Horário no JS: seg–sex 9–18, sáb 9–12 (**a confirmar com a Val**; mudar no objeto `H`).

## Kit de cuidados e lista de retornos (14/12/2026, branch `val/kit-e-retornos`)
- `cuidados/index.html`: página pública com 5 abas (botox, labial, bio, fios, drenagem/pós-op): o que é normal por dia, o que evitar, quando chamar a Val, aviso de pronto-socorro (SAMU 192) e calendário de retorno com .ics. Link direto por aba: `cuidados/?t=botox|labial|bio|fios|drenagem`. Ligada pela seção `#cuidado` do site (o link segue o procedimento escolhido).
  - **Textos são orientações gerais: a Val precisa revisar** (prazos de "evite", massagem do bioestimulador, sinais de alerta). Ficam no objeto `K` do script.
- `retornos/index.html`: página só da Val (noindex, sem link no site). Ela anota paciente, WhatsApp, procedimento e data; a página separa atrasados / próximos 14 dias / mais para frente e monta a mensagem de WhatsApp com o link dos cuidados. Dados só no `localStorage` do aparelho dela (chave `val-retornos-v1`); cópia .json/.csv e restauração (só acrescenta, não apaga). Lembretes no objeto `P` (revisão 15 dias, retoque botox 120, manutenção labial/fios 240...). Procedimento antigo: lembretes vencidos há mais de 7 dias ficam como feitos, menos o último.
- QR code para a recepção: o Chrome gera (Compartilhar › Criar QR code) com o link `cuidados/`.
- Ficaram com a Val: domínio próprio (~R$ 40/ano, cadastro dela), "preço a partir de" (valores dela) e mais avaliações (autorização das pacientes).

## Pele em 3D v3 (14/12/2026, branch `val/pele-3d-v3`)
- Agulha com haste de tamanho variável: a seringa fica sempre fora da pele (antes entrava inteira na derme). Fios: a cânula entra pela lateral.
- Rugas: três sulcos no topo (sombra + brilho) e três vales no corte; somem com o tratamento. Toxina virou nuvem lilás difusa + anel de onda + zona "calma" no músculo.
- Faces laterais com fibras do músculo e células de gordura; sombra embaixo do músculo; pelos mais suaves.
- Movimento: easing por trecho no keyframe (`[t, valor, 'o'|'i'|'io']`); todo tratamento fecha com uma faixa de brilho passando no topo (parâmetro `Z`). Continua sem `filter` (o `fGlow` que sobrava saiu).
