By implementing the MNI the plugin is now aware of **almost<sup>1</sup>** all the models in the project, and can find their classes from the value of their `_name` fields (ex. `'account.account'`). This allows PyCharm to navigate to the declaration of a model (its class definition) from hardcoded string values in the project. While typing out these values PyCharm will also suggest model names<sup>2</sup>.

Using the Module Dependency Index (MDI) the plugin is now also aware of the modules in the project and their dependencies. This is used in the above functionalities to only reference the relevant models (in current module and its dependencies) instead of all models in the project. A thing to keep in mind with this is that an unresolved symbol/reference error in the IDE could also mean that the module you're working in or any of its dependencies do not contain a model with this name. Also keep in mind **<sup>1</sup>**.

The following is a list of all the places the MNI is used for Code Completion and Find Declaration actions (this list will be expanded when new features are implemented):

1. In `model` attributes of XML tags in Odoo Data Files:
   
   ![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/7061719b-f6ae-485b-84d2-e467a0e735bb)

   ![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/b805cff5-9d4a-4624-9a33-428c805813ec)

2. Inside the value(s) of the `_inherit` fields of models

3. Models searchable from everywhere via the [Search Everywhere Dialog](https://www.jetbrains.com/help/idea/searching-everywhere.html#search_all) which shows the model's name and module it belongs to

    ![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/87e5020f-e246-4d41-9fa4-be4750341f7b)

4. From literal strings in the brackets of `self.env[...]`:

    ![image](https://github.com/AllePilli/Odoo-Development-Plugin/assets/32682828/a5950ff4-77b3-4116-a87c-33c985eb7a55)

5. From literal strings in the comodel parameter of relational fields (! for performance reasons we check if the callee is in `{"Many2one", "One2many", "Many2many"}` instead of doing a semantic check that contains type checking)

---

**<sup>1</sup> At this point in time the MNI can only index -- and therefore can also only find -- models that define their `_name` field's value as a hardcoded string!**

**<sup>2</sup> PyCharm suggests all the possible models in the project regardless of whether the current module depends on the modules in which the suggested models are declared. In the future PyCharm will be made aware of these dependencies in order to only suggest models comming from the `depends` list in the current module's `__manifest__.py` file.**

