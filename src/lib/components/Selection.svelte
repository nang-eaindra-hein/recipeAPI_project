<script lang="ts">
  import axios from "axios";
  import Cart from "./Cart.svelte";

  let image = $state("");
  let title = $state("");
  let intro = $state("");
  let id = $state("");
  let href = $state<string | undefined>(undefined);

  // endpoints
  const RANDOM_URL = "https://www.themealdb.com/api/json/v1/1/random.php";
  const All_URL = "https://www.themealdb.com/api/json/v1/1/categories.php";
  const BREAKFAST_URL =
    "https://www.themealdb.com/api/json/v1/1/filter.php?c=Breakfast";

  // box 1 — Random Meal

  async function loadRandom() {
    const res = await axios.get(RANDOM_URL);
    const m = res.data.meals?.[0];

    image = m.strMealThumb;
    title = m.strMeal;
    intro = m.strInstructions;
    id = m.idMeal;
    href = undefined;
  }

  // box 2 — First Category

  async function loadFirstCategory() {
    const res = await axios.get(All_URL);
    const c = res.data.categories;
    const random = c[Math.floor(Math.random() * c.length)];

    image = random.strCategoryThumb;
    title = random.strCategory;
    intro = random.strCategoryDescription;
    id = "";
    href = `/menu/all?category=${encodeURIComponent(random.strCategory)}`;
  }

  // box 3 — Breakfast (first meal, with details)

  async function loadBreakfastFirstMeal() {
    const list = await axios.get(BREAKFAST_URL);
    const m = list.data.meals;
    const random = m[Math.floor(Math.random() * m.length)];

    image = random.strMealThumb;
    title = random.strMeal;
    intro = "Breakfast Meal";
    id = random.idMeal;
    href = undefined;
  }
</script>

<Cart {image} {title} {intro} {id} {href} />

<!-- action bar -->
<div class="w-full h-fit">
  <div
    class="sm:px-20 flex gap-2 justify-between px-2 py-2 m-5 border-2 border-dotted border-pink-200 rounded-full"
  >
    <button
      onclick={loadRandom}
      class="sm:px-3 border border-dotted rounded-full py-5 px-4 cursor-pointer border-pink-200 hover:bg-red-100"
      >Random Meal</button
    >
    <button
      onclick={loadFirstCategory}
      class="border border-dotted rounded-full py-5 px-4 cursor-pointer border-pink-200 hover:bg-red-100"
      >All Meal</button
    >
    <button
      onclick={loadBreakfastFirstMeal}
      class="border border-dotted rounded-full py-5 px-4 cursor-pointer border-pink-200 hover:bg-red-100"
      >Breakfast</button
    >
  </div>
</div>
