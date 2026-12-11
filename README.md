# GitHub Finds

A Home Assistant add-on that finds new GitHub projects for your setup once a day and shows them on one page in the sidebar.

![GitHub Finds in dark mode: six example finds, two marked new, each with a trashcan](docs/images/finds.png)

The screenshots show the app's page with six sample projects served by a local fixture. More views: [filtered by a tag](docs/images/finds-filtered.png) and [the phone layout](docs/images/finds-mobile.png).

## Install

[![Add the repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fheidrickla%2Fha-github-finds)

[![Open the GitHub Finds add-on in your Home Assistant](https://my.home-assistant.io/badges/supervisor_addon.svg)](https://my.home-assistant.io/redirect/supervisor_addon/?addon=75df1782_github_finds&repository_url=https%3A%2F%2Fgithub.com%2Fheidrickla%2Fha-github-finds)

1. Select the first button to add this repository, then the second to open the add-on.
2. Select Install, then Start. You type nothing.

Or add `https://github.com/heidrickla/ha-github-finds` in Settings > Add-ons > Add-on Store, under the top-right menu > Repositories.

## First run

1. Start the add-on and open Finds in the sidebar.
2. About two minutes after the start the first search runs: one GitHub search per topic, 7 s apart.
3. Reload the page. Up to three new projects appear as cards, and the footer reads: "Daily discovery adds the most starred new projects. Set a router in the add-on's options to have a model judge them instead."

If no cards appear, the add-on's Log tab has one line per run saying what it searched, judged and added, or why it stopped. Discovery pauses when its saved state is unreadable and keeps that file available for recovery.

## Requirements

| Need | Detail |
|---|---|
| Home Assistant | OS or Supervised, so the Supervisor can install add-ons. |
| Architecture | amd64 or aarch64 (Raspberry Pi 4 and 5, Home Assistant Green and Yellow). |
| Network | Outbound HTTPS to `api.github.com`. No GitHub account or token. |
| First install | The Supervisor builds the image from source, which pulls the Rust build image once and takes a few minutes. |
| Optional | A local model on any OpenAI-compatible server (Ollama, llama.cpp, vLLM, LocalAI) to judge each project. |

## Features

| Feature | What it does |
|---|---|
| Daily discovery | Searches GitHub once a day, one search per topic, for projects created in the last 90 days, pushed in the last 30, with 5 or more stars, a license and a description. Adds up to `per_day`, one per owner. |
| Stars or a model | With no `router` the most starred candidates are picked. With one, a model scores each against `interests` and your own finds, and its reason is shown. |
| Cards | Name, why it was picked, description, language, stars, last push, date added and tags, newest first. |
| Filter and tags | A filter box and tag buttons narrow the list. |
| New marker | A find this browser has not shown before is marked new. |
| Delete | In the sidebar each card has a trashcan: press twice within 4 s to delete the find, and discovery never suggests it again. |
| LAN view | The same page, read-only, at `http://<home assistant>:8091/`. Clear the port in the Network section to keep it to the sidebar. |
| Theme | Dark by default; the toggle cycles dark, light and Home Assistant default, and the choice is kept per browser. |
| Your own list | `links.json` in the add-on's config folder holds the finds. Add entries by hand or with the command-line tool and they stay beside discovery's picks. The page, discovery and the command-line tool serialize their changes. |

## Options

| Option | Default | Meaning |
|---|---|---|
| `discover` | `true` | Search GitHub once a day and add new projects. |
| `per_day` | `3` | The most projects one day adds, 1 to 10. |
| `topics` | `home-assistant`, `hacs`, `esphome`, `zigbee`, `matter`, `home-automation` | GitHub topics, one search each. |
| `router` | empty | Optional. An OpenAI-compatible base URL ending in `/v1`, such as `http://<host>:11434/v1` for Ollama. Empty picks the most starred. |
| `model` | empty | Optional. The model name; empty takes the first model the router lists. |
| `interests` | empty | Optional. A few sentences about your setup, for the model. Empty uses the topics. |

The page's footer and the add-on's log say what discovery does with the current options.

## Documentation

| Topic | Where |
|---|---|
| Discovery rules, routes, the list format, deleting, the command-line tool | [github_finds/DOCS.md](github_finds/DOCS.md) |
| Changes by version | [github_finds/CHANGELOG.md](github_finds/CHANGELOG.md) |
| Layout, gates and how to contribute | [docs/development.md](docs/development.md) |

## License

MIT. See [LICENSE](LICENSE).
