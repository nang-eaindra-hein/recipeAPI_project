<script lang="ts">
  let {
    image = "",
    title = "",
    intro = "",
    id = "",
    href,
  }: {
    image?: string;
    title?: string;
    intro?: string;
    id?: string;
    href?: string;
  } = $props();
  //link shi yin id yw shi yin id pya if not null
  let link = $derived(href ?? (id ? `/recipe/${id}` : undefined));
</script>

<div class="relative px-10 pt-30">
  <a href={link} class="block">
    <div
      class="py-10 border-2 border-amber-300 border-double rounded-4xl flex justify-center items-center relative"
    >
      <!-- image -->
      {#if image}
        <img
          src={image}
          alt={title || "meal"}
          class="absolute -top-20 max-w-52 rounded-xl"
        />
      {/if}

      <!-- text -->
      <div class="mt-25 max-w-md text-center px-4">
        <div class="text-lg font-bold mb-2">{title || "—"}</div>
        <div class="opacity-80">
          {intro || "view more"}
        </div>
      </div>
    </div>
  </a>
</div>
