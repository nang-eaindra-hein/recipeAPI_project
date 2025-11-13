<script lang="ts">
  let name = "";
  let email = "";
  let message = "";

  function submit() {
    alert(`Thanks, ${name}! Your message has been sent.`);
    name = "";
    email = "";
    message = "";
  }
</script>

<div class="max-w-3xl mx-auto px-6 py-10">
  <h1 class="text-3xl font-bold mb-2 text-pink-300">Contact</h1>
  <p class="opacity-80 mb-6">Have feedback or ideas? Send me a message!</p>

  <div>
    <div class="block text-sm mb-1 text-pink-200">Name</div>
    <input
      type="text"
      bind:value={name}
      required
      placeholder="Your name"
      class="w-full rounded-lg border px-3 py-2 outline-none focus:ring"
    />
  </div>

  <div>
    <div class="block text-sm mb-1 text-pink-200">Email</div>
    <input
      type="email"
      bind:value={email}
      required
      placeholder="you@email.com"
      class="w-full rounded-lg border px-3 py-2 outline-none focus:ring"
    />
  </div>

  <div>
    <div class="block text-sm mb-1 text-pink-200">Message</div>
    <input
      type="text"
      bind:value={message}
      required
      placeholder="Type your message..."
      class="w-full rounded-lg border px-3 py-2 outline-none focus:ring min-h-[120px]"
    />
  </div>

  <!--send btn-->
  <div class="flex gap-3 mt-5">
    <button
      onclick={submit}
      type="submit"
      class="px-4 py-2 rounded-full border hover:bg-red-100"
    >
      Send
    </button>
  </div>
</div>
