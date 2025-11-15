This page describes future plans for the validator.

* [implemented in v0.1.11] Support smaller float and int types. When encoutered during reflection processing, a default min and max value should be created based on the size of the item. For example, int8 would be -128:127. These can be overridden by tag or explicit rules as needed.

* [implemented in v0.1.8] Support for maps of validators. Currently, a map only verifies that the key values are acceptable. It should be extended to support the map value type as the validator's Basetype and should examine all values in the map for valid values.
