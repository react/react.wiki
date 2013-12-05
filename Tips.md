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

## Entries

Like the previous idea mentioned, currently each entry will have the QA format _and_ the tip format for comparison purposes.

https://github.com/mcsheffrey/react/tree/feat-documentation-cookbook/docs/cookbook

- √ Introduction (needs review)
- √ inline style 
- √ ternary expression in jsx 
- √ self-closing tag 
- √ maximum number of node to return (only 1) 
- √ `style` prop values can directly use numbers instead of postfixing them with 'px' 
- √ `props.children` not returning an array for a single child (misleading length access) 
- √ controlled form `value` of `undefined` treated as uncontrolled 
- √ `componentWillReceiveProps` not triggered after mounting 
- √ using `this.props` in `getInitialState` as anti-pattern
- √ integrate DOM events
- √ load initial data via ajax
- √ JSX {false} behaviour
- nested `{}` in JSX
- post on dangerouslySetInnerHTML (In progress @mcsheffrey)
- `render` can only return one node (counter examples and how to solve them)
- connecting React to libraries which modify the DOM (we considered a jQuery fadeIn example but that didn't make sense because we want people to use React-transitions)
- new white space rule
- `ReactTransitionGroup` only animates direct children
- scroll position (@vjeux)
- adding properties directly on the component (e.g. `this.interval`)
- bind/curry arguments in `render` (https://github.com/facebook/react/issues/542)
- mixing shared object when initially declared (@chenglou)
- `className` and `htmlFor`
- `console.log(event)` from event handler shows all properties are set to null — describe why is that
- difference between passed-in children and others
