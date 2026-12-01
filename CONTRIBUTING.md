# Contributing

We welcome contributions to aas-package3-typescript, which is part of the [Eclipse AAS Core Works](https://projects.eclipse.org/projects/dt.aascw) project.

## Eclipse Contributor Agreement

Before your contribution can be accepted, you must electronically sign the
[Eclipse Contributor Agreement (ECA)](https://www.eclipse.org/legal/ECA.php).
To do so, create an [Eclipse Foundation account](https://accounts.eclipse.org/user/register)
with the same email address you use for your git commits, and sign the ECA from your account page.
The `eclipsefdn/eca` check on each pull request verifies this.

## Security Issues

Do not report vulnerabilities through public issues; see [SECURITY.md](SECURITY.md).

Please see the docs in [doc/contributing](doc/contributing/intro.md) for detailed guidance on workflow, style, testing, CI, and releasing.

## Quick Summary

1. Fork the repository (or create a feature branch if you are a member)
2. Implement your changes
3. Run checks locally:

   ```bash
   npm ci
   npm run typecheck
   npm run lint
   npm test
   ```

4. Commit with clear messages
5. Open a pull request

## Questions

Open an issue if you want to discuss a change before implementing it.
