<script lang="ts">
  import { page } from "$app/stores";
  import axios from "axios";

  //meal & ingredients state
  let meal: any = $state(null);
  let ing: Array<{ name: string; measure: string }> = $state([]);

  //tocook and saved btn a twt
  function saveMeal(type: any) {
    //
    const key = type === "cook" ? "toCookMeals" : "savedMeals";
    //save in data
    const data = JSON.parse(localStorage.getItem(key) || "[]");
    //data htl ko meal htae
    if (!data.find((m: any) => m.idMeal === meal.idMeal)) {
      data.push(meal);
      //data jo str chg
      localStorage.setItem(key, JSON.stringify(data));
      //give message
      alert(`${type === "cook" ? "Added to 'To Cook'!" : "Added to 'Saved'!"}`);
    } else {
      alert("Already added!");
    }
  }

  // fetch full recipe by id
  $effect(() => {
    const idBox = $page.params.recipe; // id win twr "53013"
    if (!idBox) return;
    //get the api ---id
    (async () => {
      const res = await axios.get(
        `https://www.themealdb.com/api/json/v1/1/lookup.php?i=${idBox}`
      );
      //data twy ko meal htl htae
      meal = res.data.meals?.[0] ?? null;

      // build ingredient list(name,measure)
      const items: Array<{ name: string; measure: string }> = [];
      //data shi yin
      if (meal) {
        for (let i = 1; i <= 20; i++) {
          const name = (meal[`strIngredient${i}`] || "").trim();
          const measure = (meal[`strMeasure${i}`] || "").trim();
          //name = true -->items htl ko name ,measure htae
          if (name) items.push({ name, measure });
        }
      }
      //assign to ing
      ing = items;
    })();
  });
</script>

<!-- top bar -->
<div class="p-3 flex items-center gap-3">
  <a href="/" class="rounded-full border border-pink-200 hover:bg-red-100 p-2">
    <img src="/images/back.png" alt="back" class="w-6 h-6" />
  </a>
</div>

{#if !meal}
  <p class="px-6 py-10">no recipe found.</p>
{:else}
  <!-- Title -->
  <h1 class="text-4xl text-pink-300 font-bold px-6">{meal.strMeal}</h1>
  <p class="px-6 opacity-70 text-sm">
    area· {meal.strArea} / category· {meal.strCategory} / #tags· {meal.strTags}
  </p>

  <!-- main box-->
  <div class="px-6 mt-6 grid gap-6 lg:grid-cols-[1fr_320px]">
    <!-- Image + instructions -->
    <div
      class="rounded-3xl border-2 border-double border-amber-400 p-6 relative"
    >
      <div class="flex justify-center">
        <img
          src={meal.strMealThumb}
          alt={meal.strMeal}
          class="rounded-xl w-full max-w-md aspect-square object-cover"
        />
      </div>

      <div class="flex justify-center gap-2 mt-4">
        <!-- to cook btn -->
        <button
          class="px-3 py-1 rounded-full border cursor-pointer border-dotted border-t-amber-400 border-l-blue-300 border-b-green-300 border-r-violet-300"
          onclick={() => saveMeal("cook")}
        >
          <img src="/images/tocook.png" alt="tocook" class="w-20 h-20" />
          <div class="text-sm text-pink-400 text-center">To Cook</div></button
        >
        <!--saved btn-->
        <button
          class="px-3 py-1 rounded-full border cursor-pointer border-dotted border-t-amber-400 border-l-blue-300 border-b-green-300 border-r-violet-300"
          onclick={() => saveMeal("save")}
        >
          <img src="/images/saved.png" alt="saved" class="w-20 h-20" />
          <div class="text-sm text-pink-400 text-center">Saved</div></button
        >
      </div>

      <!--instructions -->
      <h2 class="mt-6 font-semibold text-2xl text-pink-300 text-center">
        Instructions
      </h2>
      <p class="opacity-80">
        {meal.strInstructions}
      </p>
    </div>

    <!-- Ingredients board-->
    <aside
      class="rounded-3xl border-2 text-center border-amber-300 border-double p-6"
    >
      <h3 class="font-semibold mb-3 text-pink-300">Ingredients</h3>

      <!-- ing box for each-->
      <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
        {#each ing as it}
          <div
            class="rounded-xl border border-dotted border-t-amber-400 border-l-blue-300 border-b-green-300 border-r-violet-300 p-3 text-center"
          >
            {#if it.name}
              <img
                src={`https://www.themealdb.com/images/ingredients/${encodeURIComponent(it.name)}-Small.png`}
                alt={it.name}
                class="mx-auto mb-2 h-16 w-16 object-contain"
              />
            {/if}

            <div class="text-sm font-medium">{it.name}</div>

            <div class="text-xs opacity-70 mt-1">{it.measure}</div>
          </div>
        {/each}
      </div>
    </aside>
  </div>

  <!-- utube preview  -->
  <div class="p-10">
    Watch Youtube video below!
    <!-- Source / video link-->
    {#if meal.strSource || meal.strYoutube}
      <div class="px-6 py-6">
        <div class="flex flex-wrap gap-3 items-center text-sm">
          {#if meal.strSource}
            <a class="underline" href={meal.strSource} target="_blank">Source</a
            >
          {/if}
          {#if meal.strYoutube}
            <a class="underline" href={meal.strYoutube} target="_blank"
              >YouTube</a
            >
          {/if}
        </div>
      </div>
    {/if}

    <iframe
      width="560"
      height="315"
      src={`https://www.youtube.com/embed/${meal.strYoutube?.split("v=")[1]}`}
      title="YouTube video player"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen
    >
    </iframe>
  </div>
{/if}
