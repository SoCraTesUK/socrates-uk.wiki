# test && commit || revert (TCR)

Reading:
* Kent Beck's introduction: https://medium.com/@kentbeck_7670/test-commit-revert-870bbd756864
* Some more thinking by Thomas Deniffel: https://medium.com/@tdeniffel/test-commit-revert-questions-answered-ddf012a1af97
* (please add more reading material here!)

## Howto

Create a script for your TCR cycle and test both branches before starting! For gradle + git, it could be something like:

`./gradlew test && git commit -am working || git reset -- hard`

Adapt to your environment as needed.

Alternatively, you can use the Limited WIP IntelliJ plugin: https://plugins.jetbrains.com/plugin/7655-limited-wip