## Block Versioning 

- We don't want specific block versioning
- We want all blocks versioning

## Dependency Injection and Hooks 

- Obfuscate the hook and not follow the rule of hooks with `useFusionContext` being passed in as `fusionContext`
- As a short-term, injected variables can have `use` starting @jackhowa @joe
- Create an addon for fake packages. Fusion-addon that is is in reality a global variable. Changing the aliases on the fly. 
- Look at other library use of dependencies here, like gatsby
