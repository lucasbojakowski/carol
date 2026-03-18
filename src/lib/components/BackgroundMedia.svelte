<script lang="ts">
  import { fade } from 'svelte/transition';

  let { 
    src, 
    type = 'video', 
    overlayClass = 'bg-black/40', 
    class: className = '',
    onEnded
  } = $props<{
    src: string;
    type?: 'video' | 'image';
    overlayClass?: string;
    class?: string;
    onEnded?: () => void;
  }>();
</script>

<div class="fixed inset-0 w-full h-full -z-10 overflow-hidden {className}" in:fade={{ duration: 1200 }}>
  {#if type === 'video'}
    <video 
      src={src} 
      autoplay 
      muted 
      loop={!onEnded} 
      playsinline 
      onended={onEnded}
      class="absolute inset-0 w-full h-full object-cover pointer-events-none"
    ></video>
  {:else}
    <img 
      src={src} 
      alt="background" 
      class="absolute inset-0 w-full h-full object-cover pointer-events-none"
    />
  {/if}
  <div class="absolute inset-0 w-full h-full z-10 {overlayClass}"></div>
</div>
