## Least Privilege 

TODO

## Defense in Depth

TODO

## Fail securely

TODO (Fail-safe Defaults)

## Open Design

TODO (No security by obscurity // Kerckhoff's Principle)

## Detect and Record

TODO

## Don't trust

TODO (Be Reluctant to Trust //  Trust but verify)

## Keep It Simple

TODO

## Secure the Weakest Link

TODO

## Decomposition

TODO Compartmentalization

## Separation of Privilege

TODO

## Use secure defaults

TODO

## Don't invent security technology 
Also known as: Do not reinvent the wheel

Even using security technology correctly is hard (e.g., [crypto](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)), correctly implementing them is even harder. Apart from crypto, this applies to other technologies like parsers, unparsers, data formats, and protocols as well. 

If you don't follow this principle, then you have to ensure:
- implement the security technology correctly. This is highly complex due to subtle details hidden by programming languages. 

Notes: maintain, fix bug, detailed knowledge necessary

## Don't trust your supply chain
(Use mainstream technology like OpenAPI for REST)