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

The scope of our testing encompasses functions in `./src/data-processing` which are used by the svelte components.
Those contain most of the program logic and handle the data of MOTIS. Each tested function is structured in two parts:

- `Happy path`: This test case assumes that all inputs (including sveltestore contents) are in a state which allow the function to return successfully.

- `Exceptional cases`: These test cases assume that some input is wrong and must be handled. Handling differs on a case-by-case basis; in most cases, an error is thrown 

## Ressources

- Writing an action: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions

- Testing in Svelte: https://svelte.dev/docs/svelte/testing

- Vitest: https://vitest.dev/guide

- Playwright: https://playwright.dev/docs/intro
