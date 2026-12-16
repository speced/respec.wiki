# Shorthands Cheat Sheet

Similar to markdown, shorthands trigger special behavior in ReSpec. The most commonly used one you've likely seen is `[[Reference]]`. Shorthands save you time and work: you write _a lot less HTML_, and ReSpec does all the linking and error checking for you.

Each of these special character combinations, as well as what behavior they trigger, are detailed below.

Note: Only WebIDL identifiers are case sensitive.

| **Type**                                         | **Syntax**              | **Examples**                                          |
| ------------------------------------------------ | ----------------------- | ----------------------------------------------------- |
| [WebIDL](#webidl-shorthands)                     | `{{WebIDLThing}}`       | `{{PaymentRequest}}` <br> `{{PaymentRequest/show()}}` |
| [Concepts in specs](#concept-shorthands)         | `[=normal link=]`       | `[=queue a task=]`                                    |
| [Variable in an algorithm](#variable-shorthands) | `\|variable:Type\|`     | Let `\|p:Promise\|` be a new `{{Promise}}`            |
| [HTML/SVG elements](#element-shorthands)         | `[^element^]`           | `[^iframe^]`                                          |
| [Element attributes](#element-shorthands)        | `[^element/attribute^]` | `[^iframe/allow^]`                                    |
| [CDDL](#cddl-shorthands)                         | `{^type^}`              | `{^cddl-type^}` <br> `{^type/key^}`                   |
| [References](#reference-shorthands)              | `[[shortName]]`         | `[[RFC2119]]`                                         |
| [Expansions](#reference-shorthands)              | `[[[#some-id]]]`        | `[[[#example-2]]]` expands and links to `"Example 2"` |
| [Cross-spec sections](#cross-spec-section-links) | `[[[SPEC#id]]]` <br> `[[[SPEC#id\|alias]]]` | `[[[fetch#data-fetch]]]` &rarr; `"4.1 Fetching data"` <br> `[[[fetch#data-fetch\|the algorithm]]]` &rarr; `"the algorithm"` |

By design, we also share a lot of syntax with the [BikeShed](https://github.com/tabatkins/bikeshed/) document processor. This makes it easier for everyone in the standards community to edit ReSpec and BikeShed specifications.

## WebIDL {#webidl-shorthands}

WebIDL is a meta language that used to define Javascript APIs for Web browsers. Please see our [WebIDL Guide](WebIDL-Guide) or the [WebIDL spec](https://heycam.github.io/webidl) for more info.

To link to something in WebIDL, you need to know its `identifier`. An `identifier` is the name of the interface, dictionary, or enum.

For example, `{{PaymentRequest}}` links to the `PaymentRequest` interface.

You can link attributes, methods, or members by using the interface name, `/`, and the name of the thing you want to link to. For example, `{{PaymentRequest/show()}}` links to the `show()` operation of the `PaymentRequest` interface.

### Examples

| **Type**                                        | **Syntax**                                                              | **Examples**                                                               |
| ----------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Interface], [Dictionary], [Enum] or [IDL type] | `{{Identifier}}`                                                        | `{{PaymentRequest}}` <br> `{{unrestricted double}}` <br> `{{long long}}`   |
| [Attribute]                                     | `{{Identifier/attributeName}}`                                          | `{{PaymentRequest/id}}`                                                    |
| [Operation or Method]                           | `{{Identifier/methodName()}}` <br> `{{Identifier/methodName(someArg)}}` | `{{PaymentRequest/show()}}` <br> `{{PaymentRequest/show(detailsPromise)}}` |
| [Static Attribute]                              | `{{Identifier.attribute}}`                                              | `{{SomeInterface.someAttribute}}`                                          |
| [Static Operation or Static Method]             | `{{Identifier.methodName()}}` <br> `{{Identifier.methodName(arg)}}`     | `{{URL.createObjectURL()}}` <br> `{{URL.createObjectURL(obj)}}`            |
| [Enum Value]                                    | `{{Identifier/"value"}}`                                                | `{{PaymentComplete/"success"}}`                                            |
| [DOM Exception]                                 | `{{"Identifier"}}`                                                      | `{{"NotAllowedError"}}`                                                    |

### Forcing the link type

You rarely need to force a link type. ReSpec normally picks the right definition by itself. Add `!!type` only when one name matches more than one kind of definition, like an attribute and an event, and you want a specific kind.

For example, `{{ScreenOrientation/change!!event}}` links to the `change` event definition on `ScreenOrientation`.

You can use `attribute`, `const`, `dict-member`, or `event`. This works only on attribute-style member shorthands like `{{Interface/name!!type}}`. It does not work on method links or other IDL forms. If ReSpec does not know the value, it shows a warning and uses the default type.

### Aliasing methods

Warning: Aliasing is not recommended.

You can alias WebIDL method names if you think the original name is adding noise.

| **Input**                                                       | **Renders as**                                                                                                                                               |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `{{ Window/postMessage(message, options) }}`                    | <code>[postMessage](https://html.spec.whatwg.org/multipage/web-messaging.html#dom-window-postmessage-options)(<var>message</var>, <var>options</var>)</code> |
| `{{ Window/postMessage(message, options)\|postMessage(message) }}` | <code>[postMessage](https://html.spec.whatwg.org/multipage/web-messaging.html#dom-window-postmessage-options)(<var>message</var>)</code>                     |
| `{{ Window/postMessage(message, options)\|postMessage() }}`     | <code>[postMessage](https://html.spec.whatwg.org/multipage/web-messaging.html#dom-window-postmessage-options)()</code>                                       |
| `{{ Window/postMessage(message, options)\|postMessage }}`       | <code>[postMessage](https://html.spec.whatwg.org/multipage/web-messaging.html#dom-window-postmessage-options)()</code>                                       |

## Concepts {#concept-shorthands}

Concepts include: ideas, named algorithms, useful terms, and/or non-webIDL things that are defined in a spec.

Basically, "defined" means that a thing is within `<dfn>` tags. For example, `<dfn>success</dfn>` and `<dfn>the steps to make a great meal</dfn>` are defined concepts.

### Linking to concepts

The syntax is `[=concept you want to link to=]`. For example, `[=queue a task=]` and `[=fire an event=]`.

To link to a concept in another spec, you need to use the [xref](xref) configuration option, and simply cite the spec you want to link to:

```html "example": "Linking to concepts with xref and shorthands."
<p data-cite="HTML DOM">
  You can [=queue a task=] to [=fire an event=] named `"respec-is-amazing"`.
</p>
```

In the above, "queue a task" is defined in the HTML specification while "fire and event" is defined in the DOM specification.  

See [xref](xref) for more information.

### Plural Forms

ReSpec supports automatically linking to plural forms for simple nouns. Thus, `[=fruits=]` links to the singular concept of `fruit`, even across specs.

### Possessive forms

ReSpec also links terms ending in `'s` or `’s` to the base concept. For example, `[=fruit's=]` links to `fruit`.

### Aliasing concepts

Warning: Aliasing is not recommended.

Always try to adapt your text to a defined concept, and only use an alias if absolutely needed! This keeps specs consistent and keeps things easier to find across specs.

Having said that, sometimes `[=convoluted thing=]` might be confusing or not make sense in the context of your spec. In such cases, use a pipe `|` to "alias" a given concept into something that better fits the flow of your spec.

For example, with `[=convoluted thing|simpler thing=]`, `simpler thing` will be the text on your spec. It will link to `convoluted thing`.

Another reason is that the definition’s default name does not grammatically fit into your sentence. For example, your definition is `[=queue a task=]` but you are giving an example of "task queuing". Alias the concept with `[=queue a task|task queuing=]` (again, don't do this! fix your spec instead or talk to the other editors of the other spec to export a more sane definition 🙇‍♂️).

Use backticks inside an alias for code, like ``[=queue a task|the `queue a task` step=]``.

### Examples

| **Type**        | **Syntax**                                                           | **Examples**                     |
| --------------- | -------------------------------------------------------------------- | -------------------------------- |
| Concept         | `[=concept=]`                                                        | `[=queue a task=]`               |
| Aliased concept | `[=concept\|some alias=]` <br> `[=convoluted thing\|simpler thing=]` | `[=queue a task\|task queuing=]` |

### Scoped concepts

Just as WebIDL interfaces can have methods and attributes, concepts have a very specific relationship to each other.

For example, the definition of a `forEach()` method for a `list` behaves differently from the definition of `forEach()` method for a `map`: the former operates on a single item, while the letter operates on a key/value pair. To make the relationship clear, we would write `[=map/for each=]`, which is different to, say, `[=list/for each=]`.

To associate a concept with another concept, use `data-dfn-for` to indicate who or what owns the concept. This tells Respec who or what the concept is "for". See the example below:

```html "example": "Concepts scoped to other concepts."
A <dfn>car</dfn> has a <dfn data-dfn-for="car">engine</dfn>, which burns petroleum.
A <dfn>browser</dfn> has a <dfn data-dfn-for="browser">engine</dfn>, which burns
democracy.
```

### Examples

| **Type**          | **Syntax**                | **Examples**                                                            |
| ----------------- | ------------------------- | ----------------------------------------------------------------------- |
| Concept for thing | `[=concept/sub concept=]` | `[=list/for each=]` <br> `[=map/for each=]` <br> `[=Document/visible=]` |

## Variables in algorithms {#variable-shorthands}

The syntax is `|name|`, where `name` is the name of the variable.

```html "example": "Shorthand syntax for declaring a variable 'value'."
Let |value| be the {{DOMString}} "hello". ... If |value| is not "hello", then
do…
```

### Giving variables data types

Add `:` and the data type after the variable's name.

For example, `|value:DOMString|` tells Respec that the variable `value` is of type `{{DOMString}}`.

ReSpec tracks declared variables within algorithms, allowing users to click on them to have them highlighted.

This helps readers know where variables were declared and where they are used. If the variable has is type information, ReSpec also propagates this throughout an algorithm. When a reader hovers over a variable, Respec presents information about the variable's type ([see an example - GIF, 2.8MB](https://user-images.githubusercontent.com/8426945/74150174-5adf9f00-4c2f-11ea-82ee-d7c059a8f772.gif)).

### Examples

| **Type**                  | **Syntax**              | **Examples**          |
| ------------------------- | ----------------------- | --------------------- |
| Variable                  | `\|variable\|`          | `\|value\|`           |
| Variable with a data type | `\|variable:dataType\|` | `\|value:DOMString\|` |

## HTML/SVG Elements and attributes {#element-shorthands}

To reference HTML elements, use the following syntax: `[^tagname^]`. \* Here, the `tagname` is a valid HTML tag that is defined in the HTML spec or some other spec that defines the tag.

You can also link to particular content attributes of HTML elements by using a `/` after then tag name, followed by the name of the attribute you'd like to link to.

For example, `[^iframe/allow^]` links to the `allow` attribute for an iframe in the HTML spec.

### Examples

| **Type**                       | **Syntax**                     | **Examples**       |
| ------------------------------ | ------------------------------ | ------------------ |
| Element                        | `[^element^]`                  | `[^iframe^]`       |
| Element with Content Attribute | `[^element/contentAttribute^]` | `[^iframe/allow^]` |

For **global attributes** (like `class`, `id`, `style`), use `global` as the element name: `[^global/class^]`.

> **Tip:** Not sure of the right syntax? Search for the term at the [ReSpec xref search](https://respec.org/xref/) to find the correct identifier.

Note: To link to an IDL attribute on a HTML element's interface, which is different from an element attribute, you would do, for example `{{HTMLIframeElement/allow}}`.

## CDDL {#cddl-shorthands}

Use `{^type^}` to link to a CDDL type. Use `/` to link to a key or value inside that type.

### Examples

| **Type**   | **Syntax**         | **Examples**       |
| ---------- | ------------------ | ------------------ |
| CDDL type  | `{^type^}`         | `{^cddl-type^}`    |
| CDDL key   | `{^type/key^}`     | `{^type/key^}`     |
| CDDL value | `{^type/"value"^}` | `{^type/"value"^}` |

## Referencing other specifications {#reference-shorthands}

To reference another specification, just write `[[FOO]]` - where FOO is the short name or id of a specification. If you are don't know the the short name or id, please search for the spec at [SpecRef](https://specref.org).

### Examples

| **Type**                 | **Syntax**                    | **Examples**                                                                                                  |
| ------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Normal Reference         | `[[SHORTNAME]]`               | `[[HTML]]` <br> For your spec's short name, ReSpec shows plain text with no link or bibliography entry. |
| Expanded Reference       | `[[[SHORTNAME]]]`             | `[[[FULLSCREEN]]]` <br> is expanded and rendered as <br> `Full Screen API`                                     |
| Cross-spec section link  | `[[[SHORTNAME#id]]]`          | `[[[fetch#data-fetch]]]` <br> renders as a link to that section, with the section heading as text             |
| Informative spec         | `[[?SHORTNAME]]`              | Payments can be useful `[[?PAYMENT-REQUEST]]`.                                                                |
| Escaped reference        | `[[\anything]]`               | This is not a reference. It is `[[\something else]]`.                                                         |
| Inner-document expansion | `[[[#fragment]]]`             | `See [[[#installability-signals]]]` <br> is expanded and rendered as <br> `See § 2.6 Installability signals`. <br> Also expands `<dfn>` elements to their text. |
| Multi-page reference     | `[[SHORTNAME/page#fragment]]` | `[[SOMESPEC/foo.html#bar]]` <br> (**Not recommended**, use only if you really need it!)                       |

### Cross-spec section links {#cross-spec-section-links}

Use `[[[SPEC#id]]]` to link to a specific section of another spec. Unlike `[[[SPEC]]]` (which links to the whole spec by title), this builds a deep link to a numbered section and **fetches the actual heading text and section number** from the cross-spec headings API at [respec.org](https://respec.org/), so the link displays exactly like an in-document section reference.

```html "example": "Linking to a section of the Fetch Standard"
<p>Step 1 of [[[fetch#data-fetch]]] handles the network request.</p>
```

This expands to a link pointing at `https://fetch.spec.whatwg.org/#data-fetch`, with text drawn from that section's actual heading — for example, **§ 4.1 Fetching data**. The result reads like a single, coherent reference to the section across both specs.

ReSpec saves headings for 24 hours. If it cannot reach respec.org, it warns you and uses the spec title (like *Fetch Standard*). If it cannot get a heading, it uses the spec title with no warning. The link still works.

#### Aliasing the heading text

Warning: Aliasing is not recommended &mdash; the fetched heading text keeps your spec in sync with the target as it evolves. Only alias when the real heading doesn't fit your sentence grammatically.

Use a pipe `|` to override the displayed text:

```html "example": "Aliased cross-spec section link"
<p>The [[[fetch#data-fetch|data-fetch algorithm]]] runs first.</p>
```

The link still points at `https://fetch.spec.whatwg.org/#data-fetch`, but renders as *data-fetch algorithm* instead of the upstream heading. Note that an aliased link does not show the section number &mdash; if you want the secno, leave the alias off.

The same `|alias` syntax works for every `[[[...]]]` form: `[[[SPEC|alias]]]`, `[[[#id|alias]]]`, and `[[[SPEC#id|alias]]]`. Use backticks inside an alias for code, like ``[[[fetch#data-fetch|the `fetch` steps]]]``.

#### Normative and informative

The `!` and `?` prefixes work just like they do for `[[SPEC]]`:

| **Syntax**         | **Effect**                                                  |
| ------------------ | ----------------------------------------------------------- |
| `[[[SPEC#id]]]`    | Adds the spec to the bibliography with default classification (normative inside a normative section, informative inside an informative section). |
| `[[[!SPEC#id]]]`   | Forces the spec into the **normative** references.          |
| `[[[?SPEC#id]]]`   | Forces the spec into the **informative** references.        |

#### When to use this vs. other tools

| You want to&hellip;                                          | Use                                                              |
| ------------------------------------------------------------ | ---------------------------------------------------------------- |
| Link to a section of another spec, with the heading as text  | `[[[SPEC#id]]]`                                                  |
| Link to a section of another spec, with prose you write      | `<a data-cite="SPEC#id">your prose here</a>` &mdash; see [data-cite](data-cite) |
| Link to a defined **term** in another spec                   | `[=term=]` &mdash; see [Auto-linking external references](Auto-linking-external-references) |
| Link to a section **inside the current spec**                | `[[[#id]]]`                                                      |
| Cite a whole spec by its title                               | `[[[SPEC]]]`                                                     |

> **Tip:** The shortname is the same one you'd pass to `[[SPEC]]`. If you don't know it, search at [SpecRef](https://specref.org/). The fragment (`#id`) is the section's `id` attribute in the published spec — copy it from the section's permalink anchor.

[interface]: https://webidl.spec.whatwg.org/#idl-interfaces
[dictionary]: https://webidl.spec.whatwg.org/#dfn-dictionary
[enum]: https://webidl.spec.whatwg.org/#idl-enums
[idl type]: https://webidl.spec.whatwg.org/#idl-types
[attribute]: https://webidl.spec.whatwg.org/#idl-attributes
[operation or method]: https://webidl.spec.whatwg.org/#idl-operations
[static attribute]: https://webidl.spec.whatwg.org/#dfn-static-attribute
[static operation or static method]: https://webidl.spec.whatwg.org/#dfn-static-operation
[enum value]: https://webidl.spec.whatwg.org/#dfn-enumeration-value
[dom exception]: https://webidl.spec.whatwg.org/#idl-DOMException
