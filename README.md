# signal-range-plugin-example

An example SignalRange plugin: adds a 4.5 m Ka-band antenna that shows up in every sandbox loadout. Use this repo as a template.

A plugin for [SignalRange](https://github.com/thkruz/SignalRange). It registers
one antenna (`EXAMPLE_ANTENNA`) that shows up in every sandbox loadout.

## Develop

The plugin needs the SignalRange engine to compile against. Two common setups:

**A. Develop inside a SignalRange checkout (recommended)**

```bash
git clone https://github.com/thkruz/SignalRange
cd SignalRange
pnpm install
pnpm run plugin -- create my-plugin      # scaffolds src/plugins-external/signal-range-plugin-my-plugin
pnpm run plugin -- dev ExamplePlugin     # boots a sandbox with only this plugin, live-reload
```

Edit the files under `src/plugins-external/signal-range-plugin-example/`, then push them to
their own git repo (`git remote add origin …` from inside the plugin folder).

**B. Develop standalone**

Clone this repo next to a `SignalRange` checkout (so the `../SignalRange` paths
in `tsconfig.json` resolve), or clone SignalRange into `.signal-range/`. Then
`pnpm install` here for editor type-checking.

## Install (for users)

```bash
# From a SignalRange checkout:
pnpm run plugin -- add https://github.com/thkruz/signal-range-plugin-example
pnpm run build   # or restart `pnpm run dev`
```

## Try it

Open any campaign sandbox, click **LOADOUT** in the command bar, and pick the
antenna. To skip the picker, append `?antenna=EXAMPLE_ANTENNA` to the sandbox URL.

## The two hard rules

1. The entry (`src/plugin.ts`) must have a **named export** matching `className`
   in `signal-range-plugin.json` (`ExamplePlugin`).
2. The class's `readonly id` must **equal** the manifest's plugin `id`
   (`ExamplePlugin`).

## License

MIT. Note: SignalRange itself is AGPL-3.0. A plugin compiled into a SignalRange
build becomes part of that combined work, so distribute accordingly.
