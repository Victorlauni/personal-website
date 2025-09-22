# Project Overview

This is a personal website built with SvelteKit, a framework for building web applications with Svelte. It is written in TypeScript and uses Vite for the build tooling and Tailwind CSS for styling. The project also integrates with Appwrite, an open-source backend-as-a-service platform, for its backend functionalities.

# Building and Running

## Development

To start the development server, run the following command:

```sh
pnpm run dev
```

To start the server and open the app in a new browser tab, use:

```sh
pnpm run dev -- --open
```

## Building

To create a production version of the app, run:

```sh
pnpm run build
```

You can preview the production build with `pnpm run preview`.

## Testing

The project has the following testing and validation scripts:

- `pnpm run check`: Type-checks the project using `svelte-check`.
- `pnpm run lint`: Lints the project using `prettier` and `eslint`.
- `pnpm run format`: Formats the code using `prettier`.

# Development Conventions

- **Styling**: The project uses Tailwind CSS for styling. Utility classes should be used for styling components. Use tailwind utility classes inline instead of defining a css class which against the philosophy of tailwind.
- **Type Checking**: The project uses TypeScript for type safety. Please ensure that you run `pnpm run check` to catch any type errors.
