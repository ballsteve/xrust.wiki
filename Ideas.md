# Ideas for [χrust](Home)

## Implement EXSLT

EXSLT is a set of extensions for XSLT. It started to plug gaps in Version 1 XSLT, but subsequent versions of XSLT have mostly filled in those features. As such, implementing EXSLT is a low priority.

However, due to the separation of semantics from syntax in χrust, once the underlying feature has been implemented then EXSLT is simply a mapping from the the syntax to the desired functionality, so it would be cheap to support.

## Traits

Version 0.30 of χrust uses traits to separate the XPath, XSLT and evaluator modules from the tree implementation. This is done in a polymorphic manner, using dynamic trait objects. The upside is that this allows different concrete types for trees to be used: e.g. a roxmltree tree may be used to read the XSL stylesheet, a libxml tree may be used for the primary source document and a json tree may be created as the result tree. The downside is that this incurs a runtime performance penalty.

The alternative is to make the library monomorphic, i.e. only one concrete type is allowed at compile-time, so there is no runtime penalty. This would mean that the same tree implementation must be used at all times. After looking at serde, this might be possible by defining macros and compiler directives: e.g. #[derive(XPath, XSLT)]

## Interpreted vs Compiled

Not a particularly new idea: instead of interpreting an XSL stylesheet at runtime, compile the stylesheet into an executable.

