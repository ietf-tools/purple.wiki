# DocumentTable

## Props

| Prop name | Description                                        | Type    | Values | Default |
| --------- | -------------------------------------------------- | ------- | ------ | ------- |
| data      | Rows to display                                    | array   | -      | []      |
| columns   | Column definitions                                 | array   | -      | []      |
| rowKey    | The property to use as the unique key for each row | string  | -      | 'id'    |
| loading   | Whether to show the loading animation or not       | boolean | -      | false   |

---

## Column Definition

The `columns` property is an arrow of objects with the following possible options:

| Option              | Type                 | Description                                                                                                                                                                                                      | Required |
| ------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------: |
| `key`               | _String_             | Unique ID for the column                                                                                                                                                                                         |    ✅    |
| `label`             | _String_             | Column title                                                                                                                                                                                                     |    ✅    |
| `field`             | _String_             | Row property to use / sort on                                                                                                                                                                                    |    ✅    |
| `format`            | _Function_           | Optional lambda function to transform the cell value. e.g. `(val) => val.toLowerCase()`                                                                                                                          |
| `link`              | _Function_           | Lambda function that returns a URL. The value will be displayed as clickable link. `(row, val) => val.personUrl`                                                                                                 |
| `icon`              | _String_             | If defined, the name of the icon to display to the left of the value. See the [Iconify reference](https://icon-sets.iconify.design/) for all possible options.                                                   |
| `labels`            | _Array \| Function_  | Either an array or a lambda function (e.g. `row => row.labels`) that return an array of / a mix of:<br>- strings _(the `labelDefaultColor` will be used)_<br>- an object `{ label: 'something', color: 'rose' }` |
| `labelDefaultColor` | _String_             | The fallback color name to use for a label when not explicitly provided. Any of the [TailwindCSS color names](https://tailwindcss.com/docs/customizing-colors), in lowercase. e.g. `purple`                      |
| `classes`           | _String \| Function_ | List of space separated CSS classes to apply to the cell, or a lambda function e.g. `(row) => row.fooBar`                                                                                                        |
| `sortable`          | _Boolean_            | Whether the column can be sorted or not. Defaults to `true`.                                                                                                                                                     |          |
