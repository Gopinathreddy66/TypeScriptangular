---
title: Legacy Browser Utilities Basics
---
# Overview of Legacy Browser Utilities

Legacy Browser Utilities in the Browser package provide essential compatibility support for older browsers that lack modern JavaScript features. These utilities ensure that Angular applications can run reliably on legacy platforms by bridging gaps in native browser capabilities.

# Purpose of Legacy Browser Utilities

The primary purpose of these utilities is to enable Angular's core functionalities, particularly those relying on Zone.js, to function correctly in environments where native support is limited or absent. They achieve this by supplying polyfills and patches that address shortcomings in legacy browsers.

# How Legacy Browser Utilities Operate

These utilities detect specific browser limitations and apply targeted fixes to overcome them. For example, they patch event handling mechanisms by leveraging property descriptors to override or enhance event properties such as 'onclick'. This approach ensures that asynchronous operations are properly intercepted and managed by Zone.js, which is critical for Angular's change detection system.

# Key Areas Addressed by the Utilities

The utilities focus on resolving issues related to event handling, property descriptors, and element registration. These areas are often problematic in legacy browsers, and the utilities' patches ensure consistent behavior across different environments.

# Impact on Angular Applications

By applying these utilities, Angular maintains consistent asynchronous behavior and reliable change detection even on outdated browsers. This consistency is vital for delivering a seamless user experience regardless of the browser's native capabilities.

# Usage Example

A practical example of these utilities in action is the patching of event handlers via property descriptors. The code attempts to use the 'onclick' property to determine if patching is feasible, thereby maintaining uniform event behavior across browsers that do not fully support modern JavaScript event APIs.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBVHlwZVNjcmlwdGFuZ3VsYXIlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="TypeScriptangular"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
