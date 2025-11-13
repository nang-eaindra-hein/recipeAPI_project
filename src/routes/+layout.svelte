<script lang="ts">
  import "../app.css";
  import Nav from "$lib/components/Nav.svelte";
  import Foot from "$lib/components/Foot.svelte";

  let { children } = $props();
</script>

<Nav />

{@render children()}
<Foot />
