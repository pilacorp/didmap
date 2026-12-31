# DIDMAP

IDs for organisations, businesses and items are currently spread across centralised systems, which lack a common standard for connecting with each other and do not directly support signing and verifying digital documents. Decentralized Identifiers (DIDs) allow signing and verification through shared open standards, but anyone can create one, so a valid signature alone does not prove the signer's legal identity.

DIDMAP is an open-source toolkit that links existing IDs to DIDs. ID authorities integrate it into their current systems to verify the legal representative and control of the DID key, then issue a Verifiable Credential (VC) confirming the link. The VC follows the UN/CEFACT Digital Identity Anchor specification so that third parties can verify it independently, and it is revoked and reissued when the ID, key or organisation details change.

The project delivers a shared core, connectors for organisation IDs and domain names, a connector design for item IDs, a verification tool, a sample admin site and a test suite. DIDMAP helps reuse existing infrastructure and improves interoperability through open standards, without changing existing IDs.

![DIDMAP system architecture](docs/system-architecture.svg)
