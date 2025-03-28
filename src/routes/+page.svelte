<script lang="ts">
	import TreeView from '../lib/components/TreeView.svelte';
	import { v4 as uuidv4 } from 'uuid';
	import { Folder, LucideSidebar, Menu, File, Plus, Trash, Edit, Search } from '@lucide/svelte';

	interface TreeNode {
		id: string;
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
			id: uuidv4(),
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
	const tree: TreeNode = generateTree('Notes', 0, 5, 5);

	// Active note state
	let activeNote = 'Welcome to NoteTaker';
	let noteContent =
		'This is a modern notetaking app built with SvelteKit and daisyUI. Use the tree view on the left to navigate through your notes.';
</script>

<div class="grid grid-cols-1 gap-4 md:grid-cols-4">
	<!-- Sidebar with TreeView -->
	<div class="bg-base-200 rounded-box p-4 shadow-lg md:col-span-1">
		<div class="mb-4 flex items-center justify-between">
			<h2 class="text-xl font-bold">Notes</h2>
			<button class="btn btn-sm btn-primary">New</button>
		</div>
		<div class="divider"></div>
		<div class="max-h-[70vh] overflow-y-auto">
			<TreeView {tree} />
		</div>
	</div>

	<!-- Note content area -->
	<div class="md:col-span-3">
		<div class="card bg-base-200 shadow-lg">
			<div class="card-body">
				<div class="flex items-center justify-between">
					<h2 class="card-title">{activeNote}</h2>
					<div>
						<button class="btn btn-sm btn-ghost">
							<Edit class="h-5 w-5" />
						</button>
						<button class="btn btn-sm btn-ghost">
							<Trash class="h-5 w-5" />
						</button>
					</div>
				</div>
				<div class="divider"></div>
				<textarea class="textarea textarea-bordered h-64 w-full" bind:value={noteContent}
				></textarea>
				<div class="card-actions mt-4 justify-end">
					<button class="btn btn-primary">Save</button>
				</div>
			</div>
		</div>
	</div>
</div>
