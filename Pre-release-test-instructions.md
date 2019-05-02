> The last step in a Pull Request is to verify that a new **feat**ure or defect **fix** really works. :smile:

## How to create a _local_ Node.js distribution (package) and test it

Artifact repositories like NPM and JFrog ("OneArtifactory") store the Node.js distributions as `*.tgz` "bundles. So whenever you run `npm install cold-blooded-module`, the Node Package Manager sends a request to an artifact registry, which responds by downloading a bundled file (in this case `cold-blooded-module.tgz`).

### npm-pack

`npm pack` lets you do the same thing on your local machine. And, instead of requesting a package using HTTPS, you can request a local package with a physical file path, e.g.:

```shell
npm i /path/to/your/local/npm/pack/distribution.tgz
```

## Verifying a Node.js distribution locally, step-by-step

1.  **Clone the repo**

    ```shell
    git clone https://github.com/commonality/archetypes-rules.git && cd archetypes-rules/
    ```

1.  **Checkout the branch you want to test**.

    ```shell
    git checkout feat-archetype-rules
    ```

1.  **Install** dependencies

    ```shell
    npm install && npm rebuild
    ```

1.  **Remove any old builds**

    ```shell
    rm -rf *.tgz
    ```

1.  "Build" it (we're really running `rollupjs` to create a minified distribution that only includes `production` dedependencies).

    ```shell
    npm run bundle
    ```

1.  **Package** it

    ```shell
    npm pack
    ```

1.  **Copy** the full path to the packaged module

    ```shell
    # This works on MacOS (bash); dunno about PowerShell
    echo "$(pwd)/$(ls *.tgz)" | pbcopy
    ```

1.  **Create another directory** somewhere else on your hard-drive:

    ```shell
    mkdir -p /path/to/temp/test/directory/ && cd $_
    ```

1.  **Initialize with npm** (press <kbd>return</kbd> to accept all defaults, since this is a throwaway validation):

    ```shell
    npm init
    ```

1.  **Install your local package** with npm

    ```shell
    npm i /path/to/local/repo/commonality/archetypes-rules/archetypes-rules-0.0.0.tgz
    ```

1.  **Start a Node.js REPL**

    ```shell
    node
    ```

1. Import/`require` the **archetypes-rules** module

    ```shell
    const archetypesRules = require('archetypes-rules')
    ```

1. Try stuff out!