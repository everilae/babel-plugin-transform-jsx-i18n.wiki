Current implementation leaves formatting numbers, currency, dates and times, and the like to the application. It would be beneficial to offer a sane default mechanism.

The current format function that handles replacing inline expressions in JSX is crude. It just substitutes placeholders with string representations of evaluated expressions. Tools such as [Intl MessageFormat](https://github.com/yahoo/intl-messageformat) offer richer (and standard) formatting options, but are problematic due to the way that child elements are handled.

If formatting is applied to the whole message first, then the "Message Mini-Language" parser has to cache AST for each message variation separately:

    // Given 'Hello [1:{name}]'
    'Hello [1:World]'
    // and
    'Hello [1:Jupiter]'
    // would produce separate AST

Expressions could also produce reserved tokens in strings, which would break parsing:

    format('Hello [1:{name}]', { name: '[2:Bobby' })

This could possibly be mitigated with automated escaping, if the expression evaluates to a string and contains reserved tokens.