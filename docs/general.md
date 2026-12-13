# General

## Checklist

- Ensure the code you are writing is `NULL` safe
- Ensure the code you are writing either has a unit test (especially when you need to guard against a regression) or that you have end-to-end tested it. Preferably, you would do both, when that matches the repo's existing test style
- Ensure the code is readable, remember, you will have other contributors looking at this in the future, maybe even years later
  - Will it make sense then as it does now?
- Ensure your code is easy to maintain. Can things be added to this easily, can we tweak the configuration if requirements change in the future, does it make sense enough that someone with no context could jump in later on and work on this?
- Ensure your code preserves git blame (eg: trailing commas, breaking up lists to different lines)
- Ensure your code is self documenting (eg: function and variable names give a clear indicator to the reader of what is happening and what it is doing)
- Ensure your code does not introduce side effects. Functions and classes should do one thing without bleeding into other areas
- Ensure your change is as small and simple as it can be. Keep the diff focused: don't reformat unrelated code, don't change lockfiles unless the change explicitly calls for it, revert formatter churn in unrelated code unless it is explicitly accepted, don't add speculative hardening, and split unrelated changes into their own commits
- Ensure you've written the least amount of code that gets the job done. Build for the happy path and only guard against failures that are likely to happen, not every possible edge case
- Ensure workarounds used only to verify something locally (eg: skipping a step so a check passes) are never committed

## Architecture

- Build out clean interfaces over ad-hoc scripts or SQL queries. This ensures consistency and safety, and the result can be code reviewed
- Separate constructing a system from using it, meaning that the "setup" code should be separate from the main business logic
- Abstract your data structures. Abstract interfaces allow its users to manipulate the essence of the data without having to know how it's implemented
  - One example is a "vehicle fuel tank" interface where we expose the fuel tank capacity and number of gallons of gas variables. The better approach is to simply expose the percentage of fuel remaining (high level abstraction) so that if necessary we can change the implementation under the hood whenever we want
- Objects expose behavior and hide data. Data structures expose data and have no significant behavior
- When creating software, assume you are creating it for someone else to use. Allow for configuration, use CLI flags/env vars where possible, document how to use your tool, use simple interfaces, and build it so that anyone can use it and not just you and your one use-case
  - Keep internal variables private, that way you can change their type or implementation on a whim. Make stable, consistent interfaces where users can then plug into. Not every variable needs a getter and setter
- Use the Model, View, Controller framework (MVC), especially for frontend websites
- Routes -> Views/Actions -> Service -> Repo -> DB
- Use frontend and backend validation, this is important because when you have both, we can skip sending an API call for instance when we know there is bad data. We will then only send the payload across once the data is valid. Backend validation is important as the source of truth and because things like developer tools in a browser can defeat frontend validations
- Destructive commands (eg: cleanup or delete tools) should do a dry run by default and require an explicit `-f/--force` flag before deleting anything

## Classes

- Class variables should be listed public static constants first, then private static variables, followed by private instance variables. There is seldom reason to have a public (global) variable
- The name of a class should describe what responsibilities it fulfills
- You should be able to define a class in 25 words or less without using the words "if", "and", "or", or "but", otherwise it probably has too many responsibilities
- SRP: **Single Responsibility Principle**, classes should only ever do one thing. A "dashboard" class shouldn't grab the version number and show stats for your app
  - Break out the version data into a separate class
- Programs should be made up of many small classes
- OCP: **Open-Closed Principle**, classes are open to extension but closed to modification
- DIP: **Dependency Inversion Principle**, classes should depend on abstractions, not concrete details
- Using instance variables is a powerful way to cut down on passing large amounts of parameters around your app when everything is stored within the `self` namespace, it can be easily referenced from any instance method and seemingly numberless variables can be associated with `self`

## Comments

- Comments should be used when we fail to express properly our intentions in code
- Comments should explain **why** we did what we did, the code should be self-documenting enough to define the **what**. If we need to define what code does with a comment, the code should probably be refactored
- Comments can live for years, make sure they'll age well hundreds of commits later
- Comments should not be used needlessly and should be used sparingly
- Don't put ticket or Jira keys in code comments. They belong in the PR title and commits
- Start comments that flag follow-up work with `TODO:` (eg: `TODO: Remove when X is released`) so they're easy to scan for and tell apart from comments that explain the code
- Examples get only the truly necessary comments, and each should read clearly where it sits (eg: "Use the following, or ..." rather than a dangling "Or ..." before the first option)
- Usage guidance for callers (when or why to call something) belongs in the related docs, not in code comments

## Concurrency

- Keep your concurrency related code separate from other code
- Limit the access of any data that may be shared across threads
- Make copies of the data used in threads, try not to edit data in threads as it can lead to deadlock and sync issues
- Keep threads as independent as possible
- Avoid using more than one method on a shared object
- Keep your synchronized sections as small as possible
- Shutting down a system gracefully is hard. Start planning this piece of the concurrent puzzle early
- Don't ignore one-off failures in concurrency, typically it is an indicator your system isn't built well
- Make thread based code "pluggable", where the logic and the threading happen separately and can be easily configured

## Databases

- All manual inserts/updates must be run inside a transaction (eg: `BEGIN`, `COMMIT`, `ROLLBACK`). Validate your change before committing it
- Many inserts/updates/deletes should not be done sequentially for performance. Batch them in groups of ~1000 records.

## Documentation

- Avoid "you" and "we" in documentation where possible. Prefer the imperative, then a named actor (eg: "users")
- Don't enforce hard sentence-length limits; write as clearly as the content needs
- Anchor links are not a contract. They are generated from headings and can change whenever a heading changes
- Don't list versions that will drift in docs (eg: the Node version a project currently uses in a README). Decision records and comments explaining why a specific version is used can keep their version details

## Error Handling

- Errors should bubble up from functions, allowing the calling code to determine what to do with it
- If error handling obscures logic, it's wrong

## Functions

- Have a single return statement (avoid returning early)
- Avoid returning null, avoid passing null as a parameter
- Avoid using class methods where possible and instead use instance or static methods
- Don't use "selector arguments" or booleans for arguments to a function because this breaks the single responsibility principle. If your function does something different depending on a Boolean parameter, it really does two things and therefore the name will be misleading. Instead, you should break up the function into smaller functions, each doing one branch of the boolean flag

### Proper Function Structure

Functions should follow the 1-2-3 principle:

1. The first grouping of code (split by an empty newline) is usually boilerplate code or setup where we assign variables that we'll need later on
2. The second grouping of code (split by an empty newline) is the logic where we actually do what the function is called
3. The third grouping (split by an empty newline) should be the final return statement. Functions should also only return once at the end for easy maintenance and readability

There are obviously larger and smaller functions than this, but don't be afraid of newlines in functions. I've seen countless 30 line functions that had no line breaks which can be very hard on the eyes when scanning or reasoning about code. Breaking up related blocks of code makes maintaining and reading that code much easier.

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

## Meta

- Put all instance variables at the top of your file, don't mix them with public functions
- "Main" functions should be declared first in a file so that you can then keep reading from top to bottom as you drill down
- Line lengths should not exceed 120 characters for readability
- Use trailing commas where possible so that the list can easily grow in the future while keeping the next diff small
- Consistency is key. Across projects and within a single codebase, if there's one way to do something, use it. If there are multiple ways to do the same thing, flatten them so there's only one solid, consistent way. Create a consistent lexicon and share it across the company for things like names (eg: "fetch", "get", "retrieve" all ultimately mean the same thing, which will you use across your code base?). This leans back to the principle of least surprise
- Don't pack lists or block pack them, always unpack lists so that each item is on its own line. It's easier to read vertically than it is horizontally
- Use object literals over complex if/else or switch/case statements
- Use implicit true statements when possible (eg: `if im_awesome:` instead of `if im_awesome is True:`)
- When making string comparisons, lowercase/uppercase and strip the whitespace on the strings you are comparing
- Always sort your lists unless there is an explicit reason not to. This ensures that diffs stay small and sorted lists are much easier to maintain and find info in
- When adding fields, put options-style fields in alphabetical order and append other fields at the end. Don't add blank lines between new and existing fields
- Positives are easier to understand than negatives, in the case of if/else statements, have the "if" section be the positive logic
- Don't include dead code. This could be code in an if/else block that will never be reached or code in a try/except block that can never throw
- Don't include commented out code. It's never run, it bloats the software, and if it existed before and we are commenting out "for now", it still exists in git history. It should be removed
- Think of "vertical separation", variables and functions should be defined close to where they are used, not hundreds of lines apart
- General purpose static functions should not be contained in a class since they typically aren't actually coupled to the class
- Shoot for brevity, be precise! Don't use a float for currency (break it down into an integer for "cents"), don't avoid adding lock/transaction management on concurrency, etc - "Don't be lazy about the precision of your decision"
- Avoid words like `filter` when naming things because it can either mean `filter out` or `filter in`
- Projects should be placed in a top-level `src` folder so that project config and documents can live outside the project folder
- Target versions of a language back to the oldest maintained version up through the newest version where possible. Drop support for versions of a language that no longer receive maintenance (security updates, etc) and adopt new versions as early as is feasible
- Script mechanical changes that touch more than 10 files and run the script once instead of hand-editing each file. Keep structural moves (renames, reordering) in separate commits from content or logic changes so each is easy to review
- Don't rename existing `make` or `just` targets since developers and automation rely on them. What a target does under the hood can change if the end-result behavior remains the same. This is true of function names or other public surfaces

## Naming

- Don't try to be smart, spell things out (eg: variable and function names)
  - Abbreviating or coming up with clever names only leads to more taxing code scanning by the next engineer
- Use constants or variables to define integers and other strings that aren't easily identifiable (vs just passing them inline as parameters without declaring what they are). A great example of a snippet of code where this could be useful is instead of directly returning the following, you could assign it a descriptive variable and return that clean variable instead: `{k: cls._objects_to_ids(v) for k, v in params.items()}`. This also goes for having multiple and/or statements, assign them to a variable to help describe intent

## Reviews

- Focus code reviews on breaking changes and undesired behavior the author may not have realized, not nitpicks. The goal is to ship working software
- Avoid adding complexity to a change just to satisfy a nitpick

## Testing

- Clean tests follow five rules:
  - Fast: tests must be fast, otherwise you will stop running them and code will rot
  - Independent: tests should not need to run in a specific order. They should not set up conditions for another test
  - Repeatable: tests should be repeatable in any environment and produce the same output each time
  - Self-validating: tests should be pass/fail, you shouldn't need to inspect logs or compare files to see if a test passed
  - Timely: tests should be written shortly before the production code they'll be testing
- Unit tests should follow the Build-Operate-Check model where test data is built, then the function is operated, and finally the result is asserted against an expectation. Don't add extra noise to tests
- Test only a single concept per unit test
- Don't mock to make yourself feel better; mock because you have to. Mocks don't run real production code, they make believe and call it a test
- Match the repo's test style. If a suite uses only recorded-cassette end-to-end tests, don't add unit tests
- Follow the shape of the existing tests and keep assertions simple. Don't assert response specifics and don't add dedicated tests for each variant of a param
- Don't add tests for a change that only exposes params, unless precedent in the repo says otherwise
- Don't add tests for changes that only tweak static data (eg: trimming a list of supported values in a metadata app). Not every incantation of the data needs its own test

## Versioning

- Major releases may include breaking changes, they must be documented as such
- Minor and patch releases must never include breaking changes per semver. Changing how consumers use a field or API (eg: `bool` to `*bool`) is a breaking change and waits for a major release
- For unversioned services, discuss any breaking change before making it and lean towards backwards compatibility. Always communicate breaking changes to end-users
- Keep a CHANGELOG for every project and clearly label breaking entries (eg: `BREAKING:`). Leave a blank line before the previous version's heading
- Don't pin CI actions or dependencies to commit SHAs. Use version tags or version numbers instead (eg: `actions/checkout@v7`). When a scanner flags unpinned actions, leave those alerts as they are rather than pinning to SHAs to silence them
