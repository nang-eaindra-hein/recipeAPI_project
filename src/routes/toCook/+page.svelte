<script lang="ts">
  import { onMount } from "svelte";
  import Cart from "$lib/components/Cart.svelte";

  let toCook = $state<any[]>([]);

  // Load from localStorage
  onMount(() => {
    const saved = localStorage.getItem("toCookMeals");
    toCook = saved ? JSON.parse(saved) : [];
  });

  // Remove a meal
  function removeFromCook(id: string) {
    toCook = toCook.filter((m) => m.idMeal !== id);
    localStorage.setItem("toCookMeals", JSON.stringify(toCook));
  }
</script>

<h2 class="text-2xl font-bold px-10 mt-10 text-pink-300">To Cook</h2>
<!--m shi-->
{#if toCook.length === 0}
  <p class="px-10 opacity-70 mt-4">No meals added yet.</p>
{:else}
  <!--shi-->
  <div class="grid gap-6 px-10 sm:grid-cols-2 lg:grid-cols-3 mt-6">
    {#each toCook as m}
      <div class="relative">
        <Cart
          image={m.strMealThumb}
          title={m.strMeal}
          intro={m.strInstructions}
          id={m.idMeal}
        />
        <button
          onclick={() => removeFromCook(m.idMeal)}
          class="absolute top-3 right-3 border-dotted border border-amber-200 rounded-full hover:bg-red-100"
        >
          <img src="/images/bin.png" alt="bin" class="w-15 h-15" />
        </button>
      </div>
    {/each}
  </div>
{/if}
