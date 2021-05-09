# Migrating to 0.9

A lot changed in 0.9. Some huge features were implemented, but doing so required rewriting most of the library from the ground up. Some classes/methods are gone, some are refactored, some are renamed. I tried to ease the pain by providing old values/aliases as deprecated versions of themselves, but coverage isn't 100%.

## XML/JSON Renames and Refactors

- All of the `XML`-prefixed classes and type aliases now use `Xml` as the prefix instead. The old aliases are available but deprecated.
  - `XMLParser` renamed to `XmlParser`
  - `XMLTransformer` renamed to `XmlTransformer
  - `XMLSplitter` renamed to `XmlSplitter`
  - `XMLContextMatcher` renamed to `XmlContextMatcher`
- `SingleElementContextMatcher` renamed to `ElemContextMatcher`
- Most of the `XML*` and `Json*` classes are now only type aliases; their member methods have been moved to `*Ops` implicit classes defined in the respective `xml` and `json` package objects.
- The "companion" objects for `XMLParser` and `XMLSplitter` no longer exist. The functionality from those objects has moved to implicit classes that wrap the new `ParserApplyWithBoundInput` and `SplitterApplyWithBoundInput` classes, which are intermediate objects that you get from `Parser.apply[In]` and `Splitter.apply[In]` respectively. At a source level, it should be pretty much the same as before, aside from the XML->Xml rename (i.e. you still call `XmlParser.forText`).
- The `xml` and `json` package objects are now the only source of implicits that you used to be able to import individually from objects like `Implicits` or `ContextMatcherSyntax`. The scaladoc for those packages breaks things down into categories so it should be relatively easy to follow when reading the docs.
- `XMLSplitter#asText` renamed to `text`. `asText` is still available, but deprecated.
- Removed the `first`, `firstOption`, `firstNotNull`, `asListOf` helpers from the Splitter classes. They existed as a convenience which allowed you to express "how many" of the substreams you wanted to consume, before attaching a parser to those substreams. This ended up being confusing since it allowed you to do the same thing in multiple ways, without really removing any meaningful amount of boilerplate. If you had code like `XMLSplitter(...).first.as[T]`, rearrange it to `Splitter.xml(...).as[T].parseFirst`.
- `XmlParser.forMandatoryAttribute` is still available, but now there's a shorter alternative alias: `XmlParser.attr`.


- Transformer's `parseForeach` renamed to `parseTap`
- Transformer's `parseFirstOption` renamed to `parseFirstOpt`
- Transformer's `parallel` renamed to `merge`
- Transformer's `parallelEither` renamed to `mergeEither`
- Transformer's `parseWith` renamed to `into`.
  - Removed the `parseWith` signature that took a "debug name"
- Transformer's `sink` renamed to `drain`
- Some of the less-common Transformer member methods have been removed in favor of using `.through(Transformer.thatKindOfMethod)`
  - `.drop(n)` becomes `.through(Transformer.drop(n))`
  - `.dropWhile(f)` becomes `.through(Transformer.dropWhile(f))`
  - `.take(n)` becomes `.through(Transformer.take(n))`
  - `.takeWhile(f)` becomes `.through(Transformer.takeWhile(f))`
  - `.withSideEffect(f)` becomes `.through(Transformer.tap(f))`
- Transformer's `flatten` removed (from both the trait and the companion object). Use `mapFlatten(identity)` instead
- Transformer's `wrapSafe` and `unwrapSafe` are removed (from both the trait and the companion object). Catching errors should be the responsibility of the underlying Parser, not the Transformer.
- Transformer's `transform` method now only accepts an `Iterator[In]` instead of a `ConsumableLike[*, In]`. Opening and closing the underlying iterator is not the Transformer's responsibility. You can use the "parser backend" to obtain an Iterator wrapped in a Resource, e.g. `JavaxSource.syncIO.iteratorResource(source)`
- `Transformer.parallel` removed from the companion object; use the `merge` member method on Transformer instead
- `Transformer.parallelEither` removed removed from the companion object; use the `mergeEither` member method on Transformer instead
- `Transformer.sideEffect` renamed to `Transformer.tap`
