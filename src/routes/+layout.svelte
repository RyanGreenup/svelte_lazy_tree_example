<script lang="ts">
	import '../app.css';
	let { children } = $props();

	// Theme toggle functionality
	let isDarkTheme = $state(false);

	function toggleTheme() {
		isDarkTheme = !isDarkTheme;
		document.documentElement.setAttribute('data-theme', isDarkTheme ? 'dark' : 'light');
	}
</script>

<div class="bg-base-100 min-h-screen" data-theme={isDarkTheme ? 'dark' : 'light'}>
	<div class="navbar bg-base-200 shadow-md">
		<div class="flex-1">
			<a href="/" class="btn btn-ghost text-xl">NoteTaker</a>
		</div>
		<div class="flex-none">
			<button class="btn btn-square btn-ghost" onclick={toggleTheme}>
				{#if isDarkTheme}
					<svg
						xmlns="http://www.w3.org/2000/svg"
						fill="none"
						viewBox="0 0 24 24"
						stroke-width="1.5"
						stroke="currentColor"
						class="h-6 w-6"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M12 3v2.25m6.364.386-1.591 1.591M21 12h-2.25m-.386 6.364-1.591-1.591M12 18.75V21m-4.773-4.227-1.591 1.591M5.25 12H3m4.227-4.773L5.636 5.636M15.75 12a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0Z"
						/>
					</svg>
				{:else}
					<svg
						xmlns="http://www.w3.org/2000/svg"
						fill="none"
						viewBox="0 0 24 24"
						stroke-width="1.5"
						stroke="currentColor"
						class="h-6 w-6"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M21.752 15.002A9.72 9.72 0 0 1 18 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 0 0 3 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 0 0 9.002-5.998Z"
						/>
					</svg>
				{/if}
			</button>
		</div>
	</div>

	<div class="container mx-auto p-4">
		{@render children()}
	</div>

	<footer class="footer footer-center bg-base-200 text-base-content p-4">
		<div>
			<p>Copyright © 2025 - NoteTaker App</p>
		</div>
	</footer>
</div>
