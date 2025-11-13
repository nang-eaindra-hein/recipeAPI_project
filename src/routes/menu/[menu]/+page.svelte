<script lang="ts">
  import axios from "axios";
  import { page } from "$app/stores";
  import Cart from "$lib/components/Cart.svelte";

  let view = $state<any[]>([]);

  let pathMenu = $state(""); // /menu/[menu]
  let search = $state(""); // ?search=
  let letter = $state(""); // ?letter=
  let area = $state(""); // ?area=
  let category = $state(""); // ?category=

  // read everything whenever the URL changes
  $effect(() => {
    //filter ka store everything behind ?
    const filter = $page.url.searchParams;

    //look for (QUERY VALUES).... if nth ""
    const searchQ = (filter.get("search") || "").trim();
    const letterQ = (filter.get("letter") || "").trim().toUpperCase();
    const areaQ = (filter.get("area") || "").trim();
    const catQ = (filter.get("category") || "").trim();

    //!! = true or false
    const hasFilter = !!(letterQ || areaQ || catQ);

    // MEAL NAME
    const pathMenu = $page.params.menu ?? "";

    // filter shi yin search u ko
    //m shi yin search ko u or meal name nk meal name != 'all' then decode to text
    //otherwise ''
    search = hasFilter
      ? searchQ
      : searchQ ||
        (pathMenu && pathMenu !== "all" ? decodeURIComponent(pathMenu) : "");

    //query values into reactive states
    letter = letterQ;
    area = areaQ;
    category = catQ;
  });

  // fetch depending on what we have
  $effect(() => {
    (async () => {
      //SEARCH present -> fetch by name, then filter locally
      if (search) {
        const res = await axios.get(
          `https://www.themealdb.com/api/json/v1/1/search.php?s=${encodeURIComponent(search)}`
        );
        let out = res.data.meals ?? [];

        if (letter)
          out = out.filter((meal: any) =>
            (meal.strMeal || "").toUpperCase().startsWith(letter)
          );
        if (area)
          out = out.filter((meal: any) => (meal.strArea || "") === area);
        if (category)
          out = out.filter(
            (meal: any) => (meal.strCategory || "") === category
          );
        //assign final value to view
        view = out;
        return;
      }

      //if NO SEARCH -> call one endpoint based on filters
      if (letter) {
        const res = await axios.get(
          `https://www.themealdb.com/api/json/v1/1/search.php?f=${letter}`
        );
        view = res.data.meals ?? [];
        return;
      }
      if (area) {
        const res = await axios.get(
          `https://www.themealdb.com/api/json/v1/1/filter.php?a=${encodeURIComponent(area)}`
        );
        view = res.data.meals ?? [];
        return;
      }
      if (category) {
        const res = await axios.get(
          `https://www.themealdb.com/api/json/v1/1/filter.php?c=${encodeURIComponent(category)}`
        );
        view = res.data.meals ?? [];
        return;
      }

      // if nothing selected view = empty arr
      view = [];
    })();
  });
</script>

<!--whole screen-->

<!-- back -->
<div
  class="p-2 m-10 rounded-full border-pink-200 hover:bg-red-100 border w-fit h-fit"
>
  <a href="/">
    <img src="/images/back.png" alt="back" class="w-10 h-10" />
  </a>
</div>
<!--result text-->
<h2 class="text-xl font-bold px-10 py-2">
  {#if search}
    Results for: “{search}”
  {:else if pathMenu !== "all"}
    Results for: “{pathMenu}”
  {:else}
    Results for:
  {/if}
</h2>
<!--cook icon-->
<img
  src="/images/emoji1.png"
  alt="emoji1"
  class="absolute right-0 top-30 md:w-120 h-60"
/>

<!--filter text result-->
{#if letter || area || category}
  <p class="px-10 opacity-70 text-sm">
    {#if letter}Letter={letter}
    {/if}
    {#if area}Area={area}
    {/if}
    {#if category}Category={category}{/if}
  </p>
{/if}
<!--result ===0 m shi-->
{#if view.length === 0}
  <p class="px-10">No meals found</p>
{:else}
  <!--shi yin pya-->
  <div class="md:grid-cols-2 lg:grid-cols-3 md:grid">
    {#each view as meal}
      <Cart
        image={meal.strMealThumb}
        title={meal.strMeal}
        intro={meal.strInstructions || ""}
        id={meal.idMeal}
      />
    {/each}
  </div>
{/if}
