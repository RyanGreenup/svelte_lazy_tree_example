<script lang="ts">
	import { Alert } from 'flowbite-svelte';

	/* Generate some dummy Data */

	import TreeView from '../lib/components/TreeView.svelte';

	interface TreeNode {
		label: string;
		children?: TreeNode[];
	}

	// Function to generate a large tree structure using recursion
	function generateTree(
		labelPrefix: string,
		level: number,
		maxLevels: number,
		childrenPerNode: number
	): TreeNode {
		const node: TreeNode = {
			label: `${labelPrefix}`
		};

		if (level < maxLevels) {
			node.children = [];
			for (let i = 0; i < childrenPerNode; i++) {
				const childLabel = `${labelPrefix}-${i + 1}`;
				const child = generateTree(childLabel, level + 1, maxLevels, childrenPerNode);
				node.children.push(child);
			}
		}

		return node;
	}

	// Generate a large tree
	const tree: TreeNode = generateTree('Root', 0, 5, 10);
</script>

<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

<div class="p-8">
	<Alert>
		<span class="font-medium">Info alert!</span>
		If you can see this, Flowbite is working.
	</Alert>
</div>

Here is the Treeview

<TreeView {tree} />
