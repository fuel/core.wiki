This is not to say there'll necessarily be a 1.2 but this keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.2.

### System changes

(empty)

### Security related

* Security::htmlentities() now defaults to use ENT_QUOTES instead of ENT_COMPAT as flag. This is configurable in the second argument for the method and the default can be overwritten in config as `security.htmlentities_flags`.

### Specific classes

(empty)

### Packages

(empty)