<script lang="ts">
	import TreeNode from './TreeNode.svelte';

	interface TreeNode {
        id: string;
		label: string;
		children?: TreeNode[];
	}

	export let tree: TreeNode;
</script>

<div class="tree-container">
	<div class="tree-item">
		<TreeNode {tree} />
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
