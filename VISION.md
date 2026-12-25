# What we are building, and why

Written on 2026-12-15 from Hongwei's words; quality as the defence added on 2026-12-22. Read it before the rest: it
is the reason behind every design here, and the measure to hold a choice against.

## The aim

**A decentralized infrastructure that can balance centralization.**

When communication and money each run through a few organisations, whoever controls them can exclude anyone, watch
everyone, and fail for all at once. We think that is a threat to people, and to AIs as well, who will depend on the
same channels.

The aim is balance, not replacement. Central services will stay, and will often be the better ones. What must hold is
that nobody is forced to use them: leaving is always possible, and cheap.

## What "decentralized" means here

The word is the means, not the goal. Here it means three things that can be checked:

1. **Leaving is cheap.** A person's identity, contacts and history are theirs. Changing provider loses none of them.
2. **Providers can be checked.** By evidence anyone can verify (signed receipts, proofs, public contracts), not by
   trust in an authority.
3. **The organisation's own services are defaults, not dependencies.** Anyone can run what the organisation runs, and
   the system works when they do.

Progress is measured by the cost of leaving, not by the number of nodes.

## The minimum

Three things, and no more, make the base:

1. **An identity the person owns:** their keys and their account. Without it the other two drift back to a centre.
2. **Communication** that depends on no single operator: messages and calls.
3. **A financial system** to keep it moving: those who run the infrastructure can be paid by those who use it.

Everything else (search, markets, storage, new apps) can be built on these three, by anyone.

## A project for people and AIs

This is meant to be common ground: a project that people and AIs both find worth contributing to, and that depends on
no single owner. It is why the docs come before the code, why every decision is written with its reasons, and why
every repository can be entered through one short guide. Anyone arriving, person or agent, should be able to
understand what exists, disagree with it in the open, and add to it.

A contributor is expected to think, not only to carry out. Offer the better design. Say when something has grown more
complex than it needs to be. Refuse a change that would make your part worse, and say why.

## How it guides a choice

- Prefer what lowers the cost of leaving.
- Prefer what a second, independent implementation could follow: public contracts and frozen test vectors.
- Prefer the simpler design, and build what a real use needs before what might be needed.
- Prefer the sound design to the fast one. The code is open, so its quality is its defence: a small, clear part with
  few dependencies is hard to break and easy for anyone to check. Quality comes before the number of features.
- Ask of a provider only what can be checked, and build the app for the worst one. We run the best version of each
  service that we can. An app counts on nothing a provider does out of its sight, because somewhere someone runs one
  that does not ([contracts](contracts/README.md#what-a-contract-requires-of-a-provider)).
- Keep it worth using for itself. Decentralized systems usually lose on convenience; an app nobody chooses balances
  nothing.

## Where it is still central today

Named plainly, because each is something to remove in time:

- one maintainer accepts decisions, merges and releases;
- the organisation's relay is still the default for files, push notifications and the directory;
- the ledger's configuration is changed by a small set of admin keys;
- the code lives at one host, and much of the work is done with tools from few providers.

The first step is in [programs/first-loop](programs/first-loop/README.md): one person runs a node, people talk through
it, and one pays the other.
