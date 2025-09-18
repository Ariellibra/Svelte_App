<script>
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- NAV -->
<nav class="bg-blue-600 text-white p-4 flex justify-between items-center">
  <div class="font-bold text-xl">Mi App Svelte</div>
  <div class="space-x-4">
    <a href="/" class="hover:underline">Home</a>
    <a href="/about" class="hover:underline">About</a>
    <a href="/contact" class="hover:underline">Contact</a>
  </div>
</nav>

<!-- CONTENIDO DE LA PÁGINA -->
<main class="p-6 min-h-[70vh]">
  {@render children?.()}
</main>

<!-- FOOTER -->
<footer class="bg-gray-800 text-white text-center p-4">
  &copy; 2025 Mi App Svelte. Todos los derechos reservados.
</footer>