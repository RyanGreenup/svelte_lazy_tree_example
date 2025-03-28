<script lang="ts">
	import TreeNode from './TreeNode.svelte';
	import type { TreeNodeType } from './TreeNode.svelte';
	import { onMount } from 'svelte';

	let { tree, visibleNodesChanged } = $props<{
		tree: TreeNodeType,
		visibleNodesChanged?: (event: { visibleNodes: Set<string> }) => void
	}>();
	
	// Store visible nodes in the DOM
	let visibleNodes = $state(new Set([tree.id]));
	// Track the currently selected node ID
	let selectedNodeId = $state<string | null>(tree.id);
	// Reference to the container element for keyboard events
	let containerRef: HTMLDivElement;
	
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
		
		// If the selected node is being removed, select the parent
		if (selectedNodeId === nodeId || childIds.includes(selectedNodeId || '')) {
			selectedNodeId = nodeId; // Select the parent node
		}
		
		visibleNodes = newVisibleNodes;
		visibleNodesChanged?.({ visibleNodes });
	}
	
	// Get all visible node elements in the DOM
	function getVisibleNodeElements(): HTMLElement[] {
		if (!containerRef) return [];
		
		const nodeElements = Array.from(
			containerRef.querySelectorAll('[data-node-id]')
		) as HTMLElement[];
		
		// Filter to only include visible nodes
		return nodeElements.filter(el => {
			const nodeId = el.getAttribute('data-node-id');
			return nodeId && visibleNodes.has(nodeId);
		});
	}
	
	// Handle keyboard navigation
	function handleKeyDown(event: KeyboardEvent) {
		if (event.key !== 'j' && event.key !== 'k') return;
		
		event.preventDefault();
		const visibleElements = getVisibleNodeElements();
		if (visibleElements.length === 0) return;
		
		// Find the index of the currently selected node
		const currentIndex = visibleElements.findIndex(
			el => el.getAttribute('data-node-id') === selectedNodeId
		);
		
		let newIndex: number;
		if (event.key === 'j') {
			// Move down (j key)
			newIndex = currentIndex < visibleElements.length - 1 ? currentIndex + 1 : currentIndex;
		} else {
			// Move up (k key)
			newIndex = currentIndex > 0 ? currentIndex - 1 : 0;
		}
		
		// Update selected node
		const newSelectedElement = visibleElements[newIndex];
		if (newSelectedElement) {
			const nodeId = newSelectedElement.getAttribute('data-node-id');
			if (nodeId) {
				selectedNodeId = nodeId;
				// Scroll the element into view if needed
				newSelectedElement.scrollIntoView({ block: 'nearest', behavior: 'smooth' });
			}
		}
	}
	
	// Set up keyboard event listeners
	onMount(() => {
		if (containerRef) {
			containerRef.focus();
		}
		return () => {};
	});
</script>

<div 
	class="tree-container" 
	bind:this={containerRef}
	tabindex="0"
	on:keydown|preventDefault={handleKeyDown}
>
	<div class="tree-item">
		<TreeNode 
			tree={tree} 
			nodeExpanded={(detail) => addVisibleNode(detail.nodeId)} 
			nodeCollapsed={(detail) => removeVisibleNode(detail.nodeId, detail.childIds)}
			selectedNodeId={selectedNodeId}
		/>
	</div>
</div>

<style>
	.tree-container {
		font-family: var(--font-sans, system-ui, -apple-system, sans-serif);
		user-select: none;
		outline: none;
	}

	.tree-container:focus {
		outline: none;
	}

	.tree-item {
		margin: 0.25rem 0;
	}
</style>
