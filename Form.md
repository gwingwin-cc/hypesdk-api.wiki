## Overview
Form represent data model as user interface in Form like with prebuilt api and ui . Creating form start with create [fields](https://www.hypesdk.com/docs/form/field). After create form can work on API mode by default but we provide UI build interface that easier make UI for user to input data to form. Also provide datatable for admin can management data.

when form is created backend will automatically create table in database name zz_[form_slug_name] this table will use to save form record.

## Form Field
Represent data field in table of relation data base as form base. By reduce field type left only main type of table field. Make more easier to decide field type and Data modeling to save time in development.

## Form Layout
This tools provide UI builder to create form UI for user. Form UI base on Bootstrap it start with layout Container - Row - Col and Input[components](https://www.hypesdk.com/docs/form/component) by component will relate with created field.

### Form Components
Form Component is UI type to present in form it have main 3 type of component

#### Decorator
this type use to render html element that not interact with any data example Label but still can customize or binding data to it.

#### Input
use to render html input or out customize input which this type need to reference to  [form field](https://www.hypesdk.com/docs/form#field) to working.It will render selected field data to input and when user save data in filed if sending to save. Input will be emit event when it has change see more in [Script & Event](https://www.hypesdk.com/docs/script)

#### Utility
use to render element that can interact with use but not require to reference with any [form field](https://www.hypesdk.com/docs/form#field)  example Datatable, Button.

## Permission
Form use system permission to limit permission to save data to database. for limit view access can be done in UI build prevent use has not UI to access this form.