<script lang="ts">
  const validCharacters = "ertuoasdfhklzxcvbnERTYUIOPASDFGHJKLZXCVB123456890";
  let { text = "Hello World" } = $props();
  // svelte-ignore state_referenced_locally
  let currentText = $state(text);
  const wackifyText = () => {
    const count = 4;
    let loopCount = 0;
    let interval = setInterval(() => {
      loopCount++;
      let str = "";
      for (let i = 0; i < currentText.length; i++) {
        str +=
          validCharacters[Math.floor(Math.random() * validCharacters.length)];
      }

      currentText = str;

      if (loopCount > count) {
        currentText = text;
        clearInterval(interval);
      }
    }, 50);
  };
</script>

<h1 onmouseenter={wackifyText}>
  <span class="visually-hidden">{text}</span>
  <span aria-hidden="true">{currentText}</span>
</h1>
