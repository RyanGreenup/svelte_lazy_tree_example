<script lang="ts">
	import { ChevronRight } from '@lucide/svelte';

	interface TreeNode {
        id: string;
		label: string;
		children?: TreeNode[];
	}

	export let tree: TreeNode;
	const { label, children = [] } = tree;
	let expanded: boolean = false;
	let itemsInView: TreeNode[] = [];

	const toggleExpansion = (): void => {
		expanded = !expanded;
		updateView();
	};

	const updateView = (): void => {
		if (expanded && children) {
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
			<div
				class="tree-node"
				role="button"
				tabindex="-1"
				data-node-id={tree.id}
				aria-expanded={expanded}
				on:click={toggleExpansion}
				on:keydown={(e) => e.key === 'Enter' || e.key === ' ' ? toggleExpansion() : null}
			>
				<span class="tree-icon" class:tree-icon-expanded={expanded}>
					<ChevronRight class="h-4 w-4" />
				</span>
				<span class="tree-label">{label} <span class="tree-id">[{tree.id.substring(0, 8)}]</span></span>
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
			<div class="tree-leaf" data-node-id={tree.id}>
				<span class="tree-leaf-spacer"></span>
				<span class="tree-label">{label} <span class="tree-id">[{tree.id.substring(0, 8)}]</span></span>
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
	
	.tree-id {
		font-size: 0.75rem;
		color: hsl(var(--bc, 215 28% 17%) / 0.6);
		font-style: italic;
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
