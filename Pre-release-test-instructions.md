> <img alt="Package" height="70" src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/package.svg" width="70" valign="bottom"> The last step in a Pull Request is to verify that a new **feat**ure or defect **fix** really works. :smile:

## How to create a _local_ Node.js distribution (package) and test it

Artifact repositories like NPM and JFrog ("OneArtifactory") store the Node.js distributions as `*.tgz` "bundles. So whenever you run `npm install cold-blooded-module`, the Node Package Manager sends a request to an artifact registry, which responds by downloading a bundled file (in this case `cold-blooded-module.tgz`).

### npm-pack

`npm pack` lets you do the same thing on your local machine. And, instead of requesting a package using HTTPS, you can request a local package with a physical file path, e.g.:

```shell
npm i /path/to/your/local/npm/pack/distribution.tgz
```

## Step-by-step: how to verify a _local_ Node.js distribution

> <img alt="Terminal" height="50" src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/terminal.svg" width="50" valign="bottom"> **Run the following instructions in a Terminal (command-line interface).**

1.  **Clone the repo**

    ```shell
    git clone https://github.com/commonality/archetypes-rules.git
    cd archetypes-rules/
    ```

1.  **Checkout the topic branch you want to test**.

    ```shell
    # Example feature branch
    git checkout 10-feat-extend-object-variable
    ```

1.  "**Build**" the **distribution package**. 

    _Run:_

    ```shell
    npm run bundle
    ```

    _Sample output:_

    The last line will output the **absolute path to the package**, e.g.:

    ```shell
    Package location:

    /path/to/local/repo/archetypes-rules/archetypes-rules-1.1.0.tgz
    ```

    ---

    <details><summary><em>Click/tap to view full <code>npm pack</code> output...</em></summary><blockquote><p>

    ```shell
    npm notice 
    npm notice 📦  archetypes-rules@1.1.0
    npm notice === Tarball Contents === 
    npm notice 10.4kB package.json                                                
    npm notice 5.6kB  CHANGELOG.md                                                
    npm notice 1.1kB  LICENSE                                                     
    npm notice 28.5kB README.md                                                   
    npm notice 1.2kB  lib/env-config.js                                           
    npm notice 6.1kB  lib/factory/.DS_Store                                       
    npm notice 100B   lib/factory/config/default-file-options.js                  
    npm notice 2.7kB  lib/factory/factory.js                                      
    npm notice 6.1kB  lib/factory/helpers/.DS_Store                               
    npm notice 282B   lib/factory/helpers/assign-type-to.js                       
    npm notice 414B   lib/factory/helpers/create-from-file.js                     
    npm notice 152B   lib/factory/helpers/create-from-object.js                   
    npm notice 1.1kB  lib/factory/helpers/load-by-type.js                         
    npm notice 753B   lib/factory/helpers/load-rule-context-from-object.js        
    npm notice 935B   lib/factory/helpers/load-rule-elements.js                   
    npm notice 336B   lib/factory/helpers/load-rule-from-object.js                
    npm notice 385B   lib/factory/helpers/load-rule-override-from-object.js       
    npm notice 628B   lib/factory/helpers/load-rule-set-from-object.js            
    npm notice 624B   lib/helpers/any-type-predicate.js                           
    npm notice 294B   lib/helpers/assign-type-to.js                               
    npm notice 313B   lib/helpers/create-rule-element-name.js                     
    npm notice 192B   lib/helpers/define-property-length.js                       
    npm notice 1.8kB  lib/index.js                                                
    npm notice 266B   lib/invalid-rule-element-error.js                           
    npm notice 309B   lib/operator/operator-type.js                               
    npm notice 1.1kB  lib/operator/operator.js                                    
    npm notice 334B   lib/operator/valid-operators.json                           
    npm notice 1.3kB  lib/proposition/proposition.js                              
    npm notice 95B    lib/rule-context/fact.js                                    
    npm notice 220B   lib/rule-context/helpers/get-name.js                        
    npm notice 3.4kB  lib/rule-context/rule-context.js                            
    npm notice 510B   lib/rule-element.js                                         
    npm notice 154B   lib/rule-override/helpers/default-rule-override-options.js  
    npm notice 452B   lib/rule-override/helpers/format.js                         
    npm notice 416B   lib/rule-override/helpers/reduce-properties-to-string.js    
    npm notice 1.3kB  lib/rule-override/rule-override.js                          
    npm notice 941B   lib/rule-set/rule-set.js                                    
    npm notice 841B   lib/rule/activity-rule.js                                   
    npm notice 406B   lib/rule/helpers/invoke-predicate.js                        
    npm notice 369B   lib/rule/helpers/is-proposition-or-variable.js              
    npm notice 375B   lib/rule/helpers/override-rule.js                           
    npm notice 123B   lib/rule/helpers/pop-pair-from.js                           
    npm notice 191B   lib/rule/helpers/process-operator.js                        
    npm notice 112B   lib/rule/helpers/process-rule-element.js                    
    npm notice 773B   lib/rule/helpers/process.js                                 
    npm notice 3.3kB  lib/rule/rule.js                                            
    npm notice 544B   lib/type-inspector/helpers/assign-type-inspection-methods.js
    npm notice 208B   lib/type-inspector/helpers/create-method-name-from.js       
    npm notice 189B   lib/type-inspector/helpers/get-type-predicate.js            
    npm notice 241B   lib/type-inspector/helpers/is-type-of.js                    
    npm notice 229B   lib/type-inspector/helpers/is-type.js                       
    npm notice 263B   lib/type-inspector/helpers/is-value-type-of.js              
    npm notice 110B   lib/type-inspector/helpers/type-map.js                      
    npm notice 208B   lib/type-inspector/helpers/type-of.js                       
    npm notice 1.0kB  lib/type-inspector/helpers/types.json                       
    npm notice 224B   lib/type-inspector/helpers/value-type-of.js                 
    npm notice 630B   lib/type-inspector/type-inspector.js                        
    npm notice 3.0kB  lib/variable/array-variable.js                              
    npm notice 491B   lib/variable/date-variable.js                               
    npm notice 368B   lib/variable/error-variable.js                              
    npm notice 1.4kB  lib/variable/helpers/create-variable-by-inference.js        
    npm notice 446B   lib/variable/helpers/get-null-variable-or-reference.js      
    npm notice 262B   lib/variable/helpers/is-type-null-variable.js               
    npm notice 339B   lib/variable/helpers/is-variable.js                         
    npm notice 1.5kB  lib/variable/helpers/null-variable-type.js                  
    npm notice 159B   lib/variable/helpers/validate-type.js                       
    npm notice 340B   lib/variable/map-variable.js                                
    npm notice 344B   lib/variable/number-variable.js                             
    npm notice 348B   lib/variable/object-variable.js                             
    npm notice 340B   lib/variable/set-variable.js                                
    npm notice 3.4kB  lib/variable/string-variable.js                             
    npm notice 208B   lib/variable/symbol-variable.js                             
    npm notice 504B   lib/variable/variable-factory.js                            
    npm notice 2.8kB  lib/variable/variable.js                                    
    npm notice 360B   lib/variable/weak-map-variable.js                           
    npm notice 360B   lib/variable/weak-set-variable.js                           
    npm notice === Tarball Details === 
    npm notice name:          archetypes-rules                        
    npm notice version:       1.1.0                                   
    npm notice filename:      archetypes-rules-1.1.0.tgz              
    npm notice package size:  23.7 kB                                 
    npm notice unpacked size: 108.2 kB                                
    npm notice shasum:        1801cfc4080848337697e60b5c96dac186b3377a
    npm notice integrity:     sha512-4n0xEO+m8Ocau[...]ZkHQNihvliyYg==
    npm notice total files:   76                                      
    npm notice 
    archetypes-rules-1.1.0.tgz
    Package location:

    /path/to/local/repo/archetypes-rules/archetypes-rules-1.1.0.tgz
    ```

    </p></blockquote></details>

    ---


1.  **Copy** the full path to the packaged module

    ```shell
    # This works on MacOS (bash); dunno about PowerShell
    echo "$(pwd)/$(ls *.tgz)" | pbcopy
    ```

1.  **Create another directory** somewhere else on your hard-drive:

    ```shell
    mkdir -p /path/to/temp/test/directory/ && cd $_
    ```

1.  **Initialize with npm** (the <kbd>--yes</kbd> argument accepts all defaults):

    ```shell
    npm init --yes
    ```

1.  **Install your local package** with npm

    ```shell
    npm i /path/to/local/repo/archetypes-rules/archetypes-rules-1.1.0.tgz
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

<!-- Do not remove this line or anything under it. -->

[octicon-link-external]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/link-external.svg
[octicon-terminal]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/terminal.svg
