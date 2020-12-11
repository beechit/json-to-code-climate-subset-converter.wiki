# Phan

https://github.com/phan/phan

## Installation

```sh
composer require phan/phan --dev
```

After installation, Phan needs to be initialised. Refer to [their documentation](https://github.com/phan/phan/wiki/Getting-Started#creating-a-config-file) for full examples.

```sh
./vendor/bin/phan --init
```

A `.phan/config.php` file will be generated.

## CLI usage

```sh
./vendor/bin/phan --output-mode=json --output=phan.json
```

We run Phan from the project root and set the output mode to JSON. We output the result to a JSON-file called `phan.json`.

## GitLab CI/CD configuration

```yaml
Phan:
  stage: Code quality
  allow_failure: true
  script:
    - ./vendor/bin/phan --output-mode=json --output=phan.json
  artifacts:
    paths:
      - phan.json
    when: always
```

Earlier in the configuration file you've defined the "Code quality" stage. Since quality assurance tools can fail we allow this job to fail to signal there are Phan errors. We then run the aforementioned script and save the output. Since GitLab, by default, doesn't store it's artifacts on failure, we overrule it's setting by always uploading `phan.json`.