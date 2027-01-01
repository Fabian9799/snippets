<script lang="ts">
  import { page } from "$app/state";
  import { generateTableOfContents } from "$lib/toc";
  import { onMount, type Snippet } from "svelte";
  import { SvelteDate } from "svelte/reactivity";
  import { innerHeight } from "svelte/reactivity/window";
  import { resolve } from "$app/paths";
  import { getRelatedSnippets } from "$lib/snippets";
  import { GITHUB_EDIT_URL } from "$lib/constants";
  import Article from "$lib/Article.svelte";
  import {
    addFavorite,
    favorites,
    removeFavorite,
  } from "$lib/service/favorite";

  interface Props {
    title: string;
    tags?: string[];
    description: string;
    updatedAt: string;
    children?: Snippet;
  }

  let {
    title,
    tags = [],
    description,
    updatedAt,
    children,
  }: Props = $props();
  let slug = $derived(page.url.pathname.split("/").pop() ?? "");
  let related = $derived(slug ? getRelatedSnippets(slug, tags) : []);
  let editUrl = $derived(`${GITHUB_EDIT_URL}/${slug}/+page.markdoc`);
  let favorited = $derived(favorites.current.includes(slug));
  let outdated = $derived(isOlderThanOneYear(updatedAt));
  // Only use the date part so the server and browser time zones can't change the month
  let updatedLabel = $derived(
    new Date(updatedAt.slice(0, 10)).toLocaleDateString("en-US", {
      month: "long",
      year: "numeric",
      timeZone: "UTC",
    }),
  );

  function isOlderThanOneYear(date: string) {
    const updatedDate = new Date(date);
    const oneYearAgo = new SvelteDate();
    oneYearAgo.setFullYear(oneYearAgo.getFullYear() - 1);
    return updatedDate < oneYearAgo;
  }

  function toggleFavorite() {
    if (favorited) {
      removeFavorite(slug);
    } else {
      addFavorite(slug);
    }
  }

  let article: HTMLDivElement | undefined;
  let tocItems: Array<{ text: string; href: string; level: number }> = $state(
    [],
  );
  let headings: NodeListOf<HTMLHeadingElement>;
  let currentHeading = $state("");

  onMount(() => {
    if (article) {
      tocItems = generateTableOfContents(article);
      headings = article.querySelectorAll("h1, h2, h3, h4, h5, h6");
      currentHeading = location.hash.slice(1);
      updateActiveHeading();

      if (window.location.hash) {
        const element = document.getElementById(window.location.hash.slice(1));
        if (element) {
          element.scrollIntoView({ behavior: "smooth" });
        }
      }
    }
  });

  function updateActiveHeading() {
    if (!headings) return;

    const threshold = (innerHeight.current ?? window.innerHeight) * 0.1;
    let found = false;

    for (let i = 0; i < headings.length; i++) {
      const heading = headings[i];
      const next = headings[i + 1];

      if (
        heading.getBoundingClientRect().top < threshold &&
        (!next || next.getBoundingClientRect().top > threshold)
      ) {
        currentHeading = heading.id;
        found = true;
        break;
      }
    }

    if (!found && scrollY === 0) {
      currentHeading = "";
    }
  }

  function handleHashChange() {
    currentHeading = location.hash.slice(1);
  }

  function getIndentStyle(level: number) {
    if (level >= 3 && level <= 5) {
      const baseIndent = 5;
      const progressiveIndent = level >= 4 ? (level - 3) * 25 : 0;
      return `margin-left: ${baseIndent + progressiveIndent}px`;
    }
    return "";
  }

  function shouldShowArrow(level: number) {
    return level >= 3 && level <= 5;
  }
</script>

<svelte:window onscroll={updateActiveHeading} onhashchange={handleHashChange} />

<svelte:head>
  <title>{title}</title>
  <meta property="og:site_name" content="Snippets" />
  <meta property="og:title" content={title} />
  <meta property="og:type" content="website" />
  <meta
    property="og:url"
    content="https://snippets.fabian9799.cloud/snippet/{slug}"
  />
  <meta name="description" content={description} />
  <meta name="twitter:description" content={description} />
  <meta property="og:description" content={description} />
  <meta
    property="og:image"
    content="https://snippets.fabian9799.cloud/og/{slug}.png"
  />
  <meta
    name="twitter:image"
    content="https://snippets.fabian9799.cloud/og/{slug}.png"
  />
  <meta name="twitter:card" content="summary_large_image" />
  <meta property="og:image:alt" content={description} />
  <meta name="twitter:image:alt" content={description} />
</svelte:head>

<main class="flex">
  <div class="flex lg:flex-1"></div>
  <article
    class="md:max-w-2xl xl:max-w-4xl mx-auto p-4 lg:border-r lg:border-zinc-800 w-full"
  >
    <div class="flex gap-2 flex-wrap items-center justify-between">
      <div class="flex gap-2 flex-wrap">
        {#each tags as tag (tag)}
          <a
            href={resolve("/tags/[tag]", { tag })}
            class="uppercase font-bold rounded-xl hover:ring-3 ring-rose-600 text-xs tracking-widest px-2 py-1 border border-zinc-700 bg-zinc-800/30 text-zinc-200 hover:border-rose-600"
            >#{tag}</a
          >
        {/each}
      </div>
      <div class="flex items-center gap-2">
        <button
          type="button"
          class={[
            "rounded-md p-1 hover:text-rose-500 cursor-pointer",
            favorited && "text-rose-500",
          ]}
          aria-pressed={favorited}
          aria-label={favorited ? "Remove from favorites" : "Add to favorites"}
          title={favorited ? "Remove from favorites" : "Add to favorites"}
          onclick={toggleFavorite}
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill={favorited ? "currentColor" : "none"}
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <polygon
              points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"
            />
          </svg>
        </button>
        <!-- eslint-disable svelte/no-navigation-without-resolve -->
        <a
          href={editUrl}
          target="_blank"
          rel="noopener noreferrer"
          class="uppercase font-bold rounded-xl hover:ring-3 ring-rose-600 text-xs tracking-widest px-2 py-1 border border-zinc-700 bg-zinc-800/30 text-zinc-200 hover:border-rose-600"
          title="Edit this snippet on GitHub"
        >
          Edit
        </a>
        <!-- eslint-enable svelte/no-navigation-without-resolve -->
      </div>
    </div>

    <!-- Mobile TOC -->
    <details
      class="border-zinc-800 open:ring ring-zinc-800 rounded-xl group lg:hidden mt-4"
    >
      <summary
        class="cursor-pointer list-none text-lg font-semibold px-2 py-2 rounded-xl group-open:rounded-b-none hover:bg-zinc-800 group-open:bg-zinc-800 duration-200 flex gap-1"
      >
        <svg
          class="w-4 ml-2 transition-transform group-open:rotate-90 fill-current"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 256 256"
        >
          <rect width="256" height="256" fill="none" />
          <path
            d="M181.66,122.34l-80-80A8,8,0,0,0,88,48V208a8,8,0,0,0,13.66,5.66l80-80A8,8,0,0,0,181.66,122.34Z"
          />
        </svg>
        Table of Contents
      </summary>
      <div class="text-zinc-200 p-4 toc">
        <ol>
          {#each tocItems as item (item.href)}
            <li style={getIndentStyle(item.level)}>
              <div class="flex items-center">
                {#if shouldShowArrow(item.level)}
                  <span class="mr-2">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      width="16"
                      height="16"
                      class="fill-zinc-600"
                      viewBox="0 0 256 256"
                    >
                      <path
                        d="M229.66,157.66l-48,48a8,8,0,0,1-11.32-11.32L204.69,160H128A104.11,104.11,0,0,1,24,56a8,8,0,0,1,16,0,88.1,88.1,0,0,0,88,88h76.69l-34.35-34.34a8,8,0,0,1,11.32-11.32l48,48A8,8,0,0,1,229.66,157.66Z"
                      ></path>
                    </svg>
                  </span>
                {/if}
                <!-- eslint-disable svelte/no-navigation-without-resolve -->
                <a class="hover:text-rose-500" href={item.href}>{item.text}</a>
                <!-- eslint-enable svelte/no-navigation-without-resolve -->
              </div>
            </li>
          {/each}
        </ol>
      </div>
    </details>

    <h1
      class="font-extrabold text-4xl mt-4 mb-2"
      style="view-transition-name: snippet-{slug}-title"
    >
      {title}
    </h1>
    <p
      class="text-zinc-400 text-xl"
      style="view-transition-name: snippet-{slug}-description"
    >
      {description}
    </p>

    {#if outdated}
      <p class="mt-3 flex items-start gap-1.5 text-sm text-zinc-400">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          class="mt-0.5 size-4 shrink-0 text-amber-500"
          aria-hidden="true"
          ><circle cx="12" cy="12" r="10" /><path d="M12 6v6l4 2" /></svg
        >
        <span>
          <span class="text-amber-500">Last updated {updatedLabel}</span>, may
          no longer reflect current best practices
        </span>
      </p>
    {/if}

    <div
      bind:this={article}
      class="prose-invert prose py-4 prose-rose max-w-none prose-headings:scroll-m-20"
    >
      {@render children?.()}
    </div>

    {#if related.length > 0}
      <section class="mt-4 pt-6 border-t border-zinc-800">
        <h2 class="text-xl font-semibold mb-4">Related snippets</h2>
        <ul class="grid sm:grid-cols-2 gap-4">
          {#each related as snippet (snippet.slug)}
            <li>
              <Article
                slug={snippet.slug}
                title={snippet.title}
                description={snippet.description}
                tags={snippet.tags}
                size="sm"
              />
            </li>
          {/each}
        </ul>
      </section>
    {/if}
  </article>

  <!-- Desktop Sidebar TOC -->
  <aside
    class="w-64 flex-1 sticky top-14 h-[calc(100vh-3.5rem)] max-h-[calc(100vh-3.5rem)] grow min-w-fit hidden lg:flex"
  >
    <div class="p-4 flex flex-col h-full">
      <div
        class="bg-zinc-800/30 border border-zinc-800 rounded-xl p-4 min-w-64 max-w-96 flex flex-col min-h-0"
      >
        <p
          class="text-zinc-200 text-nowrap font-semibold mb-2 text-xl shrink-0"
        >
          Table of Contents
        </p>
        <div class="text-zinc-300 toc overflow-y-auto flex-1">
          <ol>
            {#each tocItems as item (item.href)}
              <li style={getIndentStyle(item.level)}>
                <div class="flex items-center">
                  {#if shouldShowArrow(item.level)}
                    <span class="mr-2">
                      <svg
                        xmlns="http://www.w3.org/2000/svg"
                        width="16"
                        height="16"
                        class="fill-zinc-600"
                        viewBox="0 0 256 256"
                      >
                        <path
                          d="M229.66,157.66l-48,48a8,8,0,0,1-11.32-11.32L204.69,160H128A104.11,104.11,0,0,1,24,56a8,8,0,0,1,16,0,88.1,88.1,0,0,0,88,88h76.69l-34.35-34.34a8,8,0,0,1,11.32-11.32l48,48A8,8,0,0,1,229.66,157.66Z"
                        ></path>
                      </svg>
                    </span>
                  {/if}
                  <!-- eslint-disable svelte/no-navigation-without-resolve -->
                  <a
                    href={item.href}
                    class={{
                      "hover:text-rose-500": true,
                      "text-rose-500": currentHeading === item.href.slice(1),
                    }}>{item.text}</a
                  >
                  <!-- eslint-enable svelte/no-navigation-without-resolve -->
                </div>
              </li>
            {/each}
          </ol>
        </div>
      </div>
    </div>
  </aside>
</main>
