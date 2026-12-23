<script lang="ts">
	import { Tooltip as TooltipPrimitive } from 'bits-ui';
	import { cn } from '#lib/utils.js';

	let { class: className, sideOffset = 6, ...restProps }: TooltipPrimitive.ContentProps = $props();
</script>

<TooltipPrimitive.Portal>
	<TooltipPrimitive.Content
		{sideOffset}
		class={cn(
			'rounded-md border-2 border-graphite bg-card px-2.5 py-1 text-xs font-semibold text-card-foreground shadow-[2px_2px_0_var(--graphite)]',
			className
		)}
		{...restProps}
	/>
</TooltipPrimitive.Portal>
