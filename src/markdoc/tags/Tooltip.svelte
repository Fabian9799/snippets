<script lang="ts">
  import { Popover, Tooltip } from "bits-ui";
  import type { Snippet } from "svelte";
  import { MediaQuery } from "svelte/reactivity";

  interface Props {
    text: string;
    children?: Snippet;
  }

  let { text, children }: Props = $props();

  // Touch devices can't hover, so they get a popover that opens on tap
  const canHover = new MediaQuery("(hover: hover) and (pointer: fine)", true);

  const triggerClass =
    "cursor-help rounded-xs underline decoration-dotted decoration-rose-500 underline-offset-4 hover:text-rose-500 not-data-[state=closed]:text-rose-500";
  const contentClass =
    "z-50 w-fit max-w-[min(20rem,calc(100vw-2rem))] rounded-md border border-zinc-700 bg-zinc-800 px-3 py-2 text-sm text-zinc-100 shadow-lg focus-visible:ring-0 origin-(--bits-floating-transform-origin) transition-[opacity,scale] duration-150 ease-out data-starting-style:scale-95 data-starting-style:opacity-0 data-ending-style:scale-95 data-ending-style:opacity-0 motion-reduce:transition-none";
</script>

{#if canHover.current}
  <Tooltip.Provider delayDuration={150}>
    <Tooltip.Root>
      <Tooltip.Trigger class={triggerClass}>
        {@render children?.()}
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content class={contentClass} sideOffset={6} collisionPadding={16}>
          {text}
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  </Tooltip.Provider>
{:else}
  <Popover.Root>
    <Popover.Trigger class={triggerClass}>
      {@render children?.()}
    </Popover.Trigger>
    <Popover.Portal>
      <Popover.Content
        class={contentClass}
        side="top"
        sideOffset={6}
        collisionPadding={16}
      >
        {text}
      </Popover.Content>
    </Popover.Portal>
  </Popover.Root>
{/if}
