# Coding Standards

One of the things that you will encounter in most companies is a company or team wide set of coding standards. You may hear a lot about self documenting code, but most code you write for a company is going to have to meet some minimum level of compliance. These are some general guides and tips for JavaScript

Important note: I am wide open to amending the rules. These are suggestions to start with and we can implement or modify them as we go.

## Formatting

At least initially we will be using `prettier` as it seems to be the modern standard. Each repository should have a format config kept locally (don't rely solely on VS Code or npm package) to insure consistency between developers. I'm setting several rules by default, and will explain why. I suggest we always start a repo with a common/shared config file for better consistency across projects/environments.

- `arrowParens: 'avoid'` -> unless we're using typescript I think a single argument function should not need parenthesis
- `jsxSingleQuote: true` & `singleQuote: true` -> I believe single quotes read better and believe they should always be single even in JSX
- `tabWidth: 4` -> allows for more readable indentation
- `useTabs: true` -> I like whitespace indicators in my code and prefer to differentiate tabs and spaces

## Linting

At least initially we will use `esLint` as it seems to be the modern standard. I'm suggesting something super basic to begin with (extending `recommended` and `plugin/jest-recommended`) to have some simple rules. I do think a worthwhile rule to try implementing would be the `complexity` rule; this will enforce some abstraction and separation of complex logic into hopefully more understandable code. I also strongly believe we should set a `maxLines` rule (250 or less).
If we are regularly disabling rules let's talk about changing them in the config. I think as a long shot goal, it would be a cool improvement project to write, publish, and extend our own plugin. I suggest we always start a repo with a common/shared config file for better consistency across projects/environments.

## Testing

At least initially we will use `jest` as it seems to be the modern standard. I have about a year of experience being forced to test my code, and I highly recommend it. That said, I'm definitely open to better testing practices! I think one of the more helpful tools is a coverage map (`--coverage`). This will add a file that shows which lines of a file are "covered" by a test. This gives us some direction about functionality that may not be as stable.

## JSDoc

If you aren't already familiar, check out [JSDoc](https://devhints.io/jsdoc) for a descriptive comment style that VS Code and other IDE's will add to code hints.

## Typescript

I'm a big fan of typescript, and would be happy to help you implement it and help you learn more about it in any of the projects.

## File Structure

My suggestion (and I try to enforce on any of my repos) is that the core of the app should be served from a root level folder (typically `src`). This allows us to separate our code from non-app related files like `node_modules`, `LICENSE`, `.gitignore` and any other config files. There should always be an `index` file in directories so that the whole directory can be imported/required. If a module is exporting more than one export, then each export should probably be stored within their own respective folders.

"Ideal" File Tree

```
project_name/
→ node_modules/
→ .eslintrc
→ .gitignore
→ .prettierrc
→ LICENSE
→ package.json
→ README.md
→ yarn.lock
→ src/ → all app related code
→→ index.js → starts the app, consumes any other modules needed to function
→→ client/
→→→ index.js → exports whole api/front end for `src/index`
→→ api/
→→→ index.js → exports whole api/back end for `src/index`
→→→ controllers/ → works similarly to `routes`
→→→ models/ → works similarly to `routes`
→→→ routes/
→→→→ index.js → exports all routes in a way that `src/api/index` can just use
→→→→ apiRoutes/
→→→→→ index.js → exports all apiRoutes
→→→→→ data/
→→→→→→ index.js → exports all dataRoutes
→→→→→ user/
→→→→→→ index.js → exports all userRoutes
→→→→ viewRoutes/
→→→→→ index.js → exports all viewRoutes
```

## General JavaScript

### Naming

The general goal is that when you name something, a teammate should be able to read the code and get a general idea of what is going on (what is a function doing or what does a variable represent). For casing, we should be using `camelCase`, unless you are naming a `class` or React Component, in which case they should be in `PascalCase`.

### Functions

You should always aim to abstract reused logic to a function to be used. Recommend using object arguments so that order is irrelevant. I personally like to write a mostly functional programming style using a library called `ramda`. I highly recommend it and am happy to help implement/teach it if there is interest.

```javascript
function bad(so, many, params) {
  // each param has to be referenced in order
}
function good({ params }) {
  // params can be referenced in any order or omitted when unnecessary
}
```

### Asynchronous Code

Suggest using async/await over .then/.catch. Can use tryCatch blocks to handle errors.

### Conditions

Use a variable with a descriptive name to capture the condition. Booleans should always be named in a way that can be answered as true

```javascript
if ((allTheThings && thoseOtherThings) || someUnrelatedThings) {
  // hard to read and gets uglier as we add more
}
const isBothAAndBOrC =
  (a && b) || c;
if (isBothAAndBOrC) {
  // condition is encapsulated and reusable if the condition should have other effects
}
```