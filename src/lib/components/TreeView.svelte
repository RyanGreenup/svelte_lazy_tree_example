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

<div class="tree-container">
	<div class="tree-item">
		{#if children}
			<div class="tree-node" on:click={toggleExpansion}>
				<span class="tree-icon" class:tree-icon-expanded={expanded}>
					<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-4 h-4">
						<path fill-rule="evenodd" d="M7.21 14.77a.75.75 0 01.02-1.06L11.168 10 7.23 6.29a.75.75 0 111.04-1.08l4.5 4.25a.75.75 0 010 1.08l-4.5 4.25a.75.75 0 01-1.06-.02z" clip-rule="evenodd" />
					</svg>
				</span>
				<span class="tree-label">{label}</span>
			</div>
			{#if expanded}
				<div class="tree-children">
					{#each itemsInView as child, i}
						<svelte:self tree={child} />
					{/each}
					{#if children.length > 100}
						<div class="tree-more-items">... more items available ...</div>
					{/if}
				</div>
			{/if}
		{:else}
			<div class="tree-leaf">
				<span class="tree-leaf-spacer"></span>
				<span class="tree-label">{label}</span>
			</div>
		{/if}
	</div>
</div>

<style>
	.tree-container {
		font-family: var(--font-sans, system-ui, -apple-system, sans-serif);
		user-select: none;
	}
	
	.tree-item {
		margin: 0.25rem 0;
	}
	
	.tree-node {
		display: flex;
		align-items: center;
		padding: 0.375rem 0.5rem;
		border-radius: 0.375rem;
		cursor: pointer;
		transition: background-color 0.2s;
	}
	
	.tree-node:hover {
		background-color: hsl(var(--b2, 217 19% 27%));
	}
	
	.tree-leaf {
		display: flex;
		align-items: center;
		padding: 0.375rem 0.5rem;
		border-radius: 0.375rem;
	}
	
	.tree-leaf:hover {
		background-color: hsl(var(--b2, 217 19% 27%));
	}
	
	.tree-icon {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		transition: transform 0.2s;
		color: hsl(var(--p, 262 80% 50%));
		margin-right: 0.5rem;
	}
	
	.tree-icon-expanded {
		transform: rotate(90deg);
	}
	
	.tree-leaf-spacer {
		width: 1.5rem;
	}
	
	.tree-label {
		font-size: 0.875rem;
		color: hsl(var(--bc, 215 28% 17%));
	}
	
	.tree-children {
		margin-left: 1.5rem;
		border-left: 1px dashed hsl(var(--b3, 217 19% 35%));
		padding-left: 0.5rem;
	}
	
	.tree-more-items {
		font-size: 0.75rem;
		color: hsl(var(--bc, 215 28% 17%) / 0.6);
		padding: 0.25rem 0.5rem;
		font-style: italic;
	}
</style>
