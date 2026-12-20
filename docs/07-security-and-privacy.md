# 7. Security and privacy

## What never goes into an AI tool

- **Customer data.** Use sample data while you build. Real data comes in once the feature is decided and you have checked how the tool handles it.
- **Keys and passwords.** They belong in your environment settings or a secrets manager, never in a prompt or in the code.

## Check what your AI tool does with your data

Before you start, read the data settings of the tool you use: does it train on your input, how long does it keep it, where is it stored?

- For regulated work (health, finance, children), use a business plan or API terms that exclude training and give you a data processing agreement.
- For the most sensitive data, consider an open-weight model you host yourself, or a model offered inside your own cloud account.

## Your intellectual property

Everything you give an AI tool is, technically, accessible to its provider. Contractual promises not to train on your data are real but are promises, not technical guarantees.

For most early-stage startups the speed advantage outweighs that risk. The exception is a startup whose value lies in highly sensitive data or research. There, keep the core out of third-party tools or host the model yourself.

## Supply chain

- Let Dependabot propose package updates, and read what they change.
- Before adding a new package the AI suggests, check that it exists and is maintained. Models sometimes invent package names, and attackers register them.
- Read skills and scripts from others before you run them.

Work through [checklists/security-and-privacy.md](../checklists/security-and-privacy.md) before you go live, and again every quarter.
