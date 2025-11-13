<script lang="ts">
  import { goto } from "$app/navigation";
  import { page } from "$app/stores";
  import { preventDefault } from "svelte/legacy";
  let { search = $bindable() } = $props();

  // debounced

  let debouncedSearch = $state("");

  //debounce
  $effect(() => {
    search;
    const t = setTimeout(() => (debouncedSearch = search), 300);
    return () => clearTimeout(t);
  });

  //submit search lyk yin goto [menu]
  function submit() {
    const searchBox = search.trim(); //search item win p
    if (!searchBox) return;

    //if fillter any ,note that filter (behind ?)
    const filter = new URLSearchParams($page.url.searchParams);
    //str chg
    const filterStr = filter.toString();
    //searchitem?letter:...
    goto(
      `/menu/${encodeURIComponent(searchBox)}${filterStr ? "?" + filterStr : ""}`
    );
  }
</script>

<!--whole bar-->
<div class="pt-25 px-5 sm:pt-20 sm:pl-10 md:pl-20 lg:pl-80 xl:pl-100 xl:pt-0">
  <form
    onsubmit={(e) => {
      e.preventDefault();
      submit();
    }}
  >
    <div
      class=" hover:bg-red-100 max:w-80 border-2 border-amber-300 border-double rounded-full px-3 py-1 sm:py-2 flex items-center gap-2"
    >
      <!-- icon -->
      <button
        type="submit"
        aria-label="Search"
        class="grid place-items-center w-6 h-6 sm:w-8 sm:h-8 shrink-0"
      >
        <img
          src="/images/search.png"
          alt="search icon"
          class="w-5 h-5 sm:w-6 sm:h-6"
        />
      </button>

      <!-- input fills the rest -->
      <input
        type="text"
        placeholder="Search for a Menu..."
        bind:value={search}
        class="flex-1 outline-none bg-transparent"
      />
    </div>
  </form>
</div>
