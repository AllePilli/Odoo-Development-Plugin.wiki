In Odoo development every module needs a `__manifest__.py` file that contains specific information about that module. This action allows users to create new manifest files from the project tree toolwindow by right-clicking on a directory.

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/37111e03-7830-430f-a20a-fd7d9b7fc218)

This opens a dialog window in which some boilerplate information about the manifest file is requested.

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/1ea27d14-246c-4d96-9e98-a6252addc7eb)

The field names correspond to the keys in the manifest file. Leaving the values blank will result in blank values in the manifest file. **Important !** the module name and version field both have following default values when left blank:

- Module name: "Module Name"
- Version: "1.0"

The dialog also provides functionality for custom license fields by choosing 'Other' in the dropdown selection.

---

Following pictures show how the dialog fields correspond to the values in the generated manifest file

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/fc60e17e-08f8-4b23-9e0e-320c21daf4a7)

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/a69836f1-269b-4988-baa0-218b6eff6648)

---

The manifest file is built using a template, this template can be found in **Settings &rarr; Editor &rarr; File and Code Templates** under the **Other** tab. This template can be edited by the user.

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/364ce433-4b55-4569-9c28-9390257385ef)

