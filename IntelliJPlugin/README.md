# Hubitat Development

An IntelliJ plugin for writing Hubitat Elevation apps, drivers, and libraries in Groovy:

- **Upload code to your hub** directly from IDE
- **New file templates** for Hubitat apps and drivers.
- **API documentation** for Hubitat methods and properties in Quick Documentation and hover popups.
- **Code completion and resolution** for the Hubitat API

This is **version 2** of the plugin, which retains copmatiblity with version 1 but adds many new features, detailed below,
including multi-hub support, configuration via UI instead of comment header (comment header still supported), and code
completion and Quick Documentation support. Existing v1 users can add the new plugin and remove the old one (recommended),
or keep both if desired.

## Requirements

- IntelliJ IDEA 2025.3 or later
- IntelliJ Groovy plugin installed

Additionally:
- A Hubitat hub running platform 2.5.2 or later and configured for use by the plugin in IntelliJ settings is recommended
- A project SDK (JDK) is recommended (will help standard types like `String` and `Map` resolve)
- A Groovy library is recommended, ideally Groovy 2.4.21 (will help `@Field` transofrms and Groovy methods like `each` resolve).
  If missing, the plugin will display a banner suggesting adding one by automatically downlooading one from Maven Central. If a Hubitat file's module has none, the plugin shows a banner that adds
  Groovy 2.4.21 from Maven Central with one click (or add one in **File | Project Structure | Libraries**).

## Installation

To install the plugin ZIP"

- In IntelliJ, open **Settings | Plugins**, select the gear icon, choose **Install Plugin from Disk…**, and select the
  plugin ZIP file.

## Setting up hub

Open **Settings | Tools | Hubitat Development** and add your hub. The hub IP address is mandatory, but other fields are
optional. Fields are:

- **Host/IP Address**: the hub's address, optionally with a port (default 8080 for HTTP, 8443 for HTTPS).
- **Description**: an optional label (shown on this page and in upload status messages in IDE)
- **Enable** (checkbox in the list of hubs): files are uploaded to enabled/checked hub(s) only; docs are also retrieved from the first enabled hub.

Other options:
- **Use HTTPS**: forces HTTPS instead of HTTP
- **Ignore SSL/TLS errors**: likely necessary if using self-signed cert and forcing HTTPS
- **Hub login security enabled?**: enable if Hub Login Security is enabled in your hub Settings (username and password required)

**Create app, driver, or library code on hub if not found**: makes an upload create a new app, driver, or library on the hub when no
existing code matches (see below). Otherwise, will fail if no match found.

## Creating apps and drivers

The new file templates allow easy creation of an app or driver. Right-click a folder in the Project view and
choose **New | Hubitat File** (or **File | New | Hubitat File**), then pick the type of file to create and enter a name.
The name becomes the file name and the `definition(name: …)`, but either can be changed after the fact; the namespace and author are
set to your system username as a default but can also be changed. These will be selected for editing (you'll see a rectangular outline
in the IDE) and can be tabbed through for easy editing after creating the file.

The default templates may include commented-out examples (inputs, capabilities, `subscribe`) to show where code often goes.
Templates can be edited from **Settings | Editor | File and Code Templates** (the **Files** tab, listed as
*Hubitat App* and *Hubitat Driver*).

## Uploading code

With a Hubitat app, driver, or library open, choose **Tools | Post Hubitat Code to Hub**, or right-click in the editor
and choose the same action. The action appears only for Hubitat code, and is also available through **Find Action**
(Ctrl+Shift+A/Cmd+Shift+A by default).

The code is uploaded to every hub with **Enable** checked. On each hub, the plugin updates the existing app, driver, or
library with the same **name** and **namespace** (from `definition(...)` or `library(...)`), or creates it if the
create option above is on. A progress window will appear after starting the upload, showing progress for the hub(s) and
the final result.

To make the hub upload easier to access, you may wish to add one of the following:

- **Toolbar button**: right-click the main toolbar, choose **Customize Toolbar…**, and add *Post Hubitat Code to Hub*.
- **Keyboard shortcut**: **Settings | Keymap**, search for *Post Hubitat Code*.

### Comment block

Unlike v1, v2 of the plugin attempts to automatically detect type (app, driver, or library), name, and namespace
for uploading and will use hub(s) configured in plugin settings. However, the v2 plugin is backwards compatible
with the v1-style comment header in code, which will override any configured v2 plugin settings and auto-detection
if present.

Example of v1-style header:

```groovy
// hubitat start
// hub: 192.168.1.20      <- upload only to this hub
// type: device           <- app, device (or driver), or library; detected from the code when omitted
// id: 123                <- code ID on the hub; skips the name/namespace lookup
// hubitat end
```

All keys are optional. Text after `<-` on a line is ignored. When `hub:` names a hub from Settings, its configured
HTTPS and login settings will be used.

This feature is included for v1 compatibility. It is suggested to use v2 features (i.e., plugin settings and auto-detection)
instead, although there are no plans to remove this feature.

## API documentation, completion, and resolution

The plugin reads the hub-provided developer documentation (requires platform 2.5.2 or later), similar to that accessible
to you as an end user from the **API Documentation** link in the sidebar (when developer tools are enabled on your hub).
This documentation is cached by the plugin and will remain available after the intial fetch even when the hub is offline.
Cached documentation remains available while the hub is offline. This allows:

- **Quick Documentation** (hover, F1, or Ctrl+J/Ctrl+Q or matching keymap) on Hubitat methods and properties shows
  all overloads with description, parameters, and examples. External link opens the entry in the hub's API documentation page.
- **Completion and resolution**: Hubitat methods and properties resolve like ordinary code instead of being marked unknown.
- **Helper classes**: documented `hubitat.helper` classes support imports, class-name completion with auto-import,
  static calls, inherited members, typed return values, and Quick Documentation. This includes TuyaHelper and helper
  interfaces. Real project or library classes take precedence over catalog classes. Older catalogs omit modifiers;
  their helper methods are available through both class and instance receivers. Explicit `isStatic` metadata is honored.
- **Script context**: apps and drivers see their own available, built-in methods (e.g., `subscribe` in apps).
- **Typed objects**: members are offered only when an object's type is known: Hubitat objects such as `log`,
  `location`, and `device`, values returned by documented methods, and declared types. For event handlers, declare the
  parameter type, for example `import com.hubitat.hub.domain.Event` and `def switchHandler(Event evt)`.
- **Settings from `input`**: `input "sw", "capability.switch"` (or `input name: "sw", type: …`) makes `sw` a script
  variable, typed when the input type makes it certain: devices (`DeviceWrapper`, or `DeviceWrapperList` with
  `multiple: true`), `bool` (Boolean), `number` (Long), `decimal` (Double), `enum`/`mode` (String, or List with
  `multiple: true`), and text types (String). Capability devices also accept that capability's commands, such as
  `sw.on()`. Ctrl+click (Cmd+click) on `sw` goes to its `input` line. `settings.sw` has the same type and members
  (names built at runtime, such as `settings."${name}"`, are not typed).
- **Map keys**: inside calls such as `input(`, `section(`, `sendEvent(`, and `httpGet(`, completion offers the documented
  keys, with their types; required keys are marked.
- **`#include`**: `#include namespace.name` attempts to find file in project file whose `library(namespace: …, name: …)`
  matches (open a folder, or add more folders under **File | Project Structure | Modules | Add Content
  Root**). The library's methods and `@Field` variables then resolve in the including app or driver, with completion
  and Ctrl+click (Cmd+click). On the `#include` line, Ctrl+click opens the library, and completion offers the project's
  libraries. A library not found in any project files is a weak warning only; the plugin will not check for or download
  copies of library from hub, so create or update libraries yourself as needed. If multiple files declare matching library namespace
  and name, nothing will be resolved until you choose one with **Choose file for library** (Alt+Enter, or Option+Return, on the line).
  The choice is saved in `.idea/hubitat.xml` and can be undone with **Forget chosen file for library** on the same line or by
  deleting the entry there.
- **Methods the hub calls** are not reported as unused: `installed`, `updated`, and `uninstalled`; `appButtonHandler` and
  `deviceDeleted` in apps; `parse`, commands of declared capabilities and `command "name"` declarations, and `initialize`
  with `capability "Initialize"` in drivers; and methods named in a string passed to a call in the same file, such as
  `runIn(60, "refresh")`, `subscribe(sw, "switch", "switchHandler")`, or `page(name: "mainPage")`.

### Future features that may be implemented

Some features are currently not implemented but may be in the future:

- Inside a library, methods defined by the apps or drivers including it are not resolved (reverse is if library found)
- Untyped event handler parameters are not recognized as events (declare `Event` as shown above).
- `settings["name"]` is not typed (use `settings.name` or `name`).
- Strings such as `capability "Switch"` and protocol chains such as `zwave.switchBinaryV1…` do not yet have documentation.
- Hubitat class names, such as `com.hubitat.hub.domain.Event` in imports or Z-Wave command classes in `zwaveEvent`
  parameters, may not resolve.
