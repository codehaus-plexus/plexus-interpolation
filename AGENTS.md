# AGENTS.md for plexus-interpolation

Follow the [Plexus guide](https://github.com/codehaus-plexus/.github/blob/master/CONTRIBUTING.md). Keep one concern per PR. Show the failing and passing regression test. Discuss public API changes on the issue first. Report vulnerabilities privately.

- `StringSearchInterpolator`, `RegexBasedInterpolator` and `MultiDelimiterStringSearchInterpolator` implement the same logic separately. When you fix one, check the other two: the answer-cache bug fixed in the first by #17 needed #88 for the others.
- Several value sources exist twice under the same class name, in `interpolation` and in `interpolation.fixed`. Check the twin of the one you change.
- `src/main/java9/module-info.java` exports only `org.codehaus.plexus.interpolation`, while the OSGi manifest exports every package. Exporting another package widens the public API.
- A build on JDK 8 leaves the module descriptor out, so check changes to it on JDK 9 or later.

