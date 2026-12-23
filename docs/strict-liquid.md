# Strict Liquid

Themes were written for a forgiving Liquid parser. Where it did not understand part of a tag it skipped that part and carried on: a filter among the arguments of `render` was dropped, words after a finished value were ignored, a condition where one value belongs lost everything after its first value. The page rendered, often not as its author meant.

A strict parser refuses the whole file instead, and hosted theme platforms are moving every theme to one. `opensale check` lists what a strict parser refuses, and `opensale check --fix` rewrites the lines whose old meaning is certain.

```sh
opensale check ./my-theme          # list them, with the line each would become
opensale check ./my-theme --fix    # rewrite the certain ones
```

## What `check` reports

Each one has the kind `strict`, with its file, line and column, the reason, and the tag or output as written:

```
snippets/card.liquid:12:3
  line 12: a strict parser refuses a filter in `render`: filters only run in an output, `assign` and `echo`
  was: {% render 'image', image: image, alt: image.alt | escape %}
  now: {% render 'image', image: image, alt: image.alt %}
  what to do: Run `opensale check --fix` to write it as it already runs. The page stays the same. The filter never ran. To have it run, assign the filtered value to a variable on the line before and pass the variable.
```

`now:` is there when `--fix` would rewrite the line. A `strict` issue is a `warning`: the page renders here. `--no-strict` leaves them out of the report.

It reads the tags whose grammar is public: `{{ }}`, `assign`, `echo`, `capture`, `if`, `elsif`, `unless`, `case`, `when`, `for`, `tablerow`, `cycle`, `increment`, `decrement`, `render` and `include`, in tags and inside `{% liquid %}`. Comments, `raw` and the `schema`, `javascript`, `stylesheet` and `doc` blocks are skipped.

| What is written | Why it is refused | With `--fix` |
|---|---|---|
| `{% render 'image', alt: image.alt \| escape %}` | A filter in `render` or `include`. Filters only run in an output, `assign` and `echo`. | `{% render 'image', alt: image.alt %}` |
| `{% render 'card', show: settings.x or settings.y %}` | A condition as an argument. An argument takes one value. | `{% render 'card', show: settings.x %}` |
| `{% render 'icon' with style: 'lock' %}` | `with` takes one value, not a name and a value. | `{% render 'icon' with style, style: 'lock' %}` |
| `{% render 'card', product, collection %}` | Arguments with no name. | `{% render 'card' %}` |
| `{% render 'icon', style: %}` | An argument with no value. | `{% render 'icon' %}` |
| `{% assign x = settings.y or settings.z %}` | A condition where one value belongs. Conditions only work in `if`, `elsif` and `unless`. | `{% assign x = settings.y %}` |
| `{{ product.title \| upcase junk }}` | Words after a finished value or filter. | `{{ product.title \| upcase }}` |
| `{% if a && b %}`, `{% if a \|\| b %}` | Conditions are joined with `and` and `or`. | `{% if a %}` |
| `{% if a and (b or c) %}` | Parentheses only write a range, such as `(1..3)`. | `{% if a and b or c %}` |
| `{% when 'a' and b %}` | `when` takes values, joined by `,` or `or`. | `{% when 'a' %}` |
| `when 550 # small`, in `{% liquid %}` | A comment must be on a line of its own. | `when 550`, then `# small` on the next line |
| `{% capture 'label' %}` | `capture` takes a plain name. | `{% capture label %}` |
| `{% for p in products limit:3 junk %}` | `for` takes `reversed`, `limit:` and `offset:` only. | `{% for p in products limit: 3 %}` |
| `{% assign found = [key] %}` | A name in square brackets with no object in front of it. | left alone |
| `{% when => 550 %}`, `{% if a = b %}` | A character that means nothing there. | left alone |

## What `--fix` writes

Every rewrite is the line **as the forgiving parser already ran it**: the parts it skipped are taken out, and nothing is added. That is why `alt: image.alt | escape` becomes `alt: image.alt` and not an `assign` with the filter: the filter never ran, so running it now would change the page (text escaped twice, for one). If you want what the line seems to say, write it yourself:

```liquid
{% assign alt_text = image.alt | escape %}
{% render 'image', image: image, alt: alt_text %}
```

For each line it prints where it is, how it was, how it is now, and whether the page can change:

```
snippets/card.liquid:12:3
  rewritten: a strict parser refuses a filter in `render`: filters only run in an output, `assign` and `echo`
  was: {% render 'image', image: image, alt: image.alt | escape %}
  now: {% render 'image', image: image, alt: image.alt %}
  output: the same, it is written as it already ran

1 line rewritten in 1 file
104 files checked, 0 issues
```

- **`output: the same`**: this engine read the old line exactly as the new one.
- **`output: can change`**: this engine read the old line another way than the parser themes were written for. The new line reads the same on both, so the page here becomes what the theme showed where it came from. One difference accounts for most of these: this engine works out `a or b` in an output. Look at the pages those lines are on.

A line is rewritten only when all of this holds, and is otherwise left exactly as it is:

- what the forgiving parser took from it can be written down in full;
- a strict parser accepts the new line and takes the same from it;
- outside quotes it holds only plain ASCII characters, which every parser reads alike;
- this engine can parse the new line, and the file as a whole still parses.

A tag written over several lines stays on several lines. A comment that followed a tag inside `{% liquid %}` moves to the line below it. Nothing else in the file is touched, and running `--fix` again changes nothing.

Left alone, because the old meaning is not certain or cannot be written without changing it: a bare bracket such as `[key]` (put the object in front, as in `product[key]`, or use a variable), a stray `=` or `=>`, a number written like `1.2.3`, and `tablerow`, `cycle`, `increment` and `decrement` with words they do not take.

## In CI

```yaml
- run: npx opensale check . --format github
```

`--format github` prints one annotation for each issue, placed on its file and line in the pull request, and exits with status 1 when there are any. `--format json` (or `--json`) prints one document; a `strict` issue carries three more fields:

| Field | |
|---|---|
| `source` | The tag or output as written. |
| `rewrite` | The same as `--fix` would write it, or `null` when it is left alone. |
| `outputChanges` | `true` when the page can change, `false` when it stays the same, `null` with no rewrite. |

With `--fix`, the document also has `fixed`: the `files` that were rewritten and the `fixes`, each with `file`, `line`, `column`, `reason`, `was`, `now` and `outputChanges`.

From code, `checkTheme(dir, { strict: true })` returns the same issues and `fixTheme(dir)` makes the rewrites (`fixTheme(dir, { write: false })` only lists them). `checkTheme(dir)` without the option leaves `strict` issues out.

## How it was checked, and its limits

- The grammar here was compared with the open-source reference parser in its strictest mode on 200,000 tags and outputs: every one taken from 25 published themes, and those same lines with mistakes put in. It refused what the reference refused and nothing else, apart from `{% render block %}`, which the hosted platform takes for app blocks and the open parser does not.
- Each of the 107,000 rewrites among them was compared too: what the reference's forgiving mode takes from the old line is what its strictest mode takes from the new one.
- The 25 published themes themselves hold nothing a strict parser refuses.
- The hosted platform's own tags (`section`, `sections`, `form`, `paginate`, `style`, `content_for`, `layout`) are not checked: their strict grammar is not public.
- Whether a hosted platform's parser agrees with the open-source one in every case cannot be seen from outside. Upload a copy of the theme to be sure.
