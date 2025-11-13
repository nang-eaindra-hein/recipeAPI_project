<script lang="ts">
  let menuOpen = $state(false);
  import Collections from "./Collections.svelte";
</script>

<div class="">
  <!--Nav bar container-->
  <div class=" shadow-lg px-3 flex justify-between">
    <!--left side-->
    <a href="/" class="cursor-pointer">
      <!--logo-->
      <img src="/images/logo.png" alt="logo" class="w-20 h-20" />
      <!--logo name-->
      <div class="font-bold text-lg text-pink-300">THE MEAL</div>
    </a>
    <!--middle-->
    <div class="hidden xl:flex xl:items-center xl:justify-center">
      <Collections />
    </div>
    <!--right side-->

    {#if menuOpen}
      <!--open menu bar-->
      <div
        class="bg-gray-100 w-[50%] z-10 fixed right-0 h-screen rounded-2xl xl:hidden"
      >
        <!--close- btn-->
        <button onclick={() => (menuOpen = false)} class="cursor-pointer p-5">
          <img
            src="/images/close.png"
            alt="close"
            class="w-8 h-8 md:w-13 md:h-13"
          />
        </button>
        <!--collections-->

        <Collections />
      </div>
    {:else}
      <button
        onclick={() => (menuOpen = true)}
        class="cursor-pointer xl:hidden"
      >
        <img
          src="/images/menu.png"
          alt="menu"
          class="w-10 h-10 md:w-15 md:h-15"
        />
      </button>
    {/if}
  </div>
</div>
