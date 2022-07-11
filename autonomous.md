## Definition
To be able to act independently

## Notes 

**Autonomic vs. Autonomous**

The distinction between **autonomic** and **autonomous* computing, is critical to understanding why SSI using **autonomic** self-certifying identifiers can provide end-to-end verifiability required for distributed systems vs. ODIC **autonomous** identifiers, which are centralized (with identity providers).

An autonomic system is like he breathing which takes place whether you consciously choose to breathe or not. Breathing continues whether you are asleep or unconscious. So you can override the "hardwired/default" behaviour, but the default behaviour will resume once you stop directly thinking about it.

An Autonomous system that is not autonomic requires constant attention (such as OIDC AuthN/Z) and does not have a default behaviour that will verify identity without (identity) controller input.

So autonomic and autonomous are both self-governing, but the difference is guaranteed default behaviour for trust level actions (such as validation/verification) for autonomic systems, but always subject to controller direction for non-autonomic autonomous systems.

Autonomic means a self-governing system (without requiring outside control to operate, including (key, scoped) behaviour guaranteed to not allow outside control, including verification and possibly others), where autonomous merely means independent (which allows outside control/overrides and does not necessarily have default (guaranteed) default behaviour for verifiability, etc.).

* **Autonomic** identifier management (verifiability in particular) is required for distributed identity management.

The bottom line is trust:

- An autonomic identifier control can be relied on for consistent behaviour for key behaviours. For use in SSI in a decentralized system, autonomic behaviour must be "observable" (verifiable) to be trusted.
- An independent/autonomous control, with no guaranteed non-overridable/autonomic behaviour for vital functions does not provide the same level of trust. Observability is not guaranteed.

An essential point here is that how an identifier is controlled is not a requirement for interoperability (e.g. SSI/OIDC), but interoperability does NOT mean that the same level of trust exists for identities from SSI vs. OIDC.

OIDC can create its own identifiers and interoperate on exchanging Verifiable Credentials, including with SSI systems. However, that does not mean that OAuth/OIDC, which does not use autonomic components like identifiers, issuers/holders/verifiers checks and balances using autonomic identifiers and related aspects, deserves the same level of trust as SSI and the ToIP stack.

Side note: OIDC has become the de-facto Federated Identity mechanism, but it is primarily a centralized vs. decentralized identifier approach. <ins>OIDC SIOP and the adoption of VCs provide organizations with a graceful migration path to decentralization via SSI.</ins>

A gating factor for SSI (that has been realized in multi-blockchain trust domains) is that it is very difficult to move between (effectively centralized) trust domains unless identifiers have a high degree of (autonomic) autonomy.

To achieve decentralization, the properties of a decentralized identifier are that they have the properties and verifiability (and autonomic behaviour) to cross trust domains.

Key finding: *the Tech Arch Spec needs to define a glossary/terms that define the key aspects of SSI identity, including required autonomic behaviour.*

Key observation: *not all DID methods (API sets) support autonomic identifiers*.

What distinguishes SSI/Decentralized Identity is defining autonomy at the (holder as controller) level. That the implementation of the identifier internals supports the autonomy of the controller (holder) of the identifier.

The issue here is "loci/locus of control".

## See Also
- [autonomy](https://github.com/trustoverip/tswg/wiki/autonomy)
- [autonomic](https://github.com/trustoverip/tswg/wiki/autonomic)
- [identifier vs identity](https://github.com/trustoverip/tswg/wiki/identifier-vs-identity)

