<script lang="ts">
  import { goto } from "$app/navigation";
  import { page } from "$app/stores";
  import axios from "axios";

  //search bind
  let { search = $bindable() } = $props();

  //filter options state
  let filterOpen = $state(false);
  let Country = $state("");
  let Letter = $state("");
  let Cate = $state("");

  //create spaces for alpha 26 lone
  const letters = Array.from(
    { length: 26 },
    (_, i) => String.fromCharCode(65 + i) //ASCII --->A-65 till 90-Z
  );

  //create arr for ALL/Area
  let countries = $state([]);
  let categories = $state([]);

  //get api ,area & all
  $effect(() => {
    (async () => {
      const [area, all] = await Promise.all([
        axios.get("https://www.themealdb.com/api/json/v1/1/list.php?a=list"),
        axios.get("https://www.themealdb.com/api/json/v1/1/list.php?c=list"),
      ]);
      //x:{strArea:....} z:{strCategory:...}
      //data = axios py tk json res htl mr data ko u
      countries = (area.data.meals ?? []).map(
        (country: any) => country.strArea
      );
      categories = (all.data.meals ?? []).map(
        (category: any) => category.strCategory
      );
    })();
  });

  //apply click
  function applyFilter() {
    //Find meal name from the current page,or in search input,or ‘browse’ if nth"
    //filter box
    const filterBox =
      ($page.params.menu ?? "").trim() || search.trim() || "browse";

    //after ? ka hr twy u
    const filter = new URLSearchParams($page.url.searchParams);

    //if input -->add to url filter ,if not remove
    if (Letter) filter.set("letter", Letter.toUpperCase());
    else filter.delete("letter");
    if (Country) filter.set("area", Country);
    else filter.delete("area");
    if (Cate) filter.set("category", Cate);
    else filter.delete("category");

    //str chg
    const filterStr = filter.toString();

    //goto
    const goTo = `/menu/${encodeURIComponent(filterBox)}${filterStr ? "?" + filterStr : ""}`;
    //store (infront ? =search)+(behind ? = filter)
    const current = $page.url.pathname + $page.url.search;
    //store tk hr ka goto nk m thu yin goto twr
    if (goTo !== current) goto(goTo);
    filterOpen = false;
  }
  //reset btn
  function clearFilters() {
    Country = Letter = Cate = "";
  }
</script>

<!-- Open filter button -->
<button
  type="button"
  class="  border-2 border-amber-400 border-double rounded-full px-5 py-2 h-fit mt-20 xl:mt-0 hover:bg-red-100"
  onclick={() => (filterOpen = true)}
>
  filter
</button>

{#if filterOpen}
  <!-- Modal -->
  <div
    class="bg-red-50 fixed inset-x-0 top-80 mx-auto w-full max-w-3xl z-50 rounded-xl shadow p-6"
  >
    <div class="flex gap-4 items-center">
      <!--FILTER 1-->
      <label class="text-sm">
        <span class="mr-2">Country</span>
        <select
          bind:value={Country}
          class="border rounded px-3 py-2 hover:bg-red-100"
        >
          <option value="">All</option>
          <!--data htl ka all-->
          {#each countries as area}
            <option value={area}>
              {area}
            </option>
          {/each}
        </select>
      </label>
      <!--FILTER 2-->
      <label class="text-sm">
        <span class="mr-2">First Letter</span>
        <select
          bind:value={Letter}
          class="border rounded px-3 py-2 hover:bg-red-100"
        >
          <option value="">Any</option>
          <!--aplha 26 lone -->
          {#each letters as letter}
            <option value={letter}>
              {letter}
            </option>
          {/each}
        </select>
      </label>

      <!--FILTER 3-->
      <label class="text-sm">
        <span class="mr-2">Category</span>
        <select
          bind:value={Cate}
          class="border rounded px-3 py-2 hover:bg-red-100"
        >
          <option value="">All</option>
          <!--data htl ka cat-->
          {#each categories as category}
            <option value={category}>
              {category}
            </option>
          {/each}
        </select>
      </label>

      <!--apply btn-->
      <button
        type="button"
        class="ml-auto rounded-full border px-4 py-2 hover:bg-red-100"
        onclick={applyFilter}
      >
        Apply
      </button>

      <!--reset btn-->
      <button
        type="button"
        class="rounded-full border px-4 py-2 hover:bg-red-100"
        onclick={clearFilters}
      >
        Reset
      </button>

      <!--close btn-->
      <button
        type="button"
        class="rounded-full border px-4 py-2 hover:bg-red-100"
        onclick={() => (filterOpen = false)}
      >
        Close
      </button>
    </div>
  </div>
{/if}
