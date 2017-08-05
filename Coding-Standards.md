# GeoFeatures2 Coding Standards

New code added to an existing file must follow the predominant style of that file. All new code must follow the current standards listed here. The goal of these standards is consistency and readability of the code base, even though there may be many different authors.

## Libraries

GeoFeatures2 relies only on pure Swift – no third party libraries are to be used, including Foundation. Be careful to replace `import Foundation` with `import Swift` when creating new files in Xcode.

## Comments

Any code that is of `public` scope must have comments following Apple's [Markup Formatting Reference][COMM-1].

### Callouts

When commenting a method with [callouts](https://developer.apple.com/library/ios/documentation/Xcode/Reference/xcode_markup_formatting_ref/Attention.html) – return value, parameters, throws, etc. – the callout should be lowercased preceded by a dash and a single space.

Example:
```
- precondition: The "outerRing" must be oriented clockwise
``` 

[COMM-1]: https://developer.apple.com/library/ios/documentation/Xcode/Reference/xcode_markup_formatting_ref/index.html#//apple_ref/doc/uid/TP40016497-CH2-SW1

## Unit Tests

Code submitted to must be covered by unit tests, otherwise, your pull request will not be approved.

See [Unit Test Requirements](https://github.com/tonystone/geofeatures2/wiki/Unit-Test-Requirements).

## Contributions

### Pull Requests

1. Fork the [GeoFeatures2 repository][PR-1].
2. Create your feature branch: `git checkout -b my-new-feature`.
3. Commit your changes: `git commit -am 'A concise description of your commit'`.
4. Push your changes upstream: `git push origin my-new-feature`.
5. Submit a pull request.

[PR-1]: https://github.com/tonystone/geofeatures2