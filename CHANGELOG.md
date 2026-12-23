# Changelog

## [Unreleased]

### Changed

- **The front page's coding-agent door installs the Pipelex Code plugin**: it opens with the login, `npx -y @pipelex/code-mcp@latest login`, which saves your Pipelex key once for every agent, installs the plugin as `pipelex-code@pipelex-plugins`, in Codex with `codex plugin add pipelex-code@pipelex-plugins` before trusting its hook, gives Claude Code its key through `/plugin configure pipelex-code@pipelex-plugins`, and adds Mistral Vibe beside Claude Code and Codex, its plugin linked from `pipelex-code-vibe` in a copy of `Pipelex/pipelex-plugins` as `plugins/pipelex-code`, its skills named `/pipelex-code:` and its tools added with `vibe mcp add pipelex-code`, which starts the local server from its npm package `@pipelex/code-mcp`. The method pages, the recipes, the tutorial and the contributing guide name the Pipelex Code plugin too, and the recipes' skill links open its skills under `pipelex-code/skills/`, where the old `pipelex/skills/` links no longer led.
- **Each method page's chatbot door links the Pipelex documentation**: its "add it once" link now opens the quick start's section on adding the Pipelex MCP to your chatbot, instead of a repository on GitHub.

### Security

- **Locked `axios` and `semver` versions**: every TypeScript recipe and the method pages' TypeScript snippets install `axios` 1.23.0 and `semver` 7.8.6 from their lockfiles, past their published security advisories. No recipe or snippet code changes.

## [v0.20.7] - 2026-11-06

### Security

- **Locked `pillow` version**: the cookbook's environment, which `make install` builds from `uv.lock`, now installs Pillow 13.0.0, past every open Pillow security advisory. Only the cookbook's own tooling uses Pillow, where it renders the PDF samples' previews, downscales an output snapshot's images and builds the tests' fixtures, so no method, recipe or page snippet changes, and every preview renders as before.

## [v0.20.6] - 2026-11-06

### Changed

- **The development Python is pinned in `.python-version`**: the Makefile, uv and CI read the version from that file, so `make install` builds `.venv` on it and the recipes' and page snippets' script environments run on it too, and each job of the lint and test matrices now fails unless its environment ran the version the job names. `PYTHON_VERSION=<version> make install`, or `UV_PYTHON`, builds `.venv` on another supported version, and now also rebuilds an existing `.venv` that runs another Python, which it used to leave as it was.

### Fixed

- **`make check-addresses` reads an unpublished address as not released again**: production now answers a tag not pushed yet, or a method the tag does not carry, with a 404 whose problem code is `method.not_found`, which the check did not recognise, so every page failed before a release's merge and the hosted gate could not pass. A repository that could not be fetched, an address production refuses and every other answer still fail.
- **`make check-codegen-live` and `make refresh` reach the page snippets' types again**: `scripts/sdk/recipe_codegen.py` runs on `pipelex-sdk` 0.59.0 and sends a page snippet's `.mthds` files as the map from path to text that `POST /v1/codegen` now takes, which production refused in the list `pipelex-sdk` 0.12.0 sent, with a 422 on every page snippet. Every generated tree is as it was, and the recipes and the page snippets themselves stay on their own pins.
- **The front page lists the method library at `v0.2.0`**: Text Stats names its function by its import path at that release, where production refuses the flat name it carries at `v0.1.7`, and every other library method behaves as before. The invoice extraction recipes and the second-tab app keep their own `v0.1.7` address, which still validates.

### Security

- **Locked `anyio`, `certifi`, `follow-redirects`, `next`, `sharp`, `source-map-js`, `undici` and `zod` versions**: the cookbook's environment, which `make install` builds from `uv.lock`, now installs `anyio` 4.15.1 and `certifi` 2026.10.23, the Next.js server-action recipe installs `next` 16.4.5, `sharp` 0.35.5 and `source-map-js` 1.2.2 from its lockfile, and every TypeScript recipe and the method pages' TypeScript snippets install `follow-redirects` 1.16.2, `undici` 7.30.2 and `zod` 4.6.7, all past their published security advisories.

## [v0.20.5] - 2026-10-13

### Changed

- **Running a method from your terminal leads with the hosted API**: the front page's closing section and every method page's last door, now "Run it from your terminal", install the runtime with `uv tool install "pipelex[cli]"`, sign in with `pipelex login` and run the method's address with `--hosted`, which needs no provider key, while `--local`, given the inputs file's full path, still runs it on your own machine. The tutorial's setup describes the question `pipelex init` asks about where runs execute, its model lesson says that your own model deck applies only to runs on your machine, the recipes point at the terminal command, and the coding-agent recipe no longer asks you to turn off the Pipelex MCP in Claude Code, since it defers to the plugin's tools.

### Fixed

- **Every address the recipes and the front page name validates on production again**: the front page lists the method library at its `v0.1.7` release instead of `v0.1.2`, which adds Image Card and Image Generation Fast, the invoice extraction recipes, the second-tab app and the CSV batch, call `github.com/Pipelex/methods/invoice_extraction@v0.1.7`, and the DPE extraction recipes, the deployed app, the upload grant and the HTTP calls, call `github.com/Pipelex/pipelex-cookbook/extract_dpe@v0.20.4`. The earlier tags declared a dotted input name, which Pipelex 0.75.0 refuses, and each method behaves as before at its new tag.

## [v0.20.4] - 2026-10-06

### Changed

- **`extract_dpe` and `qualify_bid` declare their page inputs by name only**: the pipe that transcribes a page or a slide declares `page = "Page"` alone, without the redundant dotted key `"page.page_view" = "Image"` beside it, and its prompt still reads the page's image as `$page.page_view` through that input. What each method does is unchanged, and the bundles no longer carry a dotted input name, a form Pipelex 0.75.0 refuses.

## [v0.20.3] - 2026-10-02

### Changed

- **The method-app links point at `Pipelex/pipelex-sdk`**: the front page and the app recipes link the method-app template, its initializer and their guides in the `method-apps/` directory of `Pipelex/pipelex-sdk`, where they now live, instead of the frozen `Pipelex/pipelex-method-apps`. The commands are unchanged, since `@pipelex/create-method-app` keeps its name, and the deployed-app recipe shows the output of a fresh run of its 0.29.1 release.

### Fixed

- **`gen_expense_data` validates and runs on production again**: its batch plan builds the calendar of the claims' period from date arithmetic the template sandbox allows instead of `date.fromordinal`, which the sandbox refuses, and the calendar the model reads is unchanged.

## [v0.20.2] - 2026-09-27

### Added

- **`check_schedule_update`, a schedule update checked against the baseline**: reads a contractor's schedule update, the chart its scheduling tool exports, against the company's master schedule baseline and slip tolerance, and returns what a project controls analyst loads into the master schedule and sends to the project manager: every task and milestone of the chart as a row with its status and its dates to the month, each baseline milestone compared with the update and flagged under the tolerance with the reason the update gives, and a two-sentence note on what slipped. It replaces the retired `extract_gantt`, and its sample is a fictional satellite manufacturer's schedule update made for the example, beside a baseline and tolerance written for it.

### Changed

- **The copy-and-change recipe copies `answer_from_documents` at `v0.20.0`**: the agent takes the package at `v0.20.0`, has it answer in the language of the question, proves the change on the AI Act sample with the question asked in French, and runs the saved method by its id on the sample as it stands. The recipe's transcript comes from fresh production runs, each answer is checked against the guidelines themselves, and its add-method dry run is the real one against the saved id.

## [v0.20.1] - 2026-09-27

### Changed

- **The recipes run the reworked and new methods at `v0.20.0`**: the HTTP, deployed-app and upload-grant recipes run `extract_dpe` on its synthetic DPE, so no recipe shows a real dwelling's address any more; the FastAPI and coding-agent recipes run `answer_from_documents` on its AI Act sample; the weekly digest runs `discord_newsletter`, reads its output as `HtmlNewsletter` and gives each reply the first line of the message it answers; the CrewAI recipe gives its crew `review_nda` holding the company's playbook, takes an NDA's link in place of a question, and writes a memo whose verdict, wording to propose and note for counsel are copied from the typed review around the editor's explanation; the durable-run recipe starts `write_release_post` on its sample or on two files; and the Next.js server-action recipe runs `gen_synthetic_data` from a description and a record count bounded from 1 to 20, rendering the records as a table. The second-tab and CSV batch recipes link their samples at `v0.20.0`, and the copy-and-change recipe still copies `answer_from_documents` at `v0.18.0`.

### Removed

- **The Gantt chart sample**: `assets/extract_gantt/gantt_tree_house.png`, kept only for the upload-grant recipe to send, is deleted now that the recipe sends the synthetic DPE.

## [v0.20.0] - 2026-09-27

### Added

- **`make check-smoke`**: runs every method once on production, on its sample and from its files, and fails when a method does not validate, its run ends without a result, or its output is not of the shape its `contract.json` declares; it never compares content. `METHOD=<name>` narrows it to one method, `ROUTE=address` runs each page's address at its tag instead, and a sample linked into this repository is uploaded from the checkout, so a sample not yet on `main` runs. It needs `PIPELEX_API_KEY`, prints each run's id, cost and duration, and spends inference credit, unlike every other check, so `make test`, `make agent-test`, `make check-hosted` and CI never run it.
- **A method page shows its sample and what it returned**: each page now opens, under its header, with "The sample", the input the method runs on shown by its kind (an image embedded, a document as its first-page preview, prose quoted, a structure as a table) with its source and licence or, for a made-up one, "Fictional, made for this example." for a file and "Written for this example." for an inline text, then "What you get", the output of one production run on that sample rendered as a reader would use it, with the run's date and duration, and folded whole under a summary naming it when it runs longer than 150 lines, before the "Takes" and "Returns" lines and the doors.
- **The output snapshot, `output.json`**: `make snapshot METHOD=<name>` runs a method once on production on its sample, spending inference credit, and commits what it returned beside the package, the files it holds under `methods/<name>/output/` with every storage reference and presigned link rewritten to the copies. `make check-render` fails on a method without one, on one whose pipe, concept or shape no longer matches its contract, whose sample changed since, or whose files are out of step, and warns when only its bundles changed.
- **`make previews`**: renders the first-page preview of every document sample under `assets/` whose source-and-licence record is written, with no key, no network and no run; a sample without its record never gets one.
- **Output hints**: `[methods.<name>.output]` in `cookbook.toml` says how the page shows an output where its contract cannot, with `formats` naming a text field that holds Markdown or HTML, and `item_label` naming the items of a list output.
- **`review_nda`, an NDA review against a playbook**: reads a counterparty's NDA and the company's NDA playbook and returns one row per playbook position, with the clause that deals with it, whether it is acceptable, to negotiate or to refuse, and the playbook's fallback wording, then a verdict and a note for the lawyer who signs off. Its sample is Common Paper's Mutual NDA, under CC BY 4.0, with a playbook written for the example.
- **`write_release_post`, a release post in the company's voice**: reads a release's engineering notes and the company's style guide for release posts, and returns the customer-facing post a product marketing manager pastes into the CMS: its title, slug, meta description, excerpt, category and tags held to the guide's limits, the body in Markdown, and what the post leaves out of the notes with the rule that leaves it out. It replaces `blog_article_generator`, and its sample is the Pipelex plugin's own release notes, under Apache 2.0, with a style guide written for the example.
- **`qualify_bid`, a go/no-go sheet from a funder's briefing deck**: reads a funder's or buyer's briefing deck against the company's bid criteria, and returns the sheet a bid manager takes to the bid/no-bid meeting: each criterion met, missed or not stated, with what the deck says and the pages it rests on, a recommendation worked out by the company's own rule, and the questions to settle before bidding. It replaces `extract_slides`, and its sample is the European Commission's info-day deck for a Digital Europe Programme call, under CC BY 4.0, cut to one topic's slides with its logos painted out, beside bid criteria written for the example.

### Changed

- **The reworked methods (Breaking)**: `answer_from_documents`, `discord_newsletter`, `extract_dpe`, `gen_expense_data` and `gen_synthetic_data` come back to the cookbook, each rebuilt around a deliverable a person files or sends, on a new sample that its page shows with a production run's output. `extract_dpe` now returns a letting agency's record, `DpeRecord`, with the ADEME number and what the class means for letting the flat on mainland France's calendar, each status naming its date so that it holds on any day, and a flat overseas pointed to its own calendar; `gen_synthetic_data` returns `DataRecord` items in place of `Sample`, each naming the case it covers, from the description of any records, and takes its count as `RecordCount` in place of `NbOfSamples`; `gen_expense_data` takes an `ExpenseBrief` giving the company's expense policy in place of `NbOfEmployees`, and returns `ExpenseReport` items in place of `EmployeeExpenseReport`, each claim with a generated photo of its receipt and the verdict the audit should reach; `answer_from_documents` and `discord_newsletter` take and return what they did. Their addresses at `v0.19.1` and earlier tags still run the old methods, which the recipes built on them keep running at `v0.18.0`.
- **A list of documents is shown document by document**: a sample that is a list of documents shows each document on the page by its own first-page preview, as a single document is shown, and `contract.json` gives the kind of a list input's items as `item_kind`.
- **The MTHDS linter is `plxt` 0.9.0**: the development dependency `pipelex-tools` moves to 0.9.0, whose schema accepts `size` on a `PipeImgGen`.
- **Every sample input has a source-and-licence record (Breaking)**: `[methods.<name>.samples.<input>]` in `cookbook.toml` replaces `sample_labels`, giving the sample's link text, whether it was made up, where a real one was copied from and when, its licence, its credit line and what was changed. A real sample that is a file must be copied under `assets/<name>/`, a recorded document sample kept there needs a first-page preview beside it, and `make check-render` fails on an input without a record.
- **`docs/adding-a-method.md` walks the example-making process**: adding a method now runs from the pitch, a person's recurring job and the deliverable they get checked against the bar an example must meet, through a real input under a licence that allows redistribution or a synthetic one marked fictional, the deliverable sketched before building, and the build with the Pipelex plugin on that sample, to the one production run, `make snapshot`, whose output the page shows, then the page and the pull request. It asks for no answer key, and leaves `make check-smoke` optional for a new method, since the snapshot run already proves its output has its contract's shape.

### Fixed

- **The chatbot sentence of a method with inputs that are not files**: when a method takes files and other inputs, its page's default chatbot sentence links the files and sends the chatbot to the sample inputs file for the rest, where it used to name the files alone.

### Removed

- **The methods short of the example bar (Breaking)**: `advisory_board`, `extract_gantt`, `extract_generic` and `research_report` leave the cookbook, `blog_article_generator` leaves it for `write_release_post` and `extract_slides` for `qualify_bid`, each with its package, sample, page and snippets, except the chart `extract_gantt` ran on, which stays under `assets/extract_gantt/` for the upload-grant recipe to send. Their addresses at `v0.19.1` and earlier tags keep working, and the recipes built on `research_report`, `extract_gantt` and `blog_article_generator` keep running them at `v0.18.0`, linking their pages at that release; an address without a tag no longer resolves.
- **The answer keys**: no package carries a `key.md` any more, and loading the cookbook no longer asks for one.

## [v0.19.1] - 2026-09-25

### Changed

- **A method page is about using the method**: the sentence for the chatbot and the instruction for the agent in "Make it yours" each sit in their own code block, ready to copy; "Make it yours" no longer explains which Pipelex skills the agent chains; and the page no longer shows the answer key's lines as "What you get". Each package still carries its `key.md`, which checks a run on the sample.

## [v0.19.0] - 2026-09-25

### Highlights

- **The cookbook shows every way to use a method.** Recipes run a method by its address from a coding agent, from `curl`, from Python and TypeScript code and as a web app, and show how to change a method or design one from a sentence, each against a method pinned to a release tag.
- **The old example tree is gone (Breaking).** The cookbook no longer pins the runtime or ships its local configuration: every method runs on the hosted API, the front page opens with the hosted doors, and running a method on your own machine is the tutorial's job.

### Added

- **The front page lists the method library's methods**: a second generated region lists each method of the Pipelex method library with a link to its directory and its address at the library release `cookbook.toml` pins under `[library]`. It is written from `library.json`, a snapshot of the library's manifests at that tag, which `make refresh-library` takes from the tag's tarball with no key. `make check-render` holds the region to a fresh render, `make check-library`, part of `make check-cookbook`, fails when `library.json` differs from a fresh snapshot, and `make check-addresses` validates each listed address on production.
- **The tutorial's bundles are validated**: `make check-methods`, part of `make check-hosted`, now validates every `.mthds` lesson under `tutorial/` on production from its file, as it does the methods, so a lesson the language no longer accepts fails the check.
- **Recipes to make a method yours**: `recipes/yours/` holds requests to a coding agent with the Pipelex plugin: the document question answering method copied at its tag, changed to answer in the language of the question with `/pipelex-edit`, proven on its sample, saved to the catalog with `/pipelex-catalog`, and run by its new id; and a CV and job-offer match designed from one sentence with `/pipelex-design` and proven by `/pipelex-lab` against answer keys on test documents with planted facts.
- **App recipes**: `recipes/app/` holds recipes that turn a method into a web app with the method-app template: the energy diagnostic extraction made into an app from its address in one command, built for production, with what a deployment needs, the key as a server secret and an access control in front; and the method library's invoice extraction added to that app as a second tab by its address.
- **Run recipes**: `recipes/run/` holds recipes that run a method by an address pinned to a release tag, with nothing to build: the research report started by `/pipelex-run` in Claude Code or Codex and followed later, from another session, by its run id alone; and a shell script that reads an energy diagnostic through the hosted API's three calls with `curl`, start, status and results, with an exit status for each outcome, which are the same calls n8n, Zapier or any tool that makes HTTP calls makes.
- **Python recipes**: `recipes/code/python/` holds recipes that each run a method by an address pinned to a release tag, from one script `uv run` installs and runs, reading the result through types generated from the method: a FastAPI endpoint answering questions from documents, the method library's invoice extraction over every row of a CSV with bounded concurrency, the research report as a CrewAI agent's tool, and a weekly digest that turns a Discord server's messages into an HTML newsletter.
- **TypeScript recipes**: `recipes/code/typescript/` holds small packages that each run a method by an address pinned to a release tag through `@pipelex/sdk`, reading the result through zod types generated from the method: a Next.js form whose server action writes a blog article, a research report started now and read later by its run id, and a local Gantt chart image sent to storage through an upload grant.
- **The recipe checks**: `make check-recipes` holds each recipe's generated types to the pinned address its code calls, fails on an address a recipe's README, shell script or JSON file names with a tag other than a release tag, and parses every recipe's shell script with `sh -n`; `make check-codegen` checks the generated types against their `codegen.lock` offline; and `make check-recipe-types` type-checks every Python recipe script with pyright in its own environment, runs every TypeScript recipe package's codegen gate and `tsc --noEmit`, and runs shellcheck over every recipe's shell script. `make check-cookbook`, which CI runs, includes each of them, and its `make check-links` fetches every raw URL in the recipes' files as well as on the pages. `make check-addresses` validates every address a recipe names and fails on one that does not resolve, and `make check-codegen-live`, part of `make check-hosted`, checks that every recipe's lock records the crate its address resolves to today.
- **The page snippets are type-checked**: `make render` also writes each method page's TypeScript and Python snippets as files under `tests/snippets/<name>/`, from the same templates the page shows them from, and `make check-render` holds them to a fresh render and fails on a snippet directory that belongs to no method. `make check-recipe-types`, which CI runs within `make check-cookbook`, type-checks each Python snippet with pyright in strict mode in its own environment, and every TypeScript snippet with `tsc` in one shared package pinning `@pipelex/sdk`, so a page never shows a call the SDK no longer takes. Below the page's snippet, which the page shows alone, each file reads the run's output as the concept the page's "Returns" line names, through types generated from the method's package beside it, so a page never names an output its method's files no longer declare: loading the cookbook refuses a `contract.json` whose main pipe, output concept or multiplicity is not what the package's `.mthds` files declare, the sidecar of each generated tree, written by `make render`, names the package's `.mthds` files rather than the page's address, which does not hold a method added since the last release, `make refresh` generates the types from those files, `make check-codegen` checks them against their lock, and `make check-codegen-live` catches a bundle changed without a refresh.

### Changed

- **The front page opens with the hosted doors**: it starts with trying a method in a minute, in your chatbot, in your coding agent, in your code and as an app, set up in the words of the onboarding blocks it adapts and stamped with the commit it was re-read against, then lists the cookbook's methods and the library's, the recipes by door, the tutorial and the editor extension, and ends with running a method on your own machine. The clone-and-install quick start, the gateway key, the hand-kept list of examples and the links to retired documentation pages are gone.
- **The tutorial's setup follows the runtime's own**: it installs Pipelex with `uv tool install pipelex`, then runs `pipelex init` and `pipelex doctor`, gives the runtime access to models through Configure AI Providers rather than a gateway key, clones the cookbook before the first run, names the editor extension, and points model settings at `~/.pipelex`. The model lesson names a model by the alias `@default-premium` rather than the retired `best-claude`, and sets no temperature, and the dead links to the Pipe Builder, to retired documentation pages and to the old examples are gone.
- **`make refresh` is the one command to run whenever a bundle changes**: it takes the library snapshot, writes the contract snapshots from production, renders the pages and the page snippets' sidecars, then regenerates every recipe's and page snippet's types, where it wrote only the contract snapshots before.
- **The pages' "Make it yours" section says where a change goes**: `/pipelex-edit` applies a change that keeps what the method takes and returns, and hands one that changes them to `/pipelex-design`, which is what most pages' suggested change does.
- **A long sample is fetched rather than written out**: when a method's sample inputs are too long to show, its TypeScript, Python and HTTP snippets fetch them from the method's `inputs.json` at the page's tag, which shrinks the Discord newsletter's page to a fraction of its size.
- **`CONTRIBUTING.md` says how to add a method or a recipe**: it points to `docs/adding-a-method.md` and `docs/adding-a-recipe.md`, lists the checks to run before a pull request, and names the branches CI admits into `dev`.
- **The project declares the Pythons CI runs**: `requires-python` is `>=3.11,<3.14`, matching the 3.11, 3.12 and 3.13 legs of the lint and test matrices, and the trove classifiers, which named 3.14, are gone.

### Removed

- **The old example tree (Breaking)**: `examples/`, `utils/`, the local runtime configuration under `.pipelex/`, the borrowed `documents` package under `.mthds/`, the samples under `assets/` only the old examples used, and their tests are gone, and `.pipelex/`, where the runtime writes the traces of a tutorial lesson run from the clone's root, is ignored whole. Every example that met the hosted bar lives on as a method under `methods/`, runnable by address, and the rest can still be read at the `v0.18.0` tag. `plxt.toml` moved to the root, since the formatter still reads it.
- **The runtime pin (Breaking)**: the cookbook's own project is now its tooling alone. `pipelex` and its provider extras, `beautifulsoup4`, the `crewai` and `compat` extras, the type stubs only the old tree used, and the exported `requirements.txt` and `requirements-dev.txt` are gone; the recipes declare their own dependencies. `.env.example` keeps only `PIPELEX_API_KEY`, which the keyed checks read.
- **The old tree's Makefile targets (Breaking)**: `validate`, `validate-bundles`, `export-requirements`, `export-requirements-dev`, `test-inference` and their shorthands, and the pytest markers only the old tests used. `make gha-tests` and `make agent-test` run the tooling's tests.

## [v0.18.0] - 2026-09-25

### Highlights

- **Every cookbook method runs by address.** The examples that meet the hosted bar are packages under `methods/<name>/`, published at `github.com/Pipelex/pipelex-cookbook/<name>@v0.18.0`, so a chatbot, your code or an app runs one on the hosted API without cloning the cookbook.
- **Every method has a generated page** showing each way to run it, what it takes, what it returns and what a sound result looks like, and the front page lists them all.

### Added

- **Method pages**: every cookbook method lives in `methods/<name>/` as a package runnable by address (`github.com/Pipelex/pipelex-cookbook/<name>@<tag>`), with a manifest, sample inputs linked by URL, an answer key it met on a production run, and a generated `README.md` page. The page shows every way to use the method: in a chatbot through the Pipelex MCP, in TypeScript, Python or any HTTP client, as an app from the method-app initializer, as a method of your own, and on your own machine.
- **The front page lists every method**: a region near the top of `README.md`, written by `make render`, names each method with its page and its pitch, and links the Pipelex method library.
- **`make render` and the page checks**: `make render` writes every page and the front page's list from the packages, `cookbook.toml` and `templates/`. `make check-render`, `make check-lockstep` and `make check-links` fail when a page is stale, a manifest's version is not the cookbook's, or a sample link does not answer, and the `Methods check` workflow runs them on every pull request.
- **`make refresh` and `make check-hosted`**: with `PIPELEX_API_KEY` set, `make refresh` validates every method on production and snapshots its contract in `contract.json`, from which each page's "Takes" and "Returns" lines are rendered. `make check-hosted` runs `make check-methods`, which validates every method from its files, and `make check-addresses`, which validates every page's address at its tag and reports a method the tag does not carry yet as not released; none of them spends inference.
- **The table extraction sample in `assets/`**: `assets/extract_table/table_image.png`, the sample the method library's `table_extraction` links to, now also lives where the cookbook keeps its samples.

### Changed

- **The kept examples are method pages (Breaking)**: Gantt chart extraction, DPE extraction, generic document extraction, slide deck extraction, document question answering, the advisory board, blog article generation, the research report, the Discord newsletter, synthetic data generation and synthetic expense data generation moved from `examples/` to `methods/<name>/`, with their samples in `assets/<name>/` or at their public URL. To run on the hosted API, their Python structure classes became MTHDS concepts, the library pipe some of them borrowed is part of the method, and the retired `@best-gemini`, `@best-gpt` and `$synthesizing-data` models gave way to production presets.
- **Energy diagnostic (DPE) extraction (Breaking)**: it returns the estimated yearly energy costs as a low and a high figure instead of one number, since a DPE always gives a range, and its domain and main pipe are renamed `dpe` and `extract_dpe`.
- **Document question answering (Breaking)**: it always returns a `DocumentAnswer` instead of an output type chosen by the caller, the `ReferenceCount` concept is gone, and `context` is an optional input instead of empty text.
- **Slide deck extraction** reads the deck's text layer and sharper page views instead of OCR, so text drawn over another text box comes out intact, and it describes charts with their values instead of copying their axis labels.
- **The advisory board** consults each board once for a single response, where it built a list of lists, and its analysis and report read the boards and their responses as lists.
- **Blog article generation** follows the requested tone, audience and length, since its writing step now reads the request, and its result carries the SEO title and meta description beside the article.
- **The research report** is its own method, `research_report`, which the CrewAI example loads from `methods/research_report/`: a fact-check's verdict is one of three fixed values with a numeric confidence, the report's footer reads "Generated by Pipelex", and its description says it drafts from the model's own knowledge without searching any source, where it claimed to research and fact-check.
- **The Discord newsletter** writes plain text in its HTML where Markdown showed literally, an attachment's URL is optional, and the example script saves the newsletter's HTML instead of its JSON.
- **Synthetic data generation** fills every field of every record and gives each its own name, where it planned "missing data" cases that came back empty and reused one name.
- **Synthetic expense data generation** labels each expense as legitimate or with its fraud pattern and ends each expense's id with its receipt's own five random digits, where they were all `EXP-<date>-0001`; its PDF export script is gone, and with it the `weasyprint` dependency.
- **The `crewai` extra is opt-in (Breaking)**: `make install` and `requirements-dev.txt` leave it out, which removes most of the development dependencies, and the CrewAI example installs it with `uv pip install -e ".[crewai]"`, as its README says.
- **`ruff` is pinned to exactly `0.16.4`**, replacing the `>=0.6.8` floor, so the command line and the Ruff VS Code extension run the same binary and the extension stops painting phantom syntax errors on `pyproject.toml`.
- **`requirements.txt` and `requirements-dev.txt` are regenerated from `uv.lock`**, which they had drifted from, so a pip install gets the dependency set `uv sync` installs.

### Fixed

- **Gantt chart extraction returns the chart's milestones**: its `milestones` list was empty on every chart, since no step read them, and a new step lists each milestone with its date.
- **The invoice run command in `README.md`** named `invoice.mthds`, which does not exist, and now names the example's `bundle.mthds`, so it runs as written.

## [v0.17.0] - 2026-08-18

### Changed

- **Pipelex upgraded from `0.42.0` to `0.46.4`, and the workspace configuration migrated with it (Breaking).** Running `pipelex migrate` moved `.pipelex/pipelex.toml` off the flat `pipelex.*` and `cogt.*` namespaces onto the new `interpreter.*`, `inference.*` and `runtime.*` sections, so pipeline execution, model and LLM settings, and storage, logging and reporting each live under the layer that owns them. The backend TOMLs dropped the `prompting_target` key, which pipelex no longer reads, and a `pipelex`-written `.pipelex/.gitignore` keeps the timestamped `*.bak.<stamp>` copies the migration leaves behind out of version control while deliberately leaving `*.rescue.<stamp>` files visible in `git status`. Anyone carrying local edits under `.pipelex/` needs to re-run the migration against their own copy.
- **`hello-inference-plugin` now publishes under the `pipelex.plugins.kernel` entry-point group (Breaking).** Pipelex split plugin discovery by layer: `pipelex.plugins.kernel` for plugins whose adapters are all kernel-layer, `pipelex.plugins.interpreter` for anything that constructs a `Pipe`-aware object. An inference backend constructs a worker, never a `Pipe`, so the example plugin is kernel-layer — and being in the kernel group is what makes it discoverable by a kernel-only boot. The single `pipelex.plugins` group is retired: a Pipelex carrying the split fails startup on any plugin still declared there, so this change must be installed together with the Pipelex release that carries layer-split discovery. The example's `pyproject.toml` and README now explain what the group choice means, since demonstrating the plugin seam is the whole point of the example.

### Fixed

- **`advisory_board` qualifies its `present_as_markdown` pipe reference with the presentation domain.** Unqualified, the reference resolved against `master_advisory_orchestrator`'s own `advisory_orchestrator` domain, which broke library loading for the entire test suite rather than only for that one example.
- **`hello-inference-plugin` declares `requires-python = ">=3.11"`.** It still claimed `>=3.10`, a floor the cookbook dropped in v0.16.0, so the example advertised a Python it is no longer tested on.

## [v0.16.0] - 2026-08-01

### Added

- **Test Heartbeat Scripting:** Added a `WAIT_WITH_HEARTBEAT` function to the `Makefile`. Running `make agent-test` now prints a heartbeat message (`• agent-test still running (Ns elapsed)`) every 20 seconds to prevent long-running tests from appearing hung.
- **WIP Documentation:** Added `wip/pipelex-0.41.0-sweep-residual-failures.md` documenting the investigation, upstream bugs, and local resolutions for test failures encountered during the `pipelex` upgrade.

### Changed

- **Pipelex Upgrade:** Upgraded `pipelex` from `0.37.0` to `0.42.0`, migrating `get_storage_provider` and `get_console` imports to `pipelex.runtime_hub` and `PipeRunMode` to `pipelex.system.pipe_run_mode`.
- **Bundle Field Renames (Codegen Workaround):** Renamed example bundle fields to avoid an upstream `pipelex` structure generator bug where field names shadow Python type annotations (e.g., `date: date`): `Milestone.date` → `milestone_date` in `extract_gantt`, and `Invoice.date` → `issue_date` in `extract_invoice`.
- **Dependency Updates:** Bumped `pyright` dev dependency to `>=1.1.411`.

### Fixed

- **Test Harness Input Bug:** Fixed an issue in `tests/e2e/test_bundles.py` where a folder's `inputs.json` was incorrectly passed to bundles that declare no inputs (e.g., `hello_world`). Added a `NO_INPUTS` opt-out so bundles are tested exactly as their READMEs document. This, together with the bundle field renames, restored the e2e and integration suites to a passing state.

### Removed

- **Python 3.10 Support (Breaking):** Dropped support for Python 3.10, as the updated `pipelex` dependency now requires `>=3.11`. Updated `requires-python` to `>=3.11,<3.15`, removed the 3.10 classifier, and removed 3.10 from the GitHub Actions CI matrices (`lint-check.yml` and `tests-check.yml`).

## [v0.15.0] - 2026-07-05

### Added

- **Bundle validation gate.** New `tests/e2e/test_validate_bundles.py` static-validates every shipped `.mthds` bundle under `tutorial/` and `examples/` (excluding `examples/wip/`, reported as documented SKIPs). `pipelex validate bundle` runs blueprint validation *and* an internal dry run, so this catches both authoring-time and runtime-shape breaks without any inputs or LLM keys. It makes no inference calls, so it runs in CI's `make gha-tests` — closing the gap where a breaking MTHDS language change could pass green (the pre-existing dry-run suite is marked `inference` and never gated CI, and only ever walked `examples/`). Also exposed as `make validate-bundles` and folded into `make validate`.

### Changed

- **Bump `pipelex` to `0.37.0` and migrate the `parallel_execution` tutorial.** 0.37.0 ships a breaking MTHDS language change: a `PipeParallel` now strictly validates its declared `output` at author time — it must combine its branches into the native `Composite` concept or a structured concept whose fields correspond to the branch `result` names, and may no longer be a scalar native (`Text`, `Dynamic`, `Anything`, `Page`, …) or carry a multiplicity (`Foo[]`, which is `PipeBatch`'s shape). `tutorial/medium/3_parallel_execution.mthds` now combines its three poems into a typed `PoemSet` (whose fields are `concept`-typed `Text`, not scalar `text` — a scalar field passes blueprint validation but fails the dry run because a branch produces a `Text` stuff, not a raw string).

### Removed

- **Dropped the unused installed method packages under `.mthds/methods/`.** Removed the nine packages that nothing in the cookbook referenced (`compliance_checker`, `cv_analyzer`, `doc_comparator`, `doc_summarizer`, `due_diligence`, `entity_extractor`, `key_fact_extractor`, `report_writer`, `rfp_qualifier`) — installed copies whose canonical source is the `github.com/Pipelex/methods` repo and the MTHDS Hub, so they can be reinstalled on demand. Kept `documents`, which the `document_extract` examples resolve by address (`github.com/Pipelex/methods/documents->documents.extract_*`).

- **`using_inference_plugins` is now a real plugin demo.** The example used to reference a model handle (`llm_plugin_example_using_openai`) that was defined nowhere — "plugin" in its name was pre-plugin-system vocabulary for a custom model config entry, and it could only ever dry-run. It now demonstrates the actual Pipelex plugin system: a complete `hello-inference-plugin` package (in the example directory) registers an inference backend for `sdk = "hello"` through the `pipelex.plugins` entry-point group, and its deterministic worker answers with a canned haiku — so the example runs end-to-end with **no API key and no network**. New `[hello]` backend + `backends/hello.toml` model `hello-1` in `.pipelex/inference/`, routed via an `optional_routes` entry in the active routing profile; the example ships a README covering install, discovery (`pipelex plugins list`, `pipelex show models hello`), the run, and the fail-loud path when the plugin is uninstalled. Requires `pipelex` > 0.36.0 (routing-profile `optional_routes` fix upstream).
- **`test_bundles.py` special-case rules replaced with a plugin-presence guard.** The example no longer needs an OpenAI key nor a GHA exclusion — its dry run passes without the plugin installed, so the stale entries are gone and the bundle is auto-discovered like any other. `make install` now also editable-installs the `hello-inference-plugin` example package, so the live inference suite (`make test-inference`) actually exercises the plugin end-to-end; when the plugin package is absent, the bundle's live run is skipped (via a `NEEDS_PLUGIN` guard) rather than failing at worker creation.

## [v0.14.0] - 2026-07-03

- Bump `pipelex` to `0.36.0`, completing the migration to the keyword-only-arguments refactor now released upstream (non-subject function parameters across the `pipelex/` public surface are keyword-only).
- Migrate the examples and integration test off the removed `PipelexRunner` class: `PipelexRunner` → `PipelexMTHDSProtocol`, `execute_pipeline()` → `execute()` (the runner is now the MTHDS Protocol implementation; `response.pipe_output` is unchanged).
- Update the `validate_expense_data` example's `WorkingMemory.get_stuff_as` / `get_stuff_as_list` calls to pass `content_type` / `item_type` by keyword.
- `output_result` now calls `save_text_to_path(text=..., path=...)` by keyword (the writer's `path` is now keyword-only).
- Remove the experimental `is_reporting_enabled` feature flag from `.pipelex/pipelex.toml`.

## [v0.13.1] - 2026-06-09

- Bump `pipelex` to `0.32.0`. See the [Pipelex changelog](https://docs.pipelex.com/latest/changelog/) for upstream changes.
- Update the `discord_newsletter` example for the reworked reporting API: the removed `get_report_delegate().generate_report()` call was dropped (`ReportingProtocol` no longer exposes it — cost reporting is now rendered by the `pipelex run` CLI).
- Point pyright at the project virtualenv via `venvPath`/`venv` and tidy its `exclude` list so type checking resolves dependencies correctly.

## [v0.13.0] - 2026-06-04

Bumps `pipelex` from `0.25.2` to `0.31.0` and re-syncs the bundled inference kit to `0.31.0`. See the [Pipelex changelog](https://docs.pipelex.com/latest/changelog/) for the full set of upstream changes.

### Added

- **CSV processing example.** Added the `summarize_people` example (`examples/b_basics/csv/`): it reads tabular data from a CSV into a typed list, summarizes each row with an LLM, and writes the results back to CSV via `--save-csv`. Demonstrates Pipelex's flat concept structures together with `PipeBatch`, `PipeSequence`, and `PipeCompose`, and is listed in the top-level README.
- **MiniMax backend support.** New `minimax.toml` backend (MiniMax's Anthropic-compatible API) with the `MiniMax-M2`, `M2.1`, `M2.5`, and `M2.7` model series, including their `-highspeed` variants.
- **Next-gen model support.** Added configurations and gateway documentation for newly released models:
  - **Anthropic / Bedrock:** Claude 4.6 Sonnet, 4.7 Opus, 4.8 Opus.
  - **OpenAI / Azure:** GPT-5.2 Codex, GPT-5.4 (base/pro/mini/nano), GPT-5.5.
  - **Google:** Gemini 3.0 Flash, 3.1 Flash Lite, 3.1 Pro, 3.5 Flash, plus dynamic `*-latest` aliases.
  - **Mistral:** `mistral-small-2603` and its `mistral-small-4` alias; the `mistral-small` alias upgraded to a 256K context window with image input.
  - **DeepSeek:** `deepseek-v3.1` via Bedrock.
  - **Linkup:** `linkup-fetch` for web-page extraction (`web_page` → `pages`).
- **Gitignore.** Added `.pipelex/traces` to `.gitignore` to prevent committing local trace logs.

### Changed

- **Dependency updates.** Bumped `pipelex` to `0.31.0` and `pyright` to `>=1.1.410`.
- **Domain-prefixed structure classes.** Adapted every autogenerated structure file across examples (`validate_expense_data`, `gen_expense_data`, `discord_newsletter`, `answer_from_documents`) to Pipelex's domain-prefixed naming convention (e.g. `domain__ConceptCode` instead of bare `ConceptCode`), updating the affected `run_*.py` scripts and `examples/wip/validate_expense_data/funcs.py` to import and reference the qualified names. Concept-ref string literals (e.g. `"document_qa.ReferenceCount"`) stay unprefixed since concept refs use bare codes.
- **Stricter template sigils.** Pipelex now rejects inline `@var` in PipeLLM prompts when `var` collides with a declared input — `@` is strictly reserved for tag-wrapped block content on its own line. Switched inline references to the `$var` sigil in `answer_from_documents/bundle.mthds` and `crewai_with_pipelex_tools/research_report.mthds`.
- **Default LLM deck.** Updated `1_llm_deck.toml` to route default aliases to the latest models (`best-gpt` → `gpt-5.5`, `best-claude` → `claude-4.8-opus`, and the premium/retrieval aliases → `claude-4.8-opus`).
- **`extract_slides` model.** Repointed the slide-description pipe from the now-removed `gemini-3.0-pro` to the `@best-gemini` alias so the example keeps running.
- **Image generation capabilities.** Updated OpenAI and Azure image models (`gpt-image-*`) to accept image inputs, added explicit `model_choice` rules across the image-gen backends (OpenAI, Azure, fal, Hugging Face), and introduced the new `gpt-image-2` line (plus Google's `nano-banana-2`).
- **Pathlib refactoring.** Modernized file-path handling in `test_results_utils.py`, `input_utils.py`, and `results_utils.py` to use `pathlib.Path` instead of string concatenation.
- **Documentation.** Refreshed `pipelex_gateway_models.md` for the new model roster (added a `web_page` input column for extraction models) and fixed stale config-docs URLs.

### Fixed

- **Invalid structuring directive.** Removed the invalid `structuring_method = "preliminary_text"` directive from `write_markdown_from_page_content_dpe` in the `extract_dpe` example — Pipelex now rejects it on a `PipeLLM` whose output is already `Text` (the pipe relies on the downstream `conclude_dpe` pipe for structuring).
- **Scaleway config comments.** Fixed a copy-paste error in the Scaleway backend configuration comments (previously referenced Groq).
- **VS Code settings.** Corrected the Ruff configuration path in `.vscode/settings.json` (`--config=pyproject.toml` → `pyproject.toml`).

### Removed

- **Tenacity config.** Removed the deprecated `[cogt.tenacity_config]` retry block from `pipelex.toml`.
- **Outdated models.** Cleaned up deprecated models across backends — `claude-3.7-sonnet` from Bedrock and the preview Gemini 3.0 Pro from Google, Portkey, and OpenRouter.

## [v0.12.3] - 2026-04-30

- **E2E tests now auto-discover every `examples/**/*.mthds` bundle.** Replaced the hand-rolled `tests/e2e/test_examples.py`, `test_quick_start.py`, and `test_wip.py` with a single parametrized `tests/e2e/test_bundles.py` that runs `pipelex run bundle` (dry-run) on every bundle as an independent test node. The previous suite required someone to manually add a `def test_xxx` per bundle, so newly added examples (e.g. `gen_synthetic_data`, `gen_expense_data`, `crewai_with_pipelex_tools`) were silently uncovered and broken bundles passed CI. Auto-discovery closes that gap permanently. `examples/wip/` is excluded.
- Add `examples/c_advanced/crewai_with_pipelex_tools/inputs.json` so the bundle's dry-run has the required `question` input.

## [v0.12.2] - 2026-04-29

- Bump `pipelex` to `0.25.1`. See `Pipelex` changelog [here](https://docs.pipelex.com/latest/changelog/)
- Add `answer_from_documents` example demonstrating document retrieval and Q&A
- Update inference deck configuration

## [v0.12.1] - 2026-04-06

- Bump `pipelex` to `0.24.0`. See `Pipelex` changelog [here](https://docs.pipelex.com/latest/changelog/)
- Add Pipelex Gateway model reference docs
- Add release skill for Claude Code
- Update pipelex.toml config and tutorial README
- Add `pipelex-tools` to dev dependencies

## [v0.12.0] - 2026-03-12

- Bump `pipelex` to `0.20.5`. See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)
- Update Method dependencies to the latest versions.

## [v0.11.1] - 2026-03-01

- Bump `pipelex` to `0.18.5`. See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.11.0] - 2026-02-27

- Bump `pipelex` to `0.18.3`. See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

### Breaking Changes

- **CLI**: `pipelex run pipe` → `pipelex run bundle`, `pipelex build runner` → `pipelex build runner bundle`
- **Removed `-L` flag**: Pipe references now use address-based resolution (e.g., `github.com/Pipelex/methods/documents->documents.extract_page_contents_and_views`)

### Added

- **10 method packages** in `.mthds/methods/`: compliance-checker, cv-analyzer, doc-comparator, doc-summarizer, documents, due-diligence, entity-extractor, key-fact-extractor, report-writer, rfp-qualifier

### Changed

- Moved example input assets into per-example `inputs/` subdirectories, making each example self-contained
- Replaced shared `examples/documents/documents.mthds` with the `documents` method package
- Updated all e2e tests for new CLI syntax

## [v0.10.0] - 2026-02-25

- Bumper to Chicago release of Pipelex, version `0.18.0`. See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.9.4] - 2025-11-26

- Bump `pipelex` to `v0.17.1`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

### Fixed

- Changed URL of images from local urls to remote urls (public s3).

## [v0.9.3] - 2025-11-18

- Bump `pipelex` to `v0.15.7` to fix `pipelex doctor`

## [v0.9.2] - 2025-11-18

- Bump `pipelex` to `v0.15.6`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)
- Bump `pytest` to `v9.0.1` (fix typo in `pyproject.toml`)

## [v0.9.1] - 2025-11-13

- Bump `pipelex` to `v0.15.4`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)
- Bump `pytest` to `v0.9.1`

## [v0.9.0] - 2025-11-07

- Bump `pipelex` to `v0.15.3`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.8.1] - 2025-10-28

### Fixed

- Fix initialization and `.pipelex/` directory.

## [v0.8.0] - 2025-10-27

- Bump `pipelex` to `v0.14.0`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

### Added
 - **Data Synthesis Pipeline Example** (`examples/synthesize`): Complete example demonstrating synthetic data generation from textual descriptions with multi-step workflow and batch processing using `batch_over`.
 - **Dependency Management Commands**: New `Makefile` commands `export-requirements` (`er`) and `export-requirements-dev` (`erd`) using `uv` to generate locked requirements files for reproducible environments.
 - **LLM Configuration**: New `llm_for_data_synthesis` deck entry in `.pipelex/inference/deck/cookbook.toml`.

### Changed
 - **Complete README Rewrite**: New CV-to-Job-Offer matching example with parallel PDF processing, step-by-step Quick Start guide, Mermaid flowchart visualization, updated CLI/Python instructions, repository layout documentation, and community/contribution sections.

## [v0.7.0] - 2025-10-21

### Added
 - **New multiplicity syntax for pipeline inputs/outputs**: Use `[]` for variable items, `[N]` for fixed count, or no brackets for single items in `.plx` files (e.g., `output = "Idea[]"` or `output = "Image[3]"`)

### Changed
 - **[BREAKING]** `execute_pipeline` function parameter renamed from `input_memory` to `inputs`
 - **Internal naming**: `ImplicitMemory` type hint renamed to `PipelineInputs`; `llm_to_reason` configuration renamed to `llm_for_complex_reasoning`
 - **Documentation**: Updated all docs (`.cursor/rules`, `.github/copilot-instructions.md`, etc.) to reflect new multiplicity syntax and `inputs` parameter

### Fixed
 - **Dependency pinning**: `pipelex` dependency now pinned to version `0.13.0` instead of tracking git repository

### Removed
 - **Deprecated parameters**: `nb_output` and `multiple_output` keys removed from all example `.plx` files (replaced by new multiplicity syntax)

### Deprecated
 - .plx` keys `nb_output` and `multiple_output` for `PipeLLM` and `PipeImgGen` (use new bracket notation on `output` key instead)

## [v0.6.0] - 2025-10-15

- Bump `pipelex` to `v0.12.0`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

### Breaking Changes
 - **Architecture**: Removed centralized `pipelex_libraries/` directory system in favor of automatic discovery throughout the project
 - **API**: Renamed operators (`PipeOCR` → `PipeExtract`, `PipeJinja2` → `PipeCompose`)
 - **Terminology**: Comprehensive OCR → Extract rebrand across codebase (fields, configs, imports, test markers)
 - **PipeCondition**: Renamed `pipe_map` → `outcomes` and `default_pipe_code` → `default_outcome` (now required)
 - **PipeLLM**: Images must now be explicitly tagged in prompts using `$` or `@` prefixes
 - **Pipelex.make()**: Removed all config path parameters (uses automatic discovery)
 - **Fields**: Standardized naming across all pipe types (`definition` → `description`, `prompt_template` → `prompt`, `llm`/`img_gen`/`ocr_model` → `model`)
 - **Configuration**: Namespace changes (`[llm_presets]` → `[llm.presets]`, `[presets.ocr]` → `[presets.extract]`)
 - **Import paths**: `pipelex.pipe_works` → `pipelex.pipe_run`, `pipelex.core.stuffs.stuff_content` split into per-type modules, `pipelex.cogt.ocr` → `pipelex.cogt.extract`

### Added
 - **Developer Tools**: Comprehensive rule files for Python standards, running and writing Pipelex pipelines
 - **Pipeline Features**: Inline structure definitions in .plx files using TOML syntax, `@pipe_func()` decorator for custom functions
 - **Discovery**: Automatic pipeline and structure class discovery (no special directories required)
 - **Backends**: FAL (image generation), Google Gemini API, and internal backend configurations
 - **Models**: `claude-4.5-sonnet`, `gemini-2.5-pro/flash/flash-lite`, `gpt-image-1`
 - **Presets**: Image generation presets (base/best/fast-img-gen), extract presets, `llm_to_write`
 - **Routing**: `pipelex_first` routing profile (replaces `all_pipelex`)
 - **Aliases**: `smart_llm` (with fallbacks), `cheap-gpt`, `cheap_llm_for_vision`
 - **Configuration**: Observer, logging with package-level controls, and instructor debugging sections in pipelex.toml
 - **Documentation**: Migration guide, BLACKBOX_RULES.md for Blackbox AI

### Changed
 - **Models**: Updated `base-claude` alias to `claude-4.5-sonnet`
 - **Examples**: Reorganized into subdirectories, moved quick_start to examples/_quick_start
 - **Dependencies**: Updated pyproject.toml to use pipelex from git, pyright >=1.1.405
 - **Configuration**: Enhanced backend TOML files with headers and categorized model sections
 - **Flexibility**: PipeExtract inputs can now be named anything (not just `ocr_input`)

### Removed
 - **CLI**: `pipelex init libraries` command and related Makefile targets
 - **Legacy models**: `claude-3.5-sonnet`, `claude-3.5-sonnet-v2`
 - **Dependencies**: `types-requests`, `types-toml`

## [v0.5.2] - 2025-09-18

- Bump `pipelex` to `v0.10.2`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)
- Remove ugly code from `conftest.py` for unit test env var placeholders, now uses the proper fixture defined in `pipelex.test_extras.shared_pytest_plugins`

## [v0.5.1] - 2025-09-17

- Cleanup env example

## [v0.5.0] - 2025-09-17

- Bump `pipelex` to `v0.10.1`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.4.4] - 2025-09-17

- Fix template in pipelex_libraries

## [v0.4.3] - 2025-09-06

### Added

 - Better support for BlackboxAI IDE
 - VS Code extensions recommendations file with Pipelex, Ruff, and MyPy extensions
 - File association for .plx files in VS Code settings
 - Bump `pipelex` to `v0.9.3`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.4.2] - 2025-09-03

- README link to [Pipelex IDE extension](https://open-vsx.org/extension/Pipelex/pipelex)

## [v0.4.1] - 2025-09-02

- Update cursor rules with `PLX` extension naming

## [v0.4.0] - 2025-09-02

- Bump `pipelex` to `v0.9.0`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)
- Changed all the files extension from `.toml` to `.plx`. Need to use pipelex extension.

## [v0.3.2] - 2025-08-27

- Bump `pipelex` to `v0.8.1`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.3.1] - 2025-08-27

- Bump `pipelex` to `v0.8.0`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.3.0] - 2025-08-21

- Bump `pipelex` to `v0.7.0`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.2.9] - 2025-08-02

- Bump `pipelex` to `v0.6.10`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

### Added
 - Comprehensive Docs/Example Updates: Updated 15+ example files to demonstrate new API patterns
 - New Fashion Variation Pipeline: Complete AI fashion pipeline showcasing multi-step image generation

### Changed
 - Streamlined Pipeline Execution: Replaced complex WorkingMemoryFactory pattern with intuitive input_memory dictionary approach
 - Template Enhancements: Improved Jinja2 template syntax with proper tagging
 - Parameter Consistency: Standardized input parameter naming across pipelines
 - Vertex AI Integration: Updated to stable Gemini model identifiers

## [v0.2.8] - 2025-07-25

- Bump `pipelex` to `v0.6.8`: See `Pipelex` changelog [here](https://docs.pipelex.com/changelog/)

## [v0.2.7] - 2025-07-14

- Tweaked the issue templates

## [v0.2.6] - 2025-07-14

- Bump `pipelex` to `v0.5.2`

### Changed

- Update to Cursor rules
- Renamed Makefile targets like `make doc` to `make docs` for consistency

### Added

- Issue templates

## [v0.2.5] - 2025-07-07

### Core Updates

- Bump `pipelex` to `v0.5.0`

### Changed

- **Terminology Update**: Renamed "samples" to "examples" throughout the codebase for consistency
  - Updated description in `.cursor/rules/samples.mdc`
  - Modified documentation in `AGENTS.md` and `CHANGELOG.md`
  - Updated references in `CONTRIBUTING.md` and `examples/README.md`
  - Changed output directory from `results/samples/` to `results/examples/`
  - Updated environment variable references and function names in `utils/input_utils.py` and `utils/results_utils.py`

- **Working Memory Naming**: Standardized PDF input naming convention
  - Changed `name="pdf"` to `name="ocr_input"` in multiple extraction examples:
    - `extract_dpe.py`
    - `extract_generic.py`
    - `extract_proof_of_purchase.py`
    - `simple_ocr.py`
  - Changed `name="invoice_pdf"` to `name="ocr_input"` in `invoice_extractor.py`

### Added

- **New Advisory Board Example**: Added a sophisticated multi-advisory board consultation system
  - New files in `examples/wip/advisory_board/`:
    - `README.md` - Comprehensive documentation for the advisory board orchestrator
    - `advisory_board.py` - Main example script demonstrating complex pipeline orchestration
  - New pipeline library: `pipelex_libraries/pipelines/wip/advisory_board/advisory_orchestrator.py`
    - Includes structured models for business problems, advisory boards, consensus analysis, and strategic reports
  - Added test coverage in `test_examples.py`

## [v0.2.4] - 2025-06-30

- Bump `pipelex` to `v0.4.11`
- Avoid repetition of llm choice for structured generation in some examples

## [v0.2.3] - 2025-06-30

### Core Updates
- Bump `pipelex` to `v0.4.9`

### New Features

- **External LLM Plugin System**: Example to demonstrate how to use custom LLM integrations with one example based on OpenAI REST API
- Added plugin examples in `examples/using_inference_plugins/`

### Infrastructure 

- **Enhanced GitHub Releases**: Added Sigstore signing and automatic changelog extraction
- **Test Improvements**: Better organization and plugin test coverage


  ## [v0.2.2] - 2025-06-26

- Bump `pipelex` to `v0.4.7`: Full changelog [here](https://docs.pipelex.com/changelog/)
- `pipeline_run_id` is now available in `PipeOutput`

## [v0.2.1] - 2025-06-20

- Bump `pipelex` to `v0.4.4`
- Removed `gemini-1.5` support
- Removed the `images` field from `PipeLLM` - images can now be referenced directly in the `inputs`
- Pytest markers: stop using `llm` and `imgg`. Attach `dry_runnable` marker to some tests
- Change Discord link
- Change Docs link

## [v0.2.0] - 2025-06-16

### Cookbook-Specific Enhancements

### Test Infrastructure

- Reorganized test structure into three categories:
    - `tests/unit/` - Unit tests for individual functions
    - `tests/integration/` - Integration tests for component interactions
    - `tests/e2e/` - End-to-end tests for complete pipeline workflows
- Added `dry_runnable` pytest marker for tests that can run without external API calls
- Updated test configuration to use environment-based pipe run mode selection

### Pipeline Development

- **Prompt template enhancement**: added optional field syntax using `@?` prefix for conditional content insertion
- **Validating pipelines**: updated from `make validate` to direct `pipelex validate` CLI command

### New Examples + Enhancements

- Enhanced tweet optimization pipeline with comprehensive analysis steps
- Updated all examples to demonstrate flowchart generation and cost reporting
- Fixed structural validation in HTML table extraction

### Bug Fixes

- Improved error messages for malformed HTML table structures
- Fixed timezone handling in structured content models
- Resolved test import issues in WIP examples

### Adaptations to Pipelex v0.4.0

The cookbook has been updated to align with breaking changes in Pipelex v0.4.0:

### Concept System Updates

- **Simplified native concepts**: removed `native.` prefix from built-in concepts (e.g., `native.Text` → `Text`, `native.PDF` → `PDF`)
- **Updated concept definitions**: the `refines` attribute in concept definitions now accepts a string for single concept refinement
- **Migrated concept references**:  `concept_code` parameters renamed to `concept_str` in StuffFactory

### Integration Improvements

- **Flowchart generation**: examples now utilize Pipelex's restored Mermaid flowchart generation capability
- **Cost reporting**: added report generation calls to examples to showcase token usage and cost tracking
- **Dry run support: test suite now leverages Pipelex's enhanced dry run configuration for pipeline validation without API calls**

## [v0.1.14] - 2025-06-13

- Cleaned-up the examples and the repository structure
- WIP examples
- Bump pipelex to v0.3.2

## [v0.1.13] - 2025-06-09

- Adapt to the new pipe input handling in Pipelex v0.3.0

## [v0.1.12] - 2025-06-06

- Bumped pipelex to v0.2.14: generalized the new `execute_pipeline` method, enabling to track pipelines from beginning to end with inference cost reporting

## [v0.1.11] - 2025-06-04

### Added

**2 examples for power extraction**:

- `extract_dpe`: Extract structured data from French "Diagnostics de Performance Energétique". It illustrates how Pipelex can enable you to tackle strongly formatted PDF extraction by combining OCR models, LLM vision, and validation.
- `extract_proof_of_purchase`: Extract structured data from proofs of purchase. Another use case for extracting structured data from unstructured documents.

## [v0.1.9] - 2025-06-03

- Compatible with python-version: `["3.10", "3.11", "3.12", "3.13"]`
- Use `pretty-sugar`
- Sample Pipeline to improve a tweet
- Various fixes and improvements in docs and code
- Use renamed `Mission` to `Pipeline`
- `Makefile`: avoid defaulting `pytest` to verbose. Setup target `make test-xdist` = Run unit tests with xdist, make it the default for shorthand `make t`. The old `make t` is now `make tp` (test-with-prints)

## [v0.1.8] - 2025-05-30

### Added

**Codex support**
* **AGENTS.md**: contributor guide for agends such as OpenAI's Codex, covering repo layout, code style, testing, linting and PR workflow
* New pytest marker `codex_disabled` to disable tests that can't run on Codex, because they require internet access for instance

* Unit tests in `tests/test_results_utils.py`
* New GitHub Action **changelog-check.yml** to verify that every release branch includes a matching changelog entry
* Pipeline **pipe.extract\_page\_contents\_and\_views\_from\_pdf** plus updated TOML definitions
* Makefile targets: `validate`, `codex-tests`, `gha-tests`, `test-ocr`, `test-imgg` and shorthand aliases
* Examples refactored into callable async functions so they can be imported and exercised by tests (yet to be added)

### Changed

* **uv** handling: `pyproject.toml`, requires `uv >=0.7.2`; `check-uv` installs or upgrades to the minimum compatible version
* Large Makefile refactor
  * Replaced hard-coded paths with `VENV_*` macros
  * Legacy `runtests` split into `codex-tests` and `gha-tests`
* Examples cleaned up: added type hints, used cost reports, exported results via `utils.results_utils`

### Deprecated

* `make runtests` superseded by `make codex-tests` and `make gha-tests`

### Internal

* Added `.cursor` and `.git` workflow files to Ruff exclude list

## [v0.1.7] - 2025-05-26

### Added:
- New file `pipelex_libraries/llm_integrations/custom.toml` introducing first-class support for custom LLMs:  
  - **Gemma 3 4B** (`custom-gemma-3."gemma3:4b".latest`)  
  - **Llama 4 Scout** (`custom-llama-4."llama4:scout".latest`)  

### Changed:
- Core dependency **pipelex** upgraded from `0.2.4` to `0.2.7`.
- Dependency **kajson** upgraded from `0.1.0` to `0.1.4`.

### Fixed:
- Incorrect version constraint on `pipelex` in `pyproject.toml`.

## [v0.1.6] - 2025-05-25

- Fix version dependency to Pipelex

## [v0.1.5] - 2025-05-25

- Reorganize repo
- Replace license ELv2 by MIT and remove Reuse dependency

## [v0.1.3] - 2025-05-22

- Samples for OCR:
    - simple_ocr.py: use Mistram OCR to extract text from image or pdf
    - pdf_2_power_extractor.py: use OCR in combination with a VLM (Vision Language Model) to catch all the details and reach higher reliability

- WIP Sample for the new execute_mission API: it tracks costs related to a specific mission_id

- Fix for Windows: load text files using explicit "utf-8" encoding

## [v0.1.1] - 2025-05-19

- Polish pyproject metadata

## [v0.1.0] - 2025-05-13

- Initial release 🎉
