Developer guide to release JReliability

1. Ensure a clean working dir
`git status`
Should be clean.
2. Ensure all test work
`./gradlew check`
3. Ensure that everything is pushed
`git push`
4. Set version in gradle.properties according to [Semantic Versioning](http://semver.org/)
5. Tag version
`git tag v1.0.0 -a`
6. Upload to Maven Central
`./gradlew upload`
7. Check and release on Maven Central
8. Push tag to github
`git push origin v1.0.0`
