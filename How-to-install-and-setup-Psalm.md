# Psalm

https://psalm.dev or https://github.com/vimeo/psalm

## Installation

```sh
composer require vimeo/psalm --dev
```

After installation, Psalm needs to be initialised. Refer to [their documentation](https://github.com/vimeo/psalm/blob/master/docs/running_psalm/installation.md) for full examples.

```sh
./vendor/bin/psalm --init
```

## CLI usage

```sh
./vendor/bin/psalm --report=psalm.json
```

We run Psalm from the project root but define project files within the `psalm.xml` file. We output the result to a JSON-file called `psalm.json`.

## GitLab CI/CD configuration

```yaml
Psalm:
  stage: Code quality
  allow_failure: true
  script:
    - ./vendor/bin/psalm --report=psalm.json
  artifacts:
    paths:
      - psalm.json
    when: always
```

Earlier in the configuration file you've defined the "Code quality" stage. Since quality assurance tools can fail we allow this job to fail to signal there are Psalm errors. We then run the aforementioned script and save the output. Since GitLab, by default, doesn't store it's artifacts on failure, we overrule it's setting by always uploading `psalm.json`.