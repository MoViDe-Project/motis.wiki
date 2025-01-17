https://www.shadcn-svelte.com/

MoViDe uses shadcn-svelte as a component collection.<br>
Shadcn-svelte is not a component library but rather a tool to import the code as files into the project via the terminal.

A few things to consider:
- This project was created with the vite tool and svelte-kit. For the installation of shadcn-svelte however we used the guide for svelte-kit. See [used guide](https://www.shadcn-svelte.com/docs/installation/sveltekit).
- When shadcn-svelte is installed, new components may be added like this:
```sh
npx shadcn-svelte@latest add label
```
more info can be found in the [Documentation](https://www.shadcn-svelte.com/docs).

Possible errors: 
- Error: Type 'string | ClassArray | ClassDictionary | null | undefined' is not assignable to type 'ClassNameValue'.
  - fix: https://github.com/huntabyte/shadcn-svelte/issues/1582