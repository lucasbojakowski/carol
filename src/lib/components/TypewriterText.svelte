<script lang="ts">
  import { onMount, createEventDispatcher } from 'svelte';
  
  let { 
    text = '', 
    speed = 40, 
    delay = 0, 
    onComplete, 
    class: className = '' 
  } = $props<{
    text: string;
    speed?: number;
    delay?: number;
    onComplete?: () => void;
    class?: string;
  }>();

  let displayedText = $state('');
  let currentIndex = $state(0);
  let started = $state(false);

  onMount(() => {
    let timeoutId: ReturnType<typeof setTimeout>;
    
    const typeNextChar = () => {
      if (currentIndex < text.length) {
        displayedText += text[currentIndex];
        currentIndex++;
        timeoutId = setTimeout(typeNextChar, speed);
      } else {
        if (onComplete) onComplete();
      }
    };

    setTimeout(() => {
      started = true;
      typeNextChar();
    }, delay);

    return () => clearTimeout(timeoutId);
  });
</script>

<div class={className}>
  {displayedText}
  {#if started && displayedText.length < text.length}
    <span class="animate-pulse opacity-70">|</span>
  {/if}
</div>
