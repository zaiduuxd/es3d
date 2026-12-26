# Support

Thanks for using es3d. This guide explains how to ask for help with the browser, npm and WebAssembly parts of the project and what details make a rendering or API problem easier to reproduce.

## Before opening an issue

- Read the guidance in [README.md](README.md) and the documentation in the `docs` directory.
- Search the existing issues to see whether the problem has already been reported.
- Reduce the problem to the smallest scene, model or code sample that still shows it.
- Check whether the problem occurs in a current browser with hardware acceleration enabled.

## Opening an issue

Open an issue in this repository and include:

- the es3d version or commit you used;
- whether you used the browser build, the npm package or a local checkout;
- your browser name and version, operating system and graphics hardware where relevant;
- a minimal code sample or a link to a reduced reproduction;
- the model format and approximate size, if loading a model triggers the problem;
- what you expected to render and what rendered instead;
- a screenshot or short recording for visual problems;
- relevant console errors or stack traces.

## Performance problems

Include the scene size, number of objects or vertices where known, frame rate, browser and graphics hardware. A reduced scene that still shows the slowdown is more useful than a full production project.

## Security problems

Do not open a public issue for a vulnerability. Contact the maintainer through a private channel listed on their GitHub profile and include only the details needed to reproduce the problem safely.
