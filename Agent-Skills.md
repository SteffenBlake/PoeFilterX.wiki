# Agent Skills

PoeFilterX includes skills you can install in your filter project to help your coding agent write, edit, build, and debug filters.

# Installation

Install Node.js 22.20 or later, then open a terminal in your filter project and run:

`npx skills add SteffenBlake/PoeFilterX`

Choose the PoeFilterX skills you want and the coding agents you use. The installer adds them to the current project. See the [skills installation guide](https://github.com/vercel-labs/skills#install-a-skill) for the installer workflow.

# Available Skills

* `poefilterx-install-or-migrate` — Guided installation or version migration, with environment checks and confirmation before changes. Remove this setup skill after successful installation when prompted.
* `poefilterx-filterx` — Filtering rules, nesting, imports, variables, and guards.
* `poefilterx-basetypes` — PoE 1 and PoE 2 base type names for `BaseType` conditions.
* `poefilterx-item-classes` — PoE 1 and PoE 2 item class names for `Class` conditions.
* `poefilterx-fss` — Style classes, colors, fonts, icons, sounds, and pillars.
* `poefilterx-build` — Tool installation, project creation, builds, errors, and game filter folders.
* `poefilterx-inspect` — Testing copied items and tracing matching rules and styles.
* `poefilterx-configuration` — Project settings, profiles, environment variables, and local package overrides.
* `poefilterx-packages` — Git packages, restore, updates, commit pins, and lockfiles.

To choose a particular skill from the command line, run:

`npx skills add SteffenBlake/PoeFilterX --skill poefilterx-inspect`

You can supply several names after `--skill` to install a selection together.

# Checking and Updating

Run `npx skills list` to see the skills installed in your project.

Run `npx skills update` to update installed skills.

See the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) for command options.
