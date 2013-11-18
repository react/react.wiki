## Ideas

- Cookbook general format: https://gist.github.com/chenglou/6431330. Not definitive. I prefer only three sections: problem, solution, and notes. Cookbook entries should be short and concise.

- Github-flavored markdown. Soft line break, except in code snippets, where the limit should be at 80 chars.

- Code snippet format: it's easily copy-pastable if every code snippet is standalone and includes the jsx pragma and the `renderComponent(<Component/>, mountNode)`. Shouldn't be too much of an overhead since the snippets stay small. `mountNode`, just like on the front page, is the agreed upon DOM node on which to mount the example snippets.

- Snippet editor: same syntax highlighting than the docs pages. Live. Would be nice to have a reset button.

- Comment section: is there gonna be one for each cookbook entry? Initially I'm imagining each entry as a separate doc page.

- There are also "did you know that…" entries that are just overly formal to be put into cookbook format. We either ignore that or (really gutsy here) write everything that way and screw the Q&A format. Personally I tend toward the "did you know" format simply because not all tips are questions, but all questions can be tips. Will try with a few more entries before going further on this.

- Versioning: each entry should have a React version attached to it to indicate to the reader whether the tip still applies or not. Deleting them isn't much of an option.

## Jekyll-related

- (Not for now) currently, the markdown entries contain the Jekyll header. In the future, maybe dynamically generate them since the entries would be cleaner. The header entries to take care of are:
  - ID. Could be generated using file name.
  - Title.
  - Layout. It'll always be `docs` (?).
  - Permalink. Use ID.
  - Prev/Next article link: can be generated dynamically.

- When generating the HTML result from the mds, it'd be nice to extract the script blocks right from the mds and turn them into live editors. Currently the js source used by the editor is separated from the entries for easier HTML generation, but this makes reading offline extremely inconvenient, as the reader would need to juggle between files. ([Grunt task in progress for this](https://github.com/mcsheffrey/react/tree/feat-generate-live-examples))

## (Almost) final thoughts on the Q&A vs tip format
Here's the [Q&A format](https://github.com/mcsheffrey/react/blob/feat-documentation-cookbook/docs/cookbook/cb-04-self-closing-tag.md) and its [tip](https://github.com/mcsheffrey/react/blob/feat-documentation-cookbook/docs/cookbook/cb-04-self-closing-tag%20tip.md) counterpart.

@mcsheffrey and I have been testing both format in parallel for each entry since the beginning. Surprisingly, the question-solution-discussion format lost to the tip format. Here are the reasons.

First, lots of times, it's actually hard to come up with a suitable problem to ask. For example, the above entry's problem was "You're getting a parsing error (unexpected token) from JSX". This formulation really doesn't describe anything and defeats the initial purpose of having a concise problem to present. Additionally, some entries don't actually start with a problem. They belong to the category "did you know you could do that?". This doesn't fit the problem-solution-discussion format, and starting a whole new category of docs entries just for these feels heavy.

Second, the entries are, without exception, shorter in the tip format. The one above is so short and concise that it fits into a tweet. This opens up whole new possibilities; the entries can be flipped through within a few minutes, thus saving a ton of googling and stackoverflowing. @spicyj had the great idea of incorporating cookbook urls into React console warnings. A new work flow would thus be: write `render`, see invariant error in console, follow the link and arrive at the tip, see the one-line explanation, then go back coding. Very neat in our opinion.

Third, we list the entries using their title, which happens to describe the problem really well already, and the latter is often just a repetition of the title for the sake of respecting the format. Don't get us wrong: there's still a question-answer flow in cookbook tips; it's just implicit and less constrained.

Both formats are in the cookbook. Before merging them in, we'd like to settle down on a single one.

## Entries

Like the previous idea mentioned, currently each entry will have the QA format _and_ the tip format for comparison purposes.

https://github.com/mcsheffrey/react/tree/feat-documentation-cookbook/docs/cookbook

- √ Introduction (needs review)
- √ inline style 
- √ ternary expression in jsx 
- √ self-closing tag 
- √ nested `{}` in JSX 
- √ `style` prop values can directly use numbers instead of postfixing them with 'px' 
- √ `props.children` not returning an array for a single child (misleading length access) 
- √ controlled form `value` of `undefined` treated as uncontrolled 
- √ `componentWillReceiveProps` not triggered after mounting 
- √ using `this.props` in `getInitialState` as anti-pattern
- √ integrate DOM events
- √ load initial data via ajax
- √ JSX {false} behaviour
- post on dangerouslySetInnerHTML (In progress @mcsheffrey)
- `render` can only return one node (counter examples and how to solve them)
- connecting React to libraries which modify the DOM (we considered a jQuery fadeIn example but that didn't make sense because we want people to use React-transitions)
- break up `render` in multiple parts (@chenglou)
- new white space rule
- difference between blank `setState()` and `forceUpdate()` (latter skips `shouldComponentUpdate`)
- `ReactTransitionGroup` only animates direct children
- scroll position (@vjeux)
- adding properties directly on the component (e.g. `this.interval`)
- bind/curry arguments in `render` (https://github.com/facebook/react/issues/542)
- mixing shared object when initially declared (@chenglou)
