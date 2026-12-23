<script lang="ts">
	import type { Snippet } from 'svelte';
	import { IconSun, IconMoon } from '@tabler/icons-svelte';

	import { toggleMode } from 'mode-watcher';
	import { Button, type ButtonProps } from '#lib/components/ui/button/index.js';
	import { cn } from '#lib/utils.js';

	let { class: className, children, ...restProps }: ButtonProps & { children?: Snippet } =
		$props();
</script>

<Button
	variant="outline"
	size="icon"
	class={cn('relative', className)}
	{...restProps}
	aria-label="Toggle color theme"
	onclick={toggleMode}
>
	{#if children}
		{@render children()}
	{:else}
		<IconSun size={18} class="scale-100 rotate-0 transition-all! dark:scale-0 dark:-rotate-90" />
		<IconMoon
			size={18}
			class="absolute scale-0 rotate-90 transition-all! dark:scale-100 dark:rotate-0"
		/>
	{/if}
	<span class="sr-only">Toggle theme</span>
</Button>
