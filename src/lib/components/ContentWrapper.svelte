<script lang="ts">
  let { children, includeTransition = true } = $props();
</script>

{#if includeTransition}
  <div class="main-content-transition"></div>
{/if}
<div class="main-content-wrap">
  {@render children()}
</div>
