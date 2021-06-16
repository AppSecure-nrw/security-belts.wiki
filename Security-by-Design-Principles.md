## Least Privilege 

TODO

## Defense in Depth

TODO

## Fail Securely

TODO (Fail-safe Defaults)

*Fail Securely* means whenever an error occurs in your software do not leak internal information and return into a state where the system is good to serve the next request.

When implementing this principle:

- Disable all debug output in production that is useful during development.
- Configure middleware like application servers to not return version numbers, stacktrace, and technical error messages.
- When receiving a malformed HTTP request, reject it rather than guessing the intended content.

## No Security by Obscurity

TODO (Open Design // Kerckhoff's Principle)

## Detect and Record

TODO

## Don't Trust

TODO (Be Reluctant to Trust //  Trust but verify)

## Keep It Simple

TODO

## Secure the Weakest Link

TODO

## Decomposition

TODO Compartmentalization

## Separation of Privilege

TODO

## Use Secure Defaults

TODO

## Don't Reinvent the Wheel

Also known as: Don't Invent Security Technology 

Even using security technology correctly is hard (e.g., [crypto](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)), correctly implementing them is even harder. Apart from crypto, this applies to other technologies like parsers, unparsers, data formats, and protocols as well. 

If you don't follow this principle, then you have to ensure:
- implement the security technology correctly. This is highly complex due to subtle details hidden by programming languages. 

Notes: maintain, fix bug, detailed knowledge necessary

## Don't Trust Your Supply Chain

(Use mainstream technology like OpenAPI for REST)