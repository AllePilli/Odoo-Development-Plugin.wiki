Odoo specific run configurations have been created as an ease of life feature. These run configurations are like wrappers around the standard python run configurations but their UI has been customized to fit Odoo development. A simple example can be seen in the picture below (this is not final, new fields will be added in the future and some UI components will even change):

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/920cdc1e-22e1-48ec-8108-d3dd6a25efda)

**Tip:** some fields like the 'odoo-bin path' and addons paths do not change often. To account for this you could add default values for these fields in the configuration template:

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/69bdb97a-12a7-4c90-a168-f91f6de44712)

Choose the Odoo run configuration template and choose/fill in the default field values. The next time you create an Odoo run configuration these default values will have already been filled in.

# Global Run Type Chooser

The run type chooser is available in the main toolbar next to the run configuration chooser. This component provides a shortcut to change the run type of the current selected run configuration. The run type chooser will only be available when the current run configuration is an Odoo run configuration. The reasoning behind this component is the fact that while developing in the Odoo framework you frequently have to switch between the 'init' and 'update' run types, while the rest of the runconfiguration stays the same. The run type chooser makes this workflow more efficient by providing a shortcut to change the run type.

![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/6ab115f9-7ebb-43b5-9105-81b406e788bc)

# Drop DB Button

Like the run type chooser this button is available in the main toolbar. This button tries to drop the database of the currently selected run configuration.


