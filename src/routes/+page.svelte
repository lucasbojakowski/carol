<script lang="ts">
  import { toast } from 'svelte-sonner';
  import { fade, slide } from 'svelte/transition';
  
  import TypewriterText from '$lib/components/TypewriterText.svelte';
  import BackgroundMedia from '$lib/components/BackgroundMedia.svelte';
  import { Button } from '$lib/components/ui/button';
  import { Card, CardContent } from '$lib/components/ui/card';

  // State
  let step = $state(0);
  
  // Media imports
  import intro1Img from '$lib/assets/sections/intro-1.jpeg';
  import introActionVid from '$lib/assets/sections/intro-action.mp4';
  
  import hairBgFinal from '$lib/assets/sections/hair-background-final.mp4';
  import hairResultImg from '$lib/assets/sections/hair-result.jpeg';
  import kerastaseNutriImg from '$lib/assets/hair/kerastase-nutriboost.jpg';
  import lorealAbsImg from '$lib/assets/hair/loreal-absolute.jpg';
  import kerastaseKeratImg from '$lib/assets/hair/kerastase-keratinizacao.jpg';

  import massageBgFinal from '$lib/assets/sections/massage-background-final.mp4';
  import massageResultFinal from '$lib/assets/sections/massage-result-final.mp4';

  import finalBgImg from '$lib/assets/sections/final-background.jpeg';
  import finalBgAct1 from '$lib/assets/sections/final-background-action-1.mp4';
  import finalBgAct2 from '$lib/assets/sections/final-background-action-2.mp4';

  // STEP 0
  let introNarrativeDone = $state(false);
  let showIntroAction = $state(false);

  function playIntroAction() {
    showIntroAction = true;
  }
  function finishIntroAction() {
    step = 1;
  }

  // STEP 1
  let hairNarrativeDone = $state(false);
  let hairEnigmaSolved = $state(false);
  let hairSuccessMessageDone = $state(false);
  let selectedHairTreatment = $state<number | null>(null);

  function checkHair(opt: number) {
    if (opt === 3) {
      hairEnigmaSolved = true;
    } else if (opt === 1) toast("A caçadora ainda não precisa de suas armas. O preparo vem antes da ação. Tente novamente");
    else if (opt === 2) toast("O vento conduz o manto, mas não é ele que emoldura a verdadeira essência. Tente novamente");
    else if (opt === 4) toast("O espírito já é forte, mas o ritual exige algo mais tangível. Tente novamente");
    else if (opt === 5) toast("Você está tentando adivinhar o futuro... mas não tente apressar o destino. Tente novamente");
  }

  // STEP 2
  let massageNarrativeDone = $state(false);
  let massageEnigmaSolved = $state(false);
  let massageSuccessMessageDone = $state(false);
  let selectedMassageTreatment = $state<number | null>(null);

  function checkMassage(opt: number) {
    if (opt === 3) {
      massageEnigmaSolved = true;
    } else if (opt === 1) toast("O néctar traz energia, mas não alivia o peso dos ombros. Tente novamente");
    else if (opt === 2) toast("O sono acalma a mente, mas não dissolve as tensões do corpo. Tente novamente");
    else if (opt === 4) toast("O banho purifica, mas não restaura a força muscular. Tente novamente");
    else if (opt === 5) toast("A poção cura feridas, mas não alivia a tensão dos músculos. Tente novamente");
  }

  // STEP 3
  let finalNarrativeDone = $state(false);
  let showFinalAct1 = $state(false);
  let finalAct1Done = $state(false);
  let talismanCollected = $state(false);
  let finalAct2Done = $state(false);
</script>

<svelte:head>
  <title>Código Artemis</title>
</svelte:head>

<main class="relative w-full min-h-[100dvh] text-artemis-light font-sans overflow-x-hidden selection:bg-artemis-gold/30 selection:text-artemis-base">

  {#if step === 0}
    <!-- STEP 0: INTRO -->
    {#if !showIntroAction}
      <BackgroundMedia src={intro1Img} type="image" overlayClass="bg-artemis-base/60" />
      <div class="relative z-10 flex flex-col items-center justify-center min-h-[100dvh] p-6 text-center space-y-8" in:fade>
        <div class="space-y-6 font-serif text-xl md:text-2xl tracking-wide max-w-xl mx-auto text-artemis-light/90">
          <TypewriterText text="Existe um presente esperando por você." speed={50} />
          <TypewriterText text="Mas ele não aparece de uma vez." speed={50} delay={2500} />
          <TypewriterText text="Primeiro, você precisa atravessar o Código Artemis." speed={50} delay={4500} onComplete={() => introNarrativeDone = true}/>
        </div>
        {#if introNarrativeDone}
          <div in:fade={{duration: 1000}}>
            <Button variant="outline" class="mt-12 border-artemis-gold/50 text-artemis-gold hover:bg-artemis-gold/10 hover:text-artemis-gold bg-transparent px-10 py-6 rounded-none tracking-widest uppercase transition-all hover:scale-105" onclick={playIntroAction}>
              Abrir a carta
            </Button>
          </div>
        {/if}
      </div>
    {:else}
      <BackgroundMedia src={introActionVid} type="video" overlayClass="bg-black/10" onEnded={finishIntroAction} />
    {/if}

  {:else if step === 1}
    <!-- STEP 1: ENIGMA ÁGUAS -->
    {#if !hairEnigmaSolved}
      <BackgroundMedia src={hairBgFinal} type="video" overlayClass="bg-artemis-base/70 backdrop-blur-[2px]" />
      <div class="relative z-10 p-6 min-h-[100dvh] max-w-lg mx-auto pb-32 flex flex-col items-center justify-center" in:fade>
        <h1 class="font-serif text-3xl text-artemis-gold text-center mb-10 tracking-widest">I. O Enigma das Águas</h1>
        <div class="font-serif text-lg leading-relaxed mb-10 text-center text-artemis-light/90">
          <TypewriterText 
            text="Para caminhar sob a luz da lua e desvendar o Enigma de Ártemis, a caçadora deve primeiro passar pelo ritual de renovação nas águas sagradas." 
            speed={40} 
            onComplete={() => hairNarrativeDone = true} 
          />
        </div>
        
        {#if hairNarrativeDone}
          <div in:fade={{duration: 1000}} class="w-full space-y-8">
            <div class="p-6 border border-artemis-blue/30 bg-artemis-dark/40 backdrop-blur-sm italic text-center text-artemis-blue/90 font-sans tracking-wide leading-relaxed shadow-lg">
              "A deusa da lua não usa coroa de prata,<br/>
              Mas uma moldura que o vento conduz.<br/>
              O seu primeiro prêmio não se guarda na caixa,<br/>
              É um tempo de escolha, pra trazer nova luz.<br/>
              O que deve ser renovado antes da caçada final?"
            </div>

            <div class="grid gap-3">
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkHair(1)}>O Arco</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkHair(2)}>O Manto</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkHair(3)}>O Cabelo</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkHair(4)}>O Espírito</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkHair(5)}>A Joia</Button>
            </div>
          </div>
        {/if}
      </div>
    {:else}
      <!-- ESCOLHA DO CABELO -->
      <BackgroundMedia src={hairResultImg} type="image" overlayClass="bg-artemis-base/85" />
      <div class="relative z-10 p-6 min-h-[100dvh] max-w-3xl mx-auto flex flex-col items-center justify-center py-16" in:fade>
        {#if !hairSuccessMessageDone}
          <div class="font-serif text-2xl text-artemis-gold text-center mb-8 max-w-lg leading-relaxed">
            <TypewriterText text="O enigma das águas sagradas foi cumprido. Você ganhou o direito da escolha!" onComplete={() => setTimeout(() => hairSuccessMessageDone = true, 1500)} />
          </div>
        {:else}
          <div in:fade class="w-full space-y-6">
            <h2 class="font-serif text-3xl text-center text-artemis-light mb-10 tracking-wider">Escolha seu Ritual</h2>
            
            <Card class={`bg-artemis-dark/60 border-artemis-light/10 text-artemis-light overflow-hidden transition-all ${selectedHairTreatment === 1 ? 'ring-2 ring-artemis-gold border-artemis-gold/50 shadow-[0_0_20px_rgba(212,175,109,0.2)]' : 'hover:border-artemis-light/30 hover:bg-artemis-base/40'}`}>
              <CardContent class="p-0 flex flex-col sm:flex-row cursor-pointer" onclick={() => selectedHairTreatment = 1}>
                <img src={kerastaseNutriImg} alt="Véu de Seda" class="w-full sm:w-48 h-48 sm:h-auto object-cover opacity-80" />
                <div class="p-6 flex flex-col justify-center">
                  <h3 class="font-serif text-xl text-artemis-gold mb-2">Ritual I — Véu de Seda</h3>
                  <p class="text-sm text-artemis-light/70 mb-3 font-sans">Nutrição profunda, maciez e brilho.</p>
                  <p class="text-[10px] text-artemis-blue/60 uppercase tracking-widest font-sans font-semibold">Kérastase Nutriboost</p>
                </div>
              </CardContent>
            </Card>

            <Card class={`bg-artemis-dark/60 border-artemis-light/10 text-artemis-light overflow-hidden transition-all ${selectedHairTreatment === 2 ? 'ring-2 ring-artemis-gold border-artemis-gold/50 shadow-[0_0_20px_rgba(212,175,109,0.2)]' : 'hover:border-artemis-light/30 hover:bg-artemis-base/40'}`}>
              <CardContent class="p-0 flex flex-col sm:flex-row cursor-pointer" onclick={() => selectedHairTreatment = 2}>
                <img src={lorealAbsImg} alt="Fio de Ouro" class="w-full sm:w-48 h-48 sm:h-auto object-cover opacity-80" />
                <div class="p-6 flex flex-col justify-center">
                  <h3 class="font-serif text-xl text-artemis-gold mb-2">Ritual II — Fio de Ouro</h3>
                  <p class="text-sm text-artemis-light/70 mb-3 font-sans">Reparação dos fios e sensação de cabelo renovado.</p>
                  <p class="text-[10px] text-artemis-blue/60 uppercase tracking-widest font-sans font-semibold">L'Oréal Absolut Repair</p>
                </div>
              </CardContent>
            </Card>

            <Card class={`bg-artemis-dark/60 border-artemis-light/10 text-artemis-light overflow-hidden transition-all ${selectedHairTreatment === 3 ? 'ring-2 ring-artemis-gold border-artemis-gold/50 shadow-[0_0_20px_rgba(212,175,109,0.2)]' : 'hover:border-artemis-light/30 hover:bg-artemis-base/40'}`}>
              <CardContent class="p-0 flex flex-col sm:flex-row cursor-pointer" onclick={() => selectedHairTreatment = 3}>
                <img src={kerastaseKeratImg} alt="Renascimento Artemis" class="w-full sm:w-48 h-48 sm:h-auto object-cover opacity-80" />
                <div class="p-6 flex flex-col justify-center">
                  <h3 class="font-serif text-xl text-artemis-gold mb-2">Ritual III — Renascimento Artemis</h3>
                  <p class="text-sm text-artemis-light/70 mb-3 font-sans">Reparação intensa, maciez e brilho.</p>
                  <p class="text-[10px] text-artemis-blue/60 uppercase tracking-widest font-sans font-semibold">Kérastase Première</p>
                </div>
              </CardContent>
            </Card>

            {#if selectedHairTreatment !== null}
              <div class="flex justify-center mt-12" in:slide>
                 <Button class="bg-artemis-gold text-artemis-base hover:bg-artemis-gold/80 hover:scale-105 transition-transform px-12 py-6 text-sm font-semibold tracking-widest uppercase rounded-none" onclick={() => step = 2}>Continuar</Button>
              </div>
            {/if}
          </div>
        {/if}
      </div>
    {/if}

  {:else if step === 2}
    <!-- STEP 2: ENIGMA DO REPOUSO -->
    {#if !massageEnigmaSolved}
      <BackgroundMedia src={massageBgFinal} type="video" overlayClass="bg-artemis-base/75 backdrop-blur-[2px]" />
      <div class="relative z-10 p-6 min-h-[100dvh] max-w-lg mx-auto pb-32 flex flex-col justify-center items-center" in:fade>
        <h1 class="font-serif text-3xl text-artemis-gold text-center mb-10 tracking-widest mt-4">II. O Enigma do Repouso</h1>
        <div class="font-serif text-lg leading-relaxed mb-10 text-center text-artemis-light/90">
          <TypewriterText 
            text="A coroa foi renovada, mas a jornada pela floresta densa exige mais do que apenas a mente clara. Os músculos que retesam o arco precisam de descanso. O corpo da caçadora clama por restauração antes de receber seu maior talismã." 
            speed={40} 
            onComplete={() => massageNarrativeDone = true} 
          />
        </div>

        {#if massageNarrativeDone}
          <div in:fade={{duration: 1000}} class="w-full space-y-8">
            <div class="p-6 border border-artemis-blue/30 bg-artemis-dark/40 backdrop-blur-sm italic text-center text-artemis-blue/90 font-sans tracking-wide leading-relaxed shadow-lg">
              "A corrida foi longa, o arco pesou na mão,<br/>
              Até a mais forte guerreira precisa de restauração.<br/>
              Não é poção mágica, nem encanto, nem chá,<br/>
              Mas a arte ancestral que faz a tensão se apagar.<br/>
              O que a deusa busca para o seu corpo curar?"
            </div>

            <div class="grid gap-3">
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkMassage(1)}>O Néctar dos Deuses</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkMassage(2)}>O Sono Profundo</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkMassage(3)}>A Massagem</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkMassage(4)}>O Banho de Prata</Button>
              <Button variant="outline" class="w-full text-lg py-7 bg-artemis-base/50 border-artemis-light/10 text-artemis-light/80 hover:bg-artemis-blue/20 hover:text-white hover:border-artemis-blue/50 transition-all font-serif" onclick={() => checkMassage(5)}>A Poção de Cura</Button>
            </div>
          </div>
        {/if}
      </div>
    {:else}
      <!-- ESCOLHA DA MASSAGEM -->
      <BackgroundMedia src={massageResultFinal} type="video" overlayClass="bg-artemis-base/80" />
      <div class="relative z-10 p-6 min-h-[100dvh] max-w-3xl mx-auto flex flex-col items-center justify-center py-16" in:fade>
        {#if !massageSuccessMessageDone}
          <div class="font-serif text-2xl text-artemis-gold text-center mb-8 max-w-lg leading-relaxed">
            <TypewriterText text="O enigma do repouso foi cumprido. Você ganhou o direito da escolha!" onComplete={() => setTimeout(() => massageSuccessMessageDone = true, 1500)} />
          </div>
        {:else}
          <div in:fade class="w-full space-y-8">
            <h2 class="font-serif text-3xl text-center text-artemis-light mb-10 tracking-wider">Escolha seu Repouso</h2>
            
            <Card class={`bg-artemis-dark/60 border-artemis-light/10 text-artemis-light overflow-hidden transition-all ${selectedMassageTreatment === 1 ? 'ring-2 ring-artemis-gold border-artemis-gold/50 shadow-[0_0_20px_rgba(212,175,109,0.2)]' : 'hover:border-artemis-light/30 hover:bg-artemis-base/40'}`}>
              <CardContent class="p-8 cursor-pointer" onclick={() => selectedMassageTreatment = 1}>
                <h3 class="font-serif text-2xl text-artemis-gold mb-2">O Ritual da Correnteza</h3>
                <p class="text-xs text-artemis-blue/80 font-bold uppercase tracking-widest mb-4">A Escolha da Fluidez e do Movimento</p>
                <p class="text-sm text-artemis-light/80 leading-relaxed font-sans italic">"Como os rios que cortam as florestas de Ártemis, este ritual devolve a fluidez ao seu corpo. Através de movimentos amplos e alongamentos conscientes, a técnica Apuama dissolve a rigidez e devolve a leveza. Ideal se a caçadora sente o peso da jornada e deseja recuperar a sua mobilidade natural e energia vital."</p>
              </CardContent>
            </Card>

            <Card class={`bg-artemis-dark/60 border-artemis-light/10 text-artemis-light overflow-hidden transition-all ${selectedMassageTreatment === 2 ? 'ring-2 ring-artemis-gold border-artemis-gold/50 shadow-[0_0_20px_rgba(212,175,109,0.2)]' : 'hover:border-artemis-light/30 hover:bg-artemis-base/40'}`}>
              <CardContent class="p-8 cursor-pointer" onclick={() => selectedMassageTreatment = 2}>
                <h3 class="font-serif text-2xl text-artemis-gold mb-2">O Ritual da Luz</h3>
                <p class="text-xs text-artemis-blue/80 font-bold uppercase tracking-widest mb-4">Relaxamento Profundo e Equilíbrio</p>
                <p class="text-sm text-artemis-light/80 leading-relaxed font-sans italic">"Como os raios de luar que penetram a copa das árvores, este ritual traz uma revitalização profunda. Usando o toque preciso, a drenagem e essências místicas, a técnica Signature alivia cada tensão muscular e acalma a mente. Ideal se a caçadora busca um santuário de paz absoluta para renovar suas energias por completo."</p>
              </CardContent>
            </Card>

            {#if selectedMassageTreatment !== null}
              <div class="flex justify-center mt-12" in:slide>
                 <Button class="bg-artemis-gold text-artemis-base hover:bg-artemis-gold/80 hover:scale-105 transition-transform px-12 py-6 text-sm tracking-widest font-semibold uppercase rounded-none" onclick={() => step = 3}>Continuar</Button>
              </div>
            {/if}
          </div>
        {/if}
      </div>
    {/if}

  {:else if step === 3}
    <!-- STEP 3: FINAL -->
    <BackgroundMedia src={finalBgImg} type="image" overlayClass="bg-black/85" />
    <div class="relative z-10 min-h-[100dvh] flex flex-col justify-center items-center p-6 text-center max-w-2xl mx-auto" in:fade>
      {#if !showFinalAct1}
        <div class="font-serif text-xl md:text-2xl text-artemis-light/95 leading-relaxed mb-8">
          <TypewriterText 
            text="A sua determinação foi provada. As águas sagradas purificaram o seu ser e o toque de cura restaurou a sua força. A Senhora da Lua e da Caça agora a reconhece como uma de suas legítimas protegidas. A jornada virtual está concluída, mas o verdadeiro elo está apenas começando." 
            speed={40} 
            onComplete={() => setTimeout(() => showFinalAct1 = true, 3000)} 
          />
        </div>
      {:else if !finalAct1Done}
        <!-- Mostra video 1 -->
        <BackgroundMedia src={finalBgAct1} type="video" overlayClass="bg-black/10" onEnded={() => finalAct1Done = true} />
      {:else if !talismanCollected}
        <BackgroundMedia src={finalBgImg} type="image" overlayClass="bg-black/70" />
        <div in:fade class="space-y-16 w-full flex flex-col items-center">
          <div class="text-artemis-blue/90 font-serif text-xl tracking-wide max-w-lg mx-auto leading-relaxed shadow-sm">
            <TypewriterText speed={40} text={`"Não sou moeda nem pergaminho, mas valho mais que ouro. Fui forjado na cor dos céus de meia-noite e carrego a energia da deusa. Eu sou o Elo. Eu sou o Enigma. Eu sou Ártemis. Toque-me para aceitar a proteção divina."`} />
          </div>
          <!-- O Quartzo Azul (Talisman) -->
          <div class="relative inline-block mt-12 cursor-pointer" onclick={() => talismanCollected = true}>
             <button class="w-56 h-56 rounded-full bg-artemis-blue/5 border border-artemis-glow/40 shadow-[0_0_60px_rgba(159,211,232,0.6)] hover:shadow-[0_0_100px_rgba(159,211,232,0.9)] hover:scale-105 transition-all duration-700 animate-pulse flex items-center justify-center outline-none group backdrop-blur-[2px]">
                 <span class="text-sm font-sans uppercase tracking-[0.2em] text-artemis-glow/80 group-hover:text-artemis-glow transition-colors">Aceitar Relíquia</span>
             </button>
          </div>
        </div>
      {:else if !finalAct2Done}
        <!-- Video 2 -->
        <BackgroundMedia src={finalBgAct2} type="video" overlayClass="bg-black/10" onEnded={() => finalAct2Done = true} />
      {:else}
        <!-- TELA PRETA FINAL -->
        <div class="fixed inset-0 bg-artemis-base z-50 flex flex-col justify-center items-center p-8 text-center" in:fade={{duration: 2500}}>
           <div class="font-serif text-xl md:text-2xl text-artemis-light/90 max-w-lg leading-relaxed mb-24">
             <TypewriterText text="Dizem as lendas antigas que a Senhora dos Bosques não escolhe suas protegidas ao acaso. Aquelas que têm a força da natureza e o brilho da lua em si acabam sendo chamadas. Uma relíquia antiga foi forjada e agora está a caminho das suas mãos. A caçada começou." speed={50} onComplete={() => finalNarrativeDone = true}/>
           </div>
           {#if finalNarrativeDone}
             <div in:fade={{duration: 2000}}>
                <Button variant="outline" class="border-artemis-gold/40 text-artemis-gold hover:bg-artemis-gold/10 hover:text-artemis-gold hover:border-artemis-gold/80 bg-transparent px-12 py-8 rounded-none tracking-widest font-semibold uppercase text-sm transition-all hover:scale-105 duration-500 shadow-[0_0_30px_rgba(212,175,109,0.1)]">
                  Te amo mozão.
                </Button>
             </div>
           {/if}
        </div>
      {/if}
    </div>
  {/if}
</main>
