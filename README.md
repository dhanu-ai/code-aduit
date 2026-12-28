# Better Coding Audit

A lean, signature-first audit skill for coding agents. Run it after a coding session to get high-leverage suggestions about:

- function contracts and readability;
- feature and user-scale evolution;
- resilience on critical paths;
- performance, with baseline-first benchmark evidence and honest projections.

It only suggests changes unless you explicitly ask it to apply them.

## Files

```text
.
├── SKILL.md
└── references/
    ├── signature-rubric.md
    ├── benchmark-guide.md
    └── sources.md
```

## Install for OpenCode

Copy or symlink this directory to a skill location:

```sh
# project-local
mkdir -p .opencode/skills
ln -s /path/to/better_coding .opencode/skills/better-coding

# or global
ln -s /path/to/better_coding ~/.config/opencode/skills/better-coding
```

Then ask the agent to audit the changes, for example:

```text
Use the better-coding audit on this session's changes. Suggest signature-level improvements only.
```

## Use

1. Finish the implementation and make the tests green.
2. Ask for an audit of the session's changes.
3. Review the ranked findings: each suggests a before/after signature, a migration path, and benchmark evidence for performance claims.
4. Ask to apply specific findings if you want them implemented and re-benchmarked.

The skill works best when run on the changed functions and their direct callers rather than the entire repository.
