Testing is done via Vitest for unit testing and (soon) Playwright for end-to-end testing. A CI with GitHub Actions automates the process.

> Due to some typescript version mismatches between local and CI, `vite.config.ts` requires the directive `@ts-expect-error` above the `plugins` list for local checks. In concrete terms:
> ```typescript
> // vite.config.ts
> ...
>     // @ts-expect-error
>     plugins: [sveltekit()],
> ...
> ```

## Details

TODO

## Ressources

- Writing an action: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions

- Testing in Svelte: https://svelte.dev/docs/svelte/testing

- Vitest: https://vitest.dev/guide

- Playwright: https://playwright.dev/docs/intro
