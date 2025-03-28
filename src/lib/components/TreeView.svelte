<script lang="ts">
	import TreeNode from './TreeNode.svelte';

	interface TreeNode {
        id: string;
		label: string;
		children?: TreeNode[];
	}

	export let tree: TreeNode;
	
	// Store visible nodes in the DOM
	let visibleNodes: Set<string> = new Set([tree.id]);
	
	// Callback props for node events
	let { visibleNodesChanged } = $props<{
		visibleNodesChanged?: (event: { visibleNodes: Set<string> }) => void
	}>();
	
	// Function to add a node to visible nodes
	function addVisibleNode(nodeId: string) {
		visibleNodes = new Set([...visibleNodes, nodeId]);
		visibleNodesChanged?.({ visibleNodes });
	}
	
	// Function to remove a node and its children from visible nodes
	function removeVisibleNode(nodeId: string, childIds: string[] = []) {
		const newVisibleNodes = new Set(visibleNodes);
		newVisibleNodes.delete(nodeId);
		
		// Also remove any child nodes that were visible
		childIds.forEach(id => newVisibleNodes.delete(id));
		
		visibleNodes = newVisibleNodes;
		visibleNodesChanged?.({ visibleNodes });
	}
</script>

<div class="tree-container">
	<div class="tree-item">
		<TreeNode 
			{tree} 
			nodeExpanded={(detail) => addVisibleNode(detail.nodeId)} 
			nodeCollapsed={(detail) => removeVisibleNode(detail.nodeId, detail.childIds)} 
		/>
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
</style>
