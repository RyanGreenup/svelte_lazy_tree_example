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

		// After adding a node, refresh the visible elements
		setTimeout(() => {
			// This ensures the DOM has updated before we try to select elements
			const elements = getVisibleNodeElements();
			console.log(`After expansion: ${elements.length} visible elements`);
		}, 0);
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

		// After removing nodes, refresh the visible elements
		setTimeout(() => {
			// This ensures the DOM has updated before we try to select elements
			const elements = getVisibleNodeElements();
			console.log(`After collapse: ${elements.length} visible elements`);
		}, 0);
	}

	// Get all visible node elements in the DOM
	function getVisibleNodeElements(): HTMLElement[] {
		if (!containerRef) return [];

		// Get all node elements
		const nodeElements = Array.from(
			containerRef.querySelectorAll('[data-node-id]')
		) as HTMLElement[];

		// We don't need to filter by visibleNodes set because DOM elements
		// that are not visible in the UI won't be returned by querySelector
		// Just return all elements with data-node-id that are in the DOM
		return nodeElements;
	}

	// Handle keyboard navigation
	function handleKeyDown(event: KeyboardEvent) {
		if (event.key !== 'j' && event.key !== 'k' && event.key !== ' ' && event.key !== 'Enter') return;

		event.preventDefault();
		const visibleElements = getVisibleNodeElements();
		if (visibleElements.length === 0) return;

		// Handle space or enter key to toggle expansion
		if (event.key === ' ' || event.key === 'Enter') {
			if (selectedNodeId) {
				// Find the element with the selected node ID
				const selectedElement = visibleElements.find(
					el => el.getAttribute('data-node-id') === selectedNodeId
				);

				if (selectedElement) {
					// Simulate a click to toggle expansion
					selectedElement.click();
				}
			}
			return;
		}

		// Handle j/k navigation
		// Find the index of the currently selected node
		let currentIndex = visibleElements.findIndex(
			el => el.getAttribute('data-node-id') === selectedNodeId
		);

		// If no item is selected or the selected item isn't found, default to first item
		if (currentIndex === -1) {
			currentIndex = 0;
		}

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

				// Debug log to see what's happening
				console.log('Selected node:', nodeId, 'Index:', newIndex, 'Total visible:', visibleElements.length);
			}
		}
	}

	// Debug function to log visible nodes
	function logVisibleNodes() {
		const elements = getVisibleNodeElements();
		console.log('Visible elements:', elements.length);
		elements.forEach((el, i) => {
			const nodeId = el.getAttribute('data-node-id');
			console.log(`${i}: ${nodeId}`);
		});
		console.log('Selected node:', selectedNodeId);
	}

	// Set up keyboard event listeners
	onMount(() => {
		if (containerRef) {
			containerRef.focus();

			// Add a global key for debugging
			window.addEventListener('keydown', (e) => {
				if (e.key === 'D' && e.ctrlKey) {
					logVisibleNodes();
				}
			});
		}

		return () => {
			window.removeEventListener('keydown', (e) => {
				if (e.key === 'D' && e.ctrlKey) {
					logVisibleNodes();
				}
			});
		};
	});
</script>

<div
	class="tree-container"
	bind:this={containerRef}
	tabindex="-1"
	role="tree"
	aria-label="Tree navigation"
	onkeydown={(e) => {
		e.preventDefault();
		handleKeyDown(e);
	}}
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
