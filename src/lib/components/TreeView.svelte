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

<ul>
	<li>
		{#if children}
			<span on:click={toggleExpansion}>
				<span class="arrow" class:arrowDown={expanded}>&#x25b6</span>
				{label}
			</span>
			{#if expanded}
				<ul>
					{#each itemsInView as child, i}
						<li>
							<svelte:self tree={child} />
						</li>
					{/each}
					{#if children.length > 100}
						<li>... more items available ...</li>
					{/if}
				</ul>
			{/if}
		{:else}
			<span>
				<span class="no-arrow" />
				{label}
			</span>
		{/if}
	</li>
</ul>

<style>
	ul {
		margin: 0;
		list-style: none;
		padding-left: 1.2rem;
		user-select: none;
	}
	.no-arrow {
		padding-left: 1rem;
	}
	.arrow {
		cursor: pointer;
		display: inline-block;
		transition: transform 0.2s;
	}
	.arrowDown {
		transform: rotate(90deg);
	}
</style>
