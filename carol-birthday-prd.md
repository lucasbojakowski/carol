# PRD — Página Interativa de Aniversário da Carol

## Nome do conceito
**Código Artemis**

## Premissa
Uma página única, elegante e misteriosa, feita para a Carol abrir no celular. Um jogo para demonstrar o quanto ela é especial para o Lucas. Ela passa por pequenas charadas e microdesafios resgatando os presentes e desvendando o mistério final:


A página precisa parecer mais um **ritual de descoberta** do que um “checkout de presente”.

---

## Objetivo emocional
Fazer a Carol sentir 4 coisas:

- que o Lucas prestou atenção no que ela sente
- que existe delicadeza e intenção em cada detalhe
- que o colar foi escolhido com simbolismo, sem ser explícito sobre o colar ser um presente também.

---

## Objetivo do produto
Criar uma experiência mobile-first que:

- seja bonita e memorável
- use efeitos 3d, animações e transições
- termine com um reveal claro e emocionante

---

## Público
A Carol.

Tom ideal:
- feminino sofisticado
- editorial
- íntimo
- levemente lúdico
- misterioso, mas não infantil

---

Styling Guidelines:

Os textos de narrativa aparecem como sendo digitados.
Elementos possuem animações suaves e fluidas.
Transições entre telas são suaves e fluidas.
Efeitos 3D e partículas são sutis e elegantes.
Os vídeos de fundo devem ser loopados e não interativos e pagina deve rolar verticalmente sobre o vídeo.
Todos os elementos são responsivos, sofisticados e com toque editorial premium.
O tema deve seguir o mito de Ártemis, a deusa da caça e da lua.
Uso de scrollytelling para criar uma experiência imersiva.
Uso de svgs estáticos e animados para ilustrar os elementos.
Textos de Narrativa devem ser Serifados, os da charada devem ser Sans-serif.
As opções e elementos interativos devem estar em Cards para facilitar a interação e visualização sobre o vídeo ou imagem de fundo.

---

## Estrutura da experiência

### 0 — Tela de entrada
Objetivo: criar curiosidade.

* Imagem de fundo: [imagem](./src/lib/assets/sections/intro-1.jpeg)

Narrativa:
- “Existe um presente esperando por você.”
- “Mas ele não aparece de uma vez.”
- “Primeiro, você precisa atravessar o Código Artemis.”


CTA:
- Ela vai clicar na carta e a imagem é substituida pelo video 1
video 1: [vídeo](./src/lib/assets/sections/intro-action.mp4)

Após o vídeo 1, a tela transita para a seção 1.


### 1. O Enigma das Águas

* Vídeos de fundo: [vídeo 1](./src/lib/assets/sections/hair-background-final.mp4)
* Narrativa: "Para caminhar sob a luz da lua e desvendar o Enigma de Ártemis, a caçadora deve primeiro passar pelo ritual de renovação nas águas sagradas."

* Charada: 
"A deusa da lua não usa coroa de prata,
Mas uma moldura que o vento conduz.
O seu primeiro prêmio não se guarda na caixa,
É um tempo de escolha, pra trazer nova luz.
O que deve ser renovado antes da caçada final?"

**Ela scrolla para baixo e temos 5 opções de escolha.**

* Vídeo de fundo: [imagem](./src/lib/assets/sections/hair-background-2-final.mp4)

* Opções: 
1. O Arco (ao selecionar um toast aparece: "A caçadora ainda não precisa de suas armas. O preparo vem antes da ação. Tente novamente")
2. O Manto (ao selecionar um toast aparece: "O vento conduz o manto, mas não é ele que emoldura a verdadeira essência. Tente novamente")
3. O Cabelo (a resposta correta. Ao selecionar o card desaparece e o texto é digitado na tela: "O enigma das águas sagradas foi cumprido. Você ganhou o direito da escolha!" -> tela transita para escolha de tratamento)
4. O Espirito (ao selecionar um toast aparece: "O espírito já é forte, mas o ritual exige algo mais tangível. Tente novamente")
5. A Joia (ao selecionar um toast aparece: "Você está tentando adivinhar o futuro... mas não tente apressar o destino. Tente novamente")

**Transição para escolha.**

Imagem de fundo: [imagem](./src/lib/assets/sections/hair-result.jpeg)

* Escolhas
Ao escolher uma opção mostramos o nome completo do tratamento e o que ele faz, apenas uma opção pode ser selecionada, ela pode ver todas antes de escolher.

* Ritual I -- Véu de Seda
Nutrição profunda, maciez e brilho.
Detalhes: Baseado no Kérastase Nutriboost.
[imagem do tratamento](./src/lib/assets/hair/kerastase-nutriboost.jpg)


* Ritual II -- Fio de Ouro
Reparação dos fios e sensação de cabelo renovado
Detalhes: Baseado no L'Oréal Absolut Repair.
[imagem do tratamento](./src/lib/assets/hair/loreal-absolute.jpg)

* Ritual III -- Renascimento Artemis
Reparação intensa, maciez e brilho.
Detalhes: Baseado no Kérastase Keratinização Premiére.
[imagem do tratamento](./src/lib/assets/hair/kerastase-keratinizacao.jpg)

CTA:
- `Continuar`

---

### 2. O Enigma do Repouso

* Vídeo de fundo 1: [video](./src/lib/assets/sections/massage-background-2-final.mp4)

* Vídeo de fundo 2: [video](./src/lib/assets/sections/massage-background-final.mp4)

* Narrativa: "A coroa foi renovada, mas a jornada pela floresta densa exige mais do que apenas a mente clara. Os músculos que retesam o arco precisam de descanso. O corpo da caçadora clama por restauração antes de receber seu maior talismã."

* Charada:
"A corrida foi longa, o arco pesou na mão,
Até a mais forte guerreira precisa de restauração.
Não é poção mágica, nem encanto, nem chá,
Mas a arte ancestral que faz a tensão se apagar.
O que a deusa busca para o seu corpo curar?"

**Ela scrolla para baixo e temos 5 opções de escolha.**

* Imagem de fundo: [imagem](./src/lib/assets/sections/spa.jpeg)

* Opções:
1. O Néctar dos Deuses (ao clicar: "O néctar traz energia, mas não alivia o peso dos ombros. Tente novamente")
2. O Sono Profundo (ao clicar: "O sono acalma a mente, mas não dissolve as tensões do corpo. Tente novamente")
3. A Massagem (a resposta correta. Ao clicar: "O enigma do repouso foi cumprido. Você ganhou o direito da escolha!" -> tela transita para escolha de tratamento)
4. O Banho de Prata (ao clicar: "O banho purifica, mas não restaura a força muscular. Tente novamente")
5. A Poção de Cura (ao clicar: "A poção cura feridas, mas não alivia a tensão dos músculos. Tente novamente")

**Transição para escolha.**

* Vídeo de fundo: [video](./src/lib/assets/sections/massage-result-final.mp4)

* Escolhas:

#### Opção 1: O Ritual da Correnteza

##### A Escolha da Fluidez e do Movimento
"Como os rios que cortam as florestas de Ártemis, este ritual devolve a fluidez ao seu corpo. Através de movimentos amplos e alongamentos conscientes, a técnica Apuama dissolve a rigidez e devolve a leveza. Ideal se a caçadora sente o peso da jornada e deseja recuperar a sua mobilidade natural e energia vital."

#### Opção 2: O Ritual da Luz

##### A Escolha do Relaxamento Profundo e do Equilíbrio
"Como os raios de luar que penetram a copa das árvores, este ritual traz uma revitalização profunda. Usando o toque preciso, a drenagem e essências místicas, a técnica Signature alivia cada tensão muscular e acalma a mente. Ideal se a caçadora busca um santuário de paz absoluta para renovar suas energias por completo."

CTA: `Continuar`


---

### 3. **O enigma de Artemis**

* Imagem de fundo: [imagem](./src/lib/assets/sections/final-background.jpeg)

* Narrativa: "A sua determinação foi provada. As águas sagradas purificaram o seu ser e o toque de cura restaurou a sua força. A Senhora da Lua e da Caça agora a reconhece como uma de suas legítimas protegidas. A jornada virtual está concluída, mas o verdadeiro elo está apenas começando."

Ao terminar a digitação, o fundo muda para o video: [video](./src/lib/assets/sections/final-background-action-1.mp4)

* O Desafio Final (Coleta do Talismã):
"Não sou moeda nem pergaminho, mas valho mais que ouro.
Fui forjado na cor dos céus de meia-noite e carrego a energia da deusa.
Eu sou o Elo. Eu sou o Enigma. Eu sou Ártemis.
Toque-me para aceitar a proteção divina."
(Ao tocar na imagem do quartzo azul, ela é coletada e o video muda para: [video](./src/lib/assets/sections/final-background-action-2.mp4)).


Ao acabar o video, a tela fica totalmente preta e aparece a mensagem final:

* Mensagem Final:
"Dizem as lendas antigas que a Senhora dos Bosques não escolhe suas protegidas ao acaso. Aquelas que têm a força da natureza e o brilho da lua em si acabam sendo chamadas. Uma relíquia antiga foi forjada e agora está a caminho das suas mãos. A caçada começou."

* CTA: `Te amo mozão.`

---

## Stack

Svelte 5
Tailwind

## Arquitetura da página

Página única, vertical, full-screen, com transições entre etapas.

---

## Design direction

## Paleta
Base:
- `#0B1020` azul noite profundo
- `#11182E` azul petróleo escuro
- `#F3EBDD` champagne claro

Acentos:
- `#D4AF6D` dourado suave
- `#6FA8C9` quartzo azul / topázio frio
- `#9FD3E8` brilho celeste

## Sensação visual
- luxo silencioso
- céu noturno editorial
- brilho sutil
- contraste entre sombra azul e detalhes dourados

## Textura / efeitos
- blur glass leve
- gradientes muito suaves
- pequenas partículas / estrelas ao fundo
- linhas finas com glow contido

## Tipografia sugerida
Se você quiser manter só sistema:
- títulos com tracking amplo, uppercase suave e serifado elegante
- corpo sans minimalista

---

## Componentes shadcn-svelte sugeridos
Manter tudo simples.

### Essenciais
- `Button`
- `Card`
- `Input`
- `Select`

### Opcionais
- `Progress`
- `Separator`
- `Badge`
- `Dialog`

---

## Regras de UX
- mobile-first
- feedback imediato
- erros sempre gentis
- zero linguagem técnica

---

## Motion direction
- fade-in, scale com svelte/transition, translateY, opacity com tailwind
- brilho sutil no tap
- background animado nos CTAs

Nada agressivo.
Tudo fluido.
Editorial.
Contemporâneo.
Premium.

---

## Acessibilidade
- contraste bom no texto principal
- botões grandes
- foco visível
- labels e aria-label nos botões dos símbolos
- evitar depender só de cor para comunicar estado

---

## Escopo
- digitação animada nas frases

---