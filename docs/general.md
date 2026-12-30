# General

## Checklist

- Make code `NULL` safe
- Cover code with a unit test (especially to guard against a regression) or test it end to end. Prefer both when that matches the repo's existing test style
- Write readable code. Other contributors will read it later, maybe years later, and it should still make sense then
- Make code easy to maintain: easy to extend, configurable when requirements change, and clear enough that someone with no context can pick it up later
- Preserve git blame (eg: trailing commas, one list item per line)
- Make code self-documenting: function and variable names tell the reader what is happening
- Don't introduce side effects. Functions and classes do one thing without bleeding into other areas
- Keep the change as small and simple as it can be. Keep the diff focused: don't reformat unrelated code, don't change lockfiles unless the change explicitly calls for it, revert formatter churn in unrelated code unless it is explicitly accepted, don't add speculative hardening, and split unrelated changes into their own commits
- Script mechanical changes that touch more than 10 files and run the script once instead of hand-editing each file
- Write the least code that gets the job done. Build for the happy path and only guard against failures that are likely to happen, not every possible edge case
- Never commit workarounds used only to verify something locally (eg: skipping a step so a check passes)

## Architecture

- Build clean interfaces over ad-hoc scripts or SQL queries. Interfaces are consistent, safe and can be code reviewed
- Separate constructing a system from using it: keep setup code apart from the main business logic
- Abstract data structures. Abstract interfaces let users manipulate the essence of the data without knowing how it's implemented
  - Eg: a vehicle fuel tank interface exposes the percentage of fuel remaining (high level abstraction) instead of the tank capacity and gallons of gas, so the implementation can change under the hood whenever needed
- Objects expose behavior and hide data. Data structures expose data and have no significant behavior
- Build software as if someone else will use it. Allow configuration, use CLI flags or env vars where possible, document how to use the tool, keep interfaces simple, and make it work for anyone, not just one use case
  - Keep internal variables private so their type or implementation can change freely. Offer stable, consistent interfaces for users to plug into. Not every variable needs a getter and setter
- Use the Model, View, Controller (MVC) pattern, especially for frontend websites, layered as Routes -> Views/Actions -> Service -> Repo -> DB
- Validate on both the frontend and the backend. Frontend validation skips the API call when the data is known to be bad, so the payload is only sent once it's valid. Backend validation is the source of truth, since tools like browser developer tools can defeat frontend validation
- Make destructive commands (eg: cleanup or delete tools) do a dry run by default and require an explicit `-f/--force` flag before deleting anything
- Let users of an HTTP client library subscribe to request and response hooks so they can log or inspect traffic without patching the client, and document the hooks in the README
- Keep a library's runtime dependencies to the fewest possible and put all tooling in dev or test dependencies, so consumers don't inherit conflicts

## Classes

- Order class variables: public static constants first, then private static variables, then private instance variables. There's seldom a reason for a public (global) variable
- Name a class for the responsibilities it fulfills
- Describe a class in 25 words or fewer without "if", "and", "or" or "but". If that's not possible, it probably has too many responsibilities
- SRP: **Single Responsibility Principle**. A class does one thing. A "dashboard" class shouldn't both grab the version number and show stats for the app; break the version data out into its own class
- OCP: **Open-Closed Principle**. Classes are open to extension but closed to modification
- DIP: **Dependency Inversion Principle**. Classes depend on abstractions, not concrete details
- Make methods that need the object's state instance methods. Make general purpose helpers that don't need state module-level functions, not static or class methods

## Comments

- Use comments sparingly. Add one when the code can't express the intent on its own
- Explain **why** in comments; the code should be self-documenting enough to show **what**. If a comment has to explain what the code does, the code probably needs refactoring
- Write comments that will age well. They can live for years and hundreds of commits
- Don't cite file paths, line numbers or commit shas in comments; they go stale fast. State the current behavior in one line and put the evidence in the PR description
- Don't put ticket or Jira keys in code comments. They belong in the PR title and commits
- Start comments that flag follow-up work with `TODO:` (eg: `TODO: Remove when X is released`) so they're easy to scan for and tell apart from comments that explain the code
- Give examples only the truly necessary comments, and make each read clearly where it sits (eg: "Use the following, or ..." rather than a dangling "Or ..." before the first option)
- Put usage guidance for callers (when or why to call something) in the related docs, not in code comments

## Concurrency

- Keep concurrency code separate from other code
- Limit access to any data that may be shared across threads
- Work on copies of data in threads. Editing shared data in threads can lead to deadlocks and sync issues
- Keep threads as independent as possible
- In concurrent code, avoid depending on more than one method of a shared object. When that's unavoidable, wrap the calls in one synchronized operation
- Keep synchronized sections as small as possible
- Plan graceful shutdown early. It's hard to get right
- Don't ignore one-off concurrency failures. They usually mean the system isn't built well
- Make threaded code pluggable: keep the logic and the threading separate and easy to configure

## Databases

- Run every manual insert or update inside a transaction (eg: `BEGIN`, `COMMIT`, `ROLLBACK`), and validate the change before committing it
- Batch many inserts, updates or deletes in groups of ~1000 records instead of running them one at a time, for performance

## Documentation

- Avoid "you" and "we" in documentation where possible. Prefer the imperative, then a named actor (eg: "users")
- Don't enforce hard sentence-length limits; write as clearly as the content needs
- Don't treat anchor links as a contract. They're generated from headings and change whenever a heading changes
- Don't list versions that will drift in docs (eg: the Node version a project currently uses in a README). Decision records and comments explaining why a specific version is used can keep their version details
- Lay out a library README as: title, badges (CI, coverage, package version), a one-line intro, then Install, Usage, Documentation, Support and Development sections, with a Testing subsection under Development that explains how the suite works and how to record tests
- Generate API reference docs from docstrings and publish them to GitHub Pages, unless the language's package registry already hosts them (eg: pkg.go.dev)

## Error Handling

- Let errors bubble up from functions so the calling code decides what to do with them
- Don't let error handling obscure the logic
- In an API client, raise one base error type with a subclass per HTTP error status (eg: bad request, unauthorized, not found, rate limit, server error, timeout), an "unknown" subclass for unmapped statuses, and a separate group for errors the library raises itself without a request

## Functions

- Avoid returning null and avoid passing null as a parameter
- Don't use selector or boolean arguments. A function that behaves differently based on a boolean does two things, so its name is misleading. Split it into smaller functions, one per branch
- Prefer object literals over complex if/else or switch/case statements
- Use implicit true checks when possible (eg: `if im_awesome:` instead of `if im_awesome is True:`)
- Lowercase or uppercase and strip whitespace on both strings before comparing them
- Put the positive logic in the "if" branch of an if/else. Positives are easier to understand than negatives
- Don't include dead code, such as an if/else branch that's never reached or a try/except block that can never throw
- Don't include commented-out code; remove it. It never runs, it bloats the software, and anything commented out "for now" is already in git history

### Proper Function Structure

Follow the 1-2-3 principle, with each group split by an empty line:

1. Setup: boilerplate and the variables needed later on
2. Logic: what the function is named for
3. A single return statement at the end. Avoid returning early

Larger and smaller functions exist, but use empty lines to break up related blocks either way. Long functions with no line breaks are hard to scan and reason about.

```python
def is_number_large(my_number, threshold = 100):
    """Returns true if a number is larger than a custom threshold."""
    number_as_int = int(my_number)
    threshold_as_int = int(threshold)

    if number_as_int > threshold_as_int:
        large_number = True
    else:
        large_number = False

    return large_number
```

## Layout and Formatting

- Keep lines to 120 characters or fewer
- Use trailing commas where possible so lists can grow while keeping the next diff small and git blame intact
- Unpack lists so each item is on its own line; don't pack or block pack them. Vertical reads easier than horizontal and preserves git blame
- Sort lists unless there's an explicit reason not to. Sorted lists keep diffs small and are easier to maintain and search
- When adding fields, put options-style fields in alphabetical order and append other fields at the end. Don't add blank lines between new and existing fields
- Put instance variables at the top of the file, not mixed in with public functions
- Declare "main" functions first in a file so it reads top to bottom as it drills down
- Keep vertical separation small: define variables and functions close to where they are used, not hundreds of lines apart
- Put projects in a top-level `src` folder so project config and documents live outside the project folder

## Naming

- Spell names out instead of abbreviating or being clever. Clever names make code harder to scan for the next engineer
- Name integers and strings that aren't easily identifiable with constants or variables instead of passing them inline. Do the same for complex expressions and multiple and/or conditions so the name describes the intent (eg: return a descriptive variable instead of directly returning `{k: cls._objects_to_ids(v) for k, v in params.items()}`)
- Avoid words like `filter` that can mean either "filter out" or "filter in"

## Principles

- Be consistent. Across projects and within a codebase, if there's one way to do something, use it. If there are several ways to do the same thing, flatten them into one solid, consistent way. Keep a consistent lexicon for names and share it across the company (eg: "fetch", "get" and "retrieve" all mean the same thing, so pick one). This follows the principle of least surprise
- Aim for brevity and be precise. Don't use a float for currency (use an integer number of cents), don't skip lock or transaction management in concurrent code, etc. "Don't be lazy about the precision of your decision"

## Project Tooling

- When a project uses a justfile, use the same recipe names: `install`, `clean`, `lint`, `lint-fix`, `test`, `coverage`, `scan` (security scan) and `release`, plus `build` and `docs` when the project has a build step or generated docs. `lint` runs every linter and checker; `lint-fix` runs the fixers
- Put a one-line comment above every just recipe saying what it does, and a line per parameter for recipes that take arguments (eg: `# tag = The associated tag title of the release`)

## Reviews

- Focus code reviews on breaking changes and undesired behavior the author may not have realized, not nitpicks. The goal is to ship working software
- Avoid adding complexity to a change just to satisfy a nitpick

## Supported Language Versions

- Support language versions from the oldest maintained version through the newest where possible. Drop versions that no longer receive maintenance (security updates, etc) and adopt new versions as early as is feasible
  - Python, JavaScript and PHP libraries support officially supported language versions (currently Python `>=3.11`, Node `>=22` and PHP `>=8.3`)
  - Go libraries support ~2 years of releases (currently Go `>=1.24`, the last four releases) because Go's official two-release window is only ~10 months and Go's backwards-compatibility guarantee keeps maintenance low
  - Pin single-runtime packaged apps to their target runtime instead of widening CI to the library minimums. This applies to compiled binaries (eg: PyInstaller, Go CLIs) and Docker-packaged apps and actions

## Testing

- Write clean tests that are:
  - Fast: slow tests stop getting run, and the code rots
  - Independent: tests don't depend on running in a specific order or set up conditions for another test
  - Repeatable: tests run in any environment and produce the same output each time
  - Self-validating: tests pass or fail without inspecting logs or comparing files
- Structure unit tests as Build-Operate-Check: build the test data, call the function, then assert the result against an expectation. Don't add extra noise to tests
- Test a single concept per unit test
- Mock only when necessary. Mocks don't run real production code
- Match the repo's test style. If a suite uses only recorded-cassette end-to-end tests, don't add unit tests
- Follow the shape of the existing tests and keep assertions simple. Don't assert response specifics and don't add dedicated tests for each variant of a param
- Don't add tests for a change that only exposes params, unless precedent in the repo says otherwise
- Don't add tests for changes that only tweak static data (eg: trimming a list of supported values in a metadata app). Not every incantation of the data needs its own test
- Keep test fixtures and examples shared across sibling repos in one repo, pull it in as a git submodule, and have the install step initialize it. Tests read fixtures from the submodule instead of copying them
- When a suite tests HTTP calls with cassettes, record real responses once and replay them on every later run. A missing cassette records on the next run; re-record a cassette by deleting it. CI replays only, so it runs with placeholder credentials and makes no live calls
- Scrub credentials and personal data from cassettes when they're recorded (eg: auth headers, keys, emails and phone numbers, replaced with a placeholder such as `<REDACTED>`), and still read every new or re-recorded cassette before committing it
- Fail the coverage run when coverage drops below a set threshold. Set it close to current coverage (85-90% is typical) and raise it as coverage grows
- Measure branch coverage where the coverage tool supports it

## Versioning

- Major releases may include breaking changes; document them as breaking
- Never put breaking changes in minor or patch releases, per semver. Changing how consumers use a field or API (eg: `bool` to `*bool`) is a breaking change and waits for a major release
- For unversioned services, discuss any breaking change before making it and lean towards backwards compatibility. Always communicate breaking changes to end users
- Don't rename or remove existing `make` or `just` targets, since developers and automation rely on them. What a target does under the hood can change if the end result stays the same. The same goes for function names and other public surfaces outside a major release
- Keep a CHANGELOG for every project: `# CHANGELOG`, newest version first, one `## vX.Y.Z (YYYY-MM-DD)` heading per release, and one bullet per change starting with a present-tense verb (eg: "Adds", "Fixes", "Removes"). Clearly label breaking entries (eg: `BREAKING:`). Leave a blank line before the previous version's heading
- Keep an `UPGRADE_GUIDE.md` with an "Upgrading from X.x to Y.0" section per major release, each breaking change under its own heading, and link that section from the major version's CHANGELOG entry
- Prefer version tags or version numbers over commit SHAs for CI actions and dependencies (eg: `actions/checkout@v7`), since a SHA hides which version is being used. When a scanner flags actions that use a version instead of a SHA, leave those alerts as they are rather than switching to SHAs to silence them
