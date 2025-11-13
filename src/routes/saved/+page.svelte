<script lang="ts">
  import { onMount } from "svelte";
  import Cart from "$lib/components/Cart.svelte";

  let saved = $state<any[]>([]);

  onMount(() => {
    const data = localStorage.getItem("savedMeals");
    saved = data ? JSON.parse(data) : [];
  });

  function removeSaved(id: string) {
    saved = saved.filter((m) => m.idMeal !== id);
    localStorage.setItem("savedMeals", JSON.stringify(saved));
  }
</script>

<h2 class="text-2xl font-bold px-10 mt-10 text-pink-300">Saved Meals</h2>

{#if saved.length === 0}
  <p class="px-10 opacity-70 mt-4">No saved meals yet.</p>
{:else}
  <div class="grid gap-6 px-10 sm:grid-cols-2 lg:grid-cols-3 mt-6">
    {#each saved as m}
      <div class="relative">
        <Cart
          image={m.strMealThumb}
          title={m.strMeal}
          intro={m.strInstructions}
          id={m.idMeal}
        />
        <button
          onclick={() => removeSaved(m.idMeal)}
          class="absolute top-3 right-3 rounded-full border border-dotted border-amber-200 hover:bg-red-100"
        >
          <img src="/images/bin.png" alt="bin" class="w-15 h-15" />
        </button>
      </div>
    {/each}
  </div>
{/if}
