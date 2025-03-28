<script context="module" lang="ts">
	// Define the TreeNode interface in module context so it can be exported
	export interface TreeNodeType {
        id: string;
		label: string;
		children?: TreeNodeType[];
	}
</script>

<script lang="ts">
	import { ChevronRight } from '@lucide/svelte';
	// Self-import for recursive rendering (replacing svelte:self)
	import TreeNodeSelf from './TreeNode.svelte';

	let { tree, depth = 0, nodeExpanded, nodeCollapsed, selectedNodeId } = $props<{
		tree: TreeNodeType,
		depth?: number,
		nodeExpanded?: (detail: { nodeId: string, depth: number }) => void,
		nodeCollapsed?: (detail: { nodeId: string, childIds: string[], depth: number }) => void,
		selectedNodeId?: string | null
	}>();
	
	const { label, children = [] } = tree;
	let expanded = $state(false);
	let itemsInView = $state<TreeNodeType[]>([]);
	let visibleChildIds = $state<string[]>([]);

	const toggleExpansion = (): void => {
		expanded = !expanded;
		updateView();
		
		if (expanded) {
			// Call callback when node is expanded
			nodeExpanded?.({ 
				nodeId: tree.id,
				depth
			});
		} else {
			// Call callback when node is collapsed with all child IDs
			nodeCollapsed?.({ 
				nodeId: tree.id,
				childIds: visibleChildIds,
				depth
			});
			// Reset visible child IDs when collapsed
			visibleChildIds = [];
		}
	};

	const updateView = (): void => {
		if (expanded && children) {
			// Only take the first 100 nodes from the expanded children.
			itemsInView = children.slice(0, 100);
		} else {
			itemsInView = [];
		}
	};
	
	// Track child node expansion/collapse
	const handleNodeExpanded = (detail: { nodeId: string, depth: number }) => {
		// Add child node ID to our visible children list
		visibleChildIds = [...visibleChildIds, detail.nodeId];
		// Forward the event up
		nodeExpanded?.(detail);
	};
	
	const handleNodeCollapsed = (detail: { nodeId: string, childIds: string[], depth: number }) => {
		// Remove collapsed child IDs from our visible children list
		const childToRemove = detail.nodeId;
		const childrenToRemove = detail.childIds;
		
		visibleChildIds = visibleChildIds.filter(id => 
			id !== childToRemove && !childrenToRemove.includes(id)
		);
		
		// Forward the event up
		nodeCollapsed?.(detail);
	};

	updateView();
</script>

{#if children.length > 0}
	<div
		class="tree-node"
		class:selected={selectedNodeId === tree.id}
		role="button"
		tabindex="-1"
		data-node-id={tree.id}
		aria-expanded={expanded}
		onclick={toggleExpansion}
		onkeydown={(e) => e.key === 'Enter' || e.key === ' ' ? toggleExpansion() : null}
	>
		<span class="tree-icon" class:tree-icon-expanded={expanded}>
			<ChevronRight class="h-4 w-4" />
		</span>
		<span class="tree-label">{label} <span class="tree-id">[{tree.id.substring(0, 8)}]</span></span>
	</div>
	{#if expanded}
		<div class="tree-children">
			{#each itemsInView as child, i}
				<TreeNodeSelf 
					tree={child} 
					depth={depth + 1} 
					nodeExpanded={handleNodeExpanded}
					nodeCollapsed={handleNodeCollapsed}
					selectedNodeId={selectedNodeId}
				/>
			{/each}
			{#if children.length > 100}
				<div class="tree-more-items">... more items available ...</div>
			{/if}
		</div>
	{/if}
{:else}
	<div class="tree-leaf" class:selected={selectedNodeId === tree.id} data-node-id={tree.id}>
		<span class="tree-leaf-spacer"></span>
		<span class="tree-label">{label} <span class="tree-id">[{tree.id.substring(0, 8)}]</span></span>
	</div>
{/if}

<style>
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
	
	.tree-node.selected {
		background-color: hsl(var(--p, 262 80% 50%) / 0.2);
		outline: 1px solid hsl(var(--p, 262 80% 50%) / 0.5);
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
	
	.tree-leaf.selected {
		background-color: hsl(var(--p, 262 80% 50%) / 0.2);
		outline: 1px solid hsl(var(--p, 262 80% 50%) / 0.5);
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
