<script>
  import Filter from "$lib/components/Filter.svelte";
  import Search from "$lib/components/Search.svelte";
  import Welcome from "$lib/components/Welcome.svelte";

  import Selection from "$lib/components/Selection.svelte";

  let search = $state("");
</script>

<Welcome />
<div class="flex">
  <Search bind:search />
  <Filter bind:search />
</div>

<Selection />
