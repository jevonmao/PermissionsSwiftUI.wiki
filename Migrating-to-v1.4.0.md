**Please follow this migration guide to fully upgrade your code base to the newest v1.4.0**

# New APIs
### `ConfigStore`
`ConfigStore` is a data store-only structure used to contain configurable settings. 

Before v1.4.0, configurable properties used to change the behavior of PermissionsSwiftUI can be changed with properties of `PermissionStore`.
For example:
```Swift
var model = PermissionStore()
model.restrictModalDismissal = false
model.restrictAlertDismissal = false
```
**Now, the v1.4.0 version introduces the `ConfigStore` structure**

Configurations such as `restrictDismissal` now reside in the `ConfigStore` struct, accessible from the `PermissionStore`.
For example: 
```Swift
var model = PermissionStore()
model.configStore.restrictDismissal = true
```
### `PermissionComponentsStore`
Before v1.4.0, permission components can be changed with properties of `PermissionStore`.
For example:
```Swift
var model = PermissionStore()
model.cameraPermission = .init(imageIcon: AnyView, title: String, description: String)
```
Configurations such as `cameraPermission` are now considered a permission component, thus accessible in the `permissionComponentsStore` property from the `PermissionStore`.
For example:
```Swift
var model = PermissionStore()
model.permissionComponentsStore.cameraPermission = .init(imageIcon: AnyView, title: String, description: String)
```

# Deprecated APIs
### Simplified Configuration Properties
> If you are not using `JMModal` or `JMAlert` by passing in a data model, you can ignore this section.
Certain properties in the `PermissionStore` data storage model have been deprecated. You may still use them, but they might become obsolete or removed in a future version.

For example, `restrictModalDismissal` is now simply `restrictDismissal`. `autoCheckModalAuth` is now `autoCheckAuth`.etc

### Miscellaneous
All the properties related to the configuration and customization of PermissionsSwiftUI will show as `deprecated` in Xcode. There is now a slightly different way to access those properties. Please read the section above for more details.


