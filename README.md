# cf-maven-action

GitHub Action to publish build artifacts to a [cf-maven](https://github.com/<your-org>/cf-maven) repository.

## Usage

```yaml
- uses: <your-org>/cf-maven-action@v1
  with:
    file: build/libs/mymod-1.0.0.jar
    target: com/example/mymod/1.0.0/mymod-1.0.0.jar
    repo-url: https://maven.example.com
    api-key: ${{ secrets.MAVEN_DEPLOY_TOKEN }}
```

## Inputs

| Input       | Required | Default                              | Description |
| ----------- | -------- | ------------------------------------ | ----------- |
| `file`      | Yes      | —                                    | Path to the local file |
| `target`    | Yes      | —                                    | Maven-layout destination path |
| `repo-url`  | No       | `https://your-instance.workers.dev`  | Base URL of the cf-maven instance |
| `api-key`   | Yes      | —                                    | API key (pass as a secret) |
| `checksums` | No       | `""`                                 | Additional checksums to upload client-side (e.g. `md5`) |

## Example: Publish JAR + POM

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: <your-org>/cf-maven-action@v1
        with:
          file: build/libs/mymod-1.0.0.jar
          target: com/example/mymod/1.0.0/mymod-1.0.0.jar
          repo-url: https://maven.example.com
          api-key: ${{ secrets.MAVEN_DEPLOY_TOKEN }}
      - uses: <your-org>/cf-maven-action@v1
        with:
          file: build/publications/mymod/pom-default.xml
          target: com/example/mymod/1.0.0/mymod-1.0.0.pom
          repo-url: https://maven.example.com
          api-key: ${{ secrets.MAVEN_DEPLOY_TOKEN }}
```

## License

MPL-2.0
