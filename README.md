# example-kotlin

[![view-action-graph](https://img.shields.io/github/actions/workflow/status/actionforge/example-kotlin/workflow.yml?label=View%20Action%20Graph)](https://app.actionforge.dev/github/actionforge/example-kotlin/main/.github/workflows/graphs/build.act)

A simple Hello World app in Kotlin, built using an [Actionforge](https://actionforge.dev) graph as the CI/CD pipeline.

## Run

```bash
kotlinc Main.kt -include-runtime -d hello-world.jar
java -jar hello-world.jar
```

## Graph

The build pipeline is defined as an Actionforge graph in [`.github/workflows/graphs/build.act`](.github/workflows/graphs/build.act):

```
checkout -> run (kotlinc Main.kt -include-runtime -d build/hello-world.jar) -> upload-artifact (build/)
```

It runs on every push to `main`, on pull requests, and on manual dispatch.
