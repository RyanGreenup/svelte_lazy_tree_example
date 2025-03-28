<script>
	export let tree;
	const { label, children } = tree;
	let expanded = false;
	let itemsInView = [];

	const toggleExpansion = () => {
		expanded = !expanded;
		updateView();
	};

	const updateView = () => {
		if (expanded) {
			// Only take the first 100 nodes from the expanded children.
			itemsInView = children.slice(0, 100);
		} else {
			itemsInView = [];
		}
	};

	updateView();
</script>

<div class="collapse collapse-arrow bg-base-100 mb-1">
	<input type="checkbox" bind:checked={expanded} />
	<div class="collapse-title py-1 px-2 min-h-0 flex items-center text-sm font-medium">
		{#if children}
			{label}
		{:else}
			<span class="flex items-center">
				<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4 mr-1">
					<path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 0 0-3.375-3.375h-1.5A1.125 1.125 0 0 1 13.5 7.125v-1.5a3.375 3.375 0 0 0-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 0 0-9-9Z" />
				</svg>
				{label}
			</span>
		{/if}
	</div>
	{#if children && expanded}
		<div class="collapse-content p-0 pl-4">
			{#each itemsInView as child, i}
				<svelte:self tree={child} />
			{/each}
			{#if children.length > 100}
				<div class="text-xs text-base-content/70 pl-4 py-1">... more items available ...</div>
			{/if}
		</div>
	{/if}
</div>
