# echolive:color_identification_rule

<span class="feature-tag" title="最早可用版本" markdown>
    <span class="icon">:material-tag:</span>
    <span class="text">1.9.6</span>
</span>

注册色彩编码方案，以便在编辑器调色板中显示符号，方便色盲人士辨认色彩。

## :material-list-box-outline: 属性

| 属性 ||
| - | - |
| 唯一键 | `name` |
| 继承 | 无 |

## :material-code-json: 默认值

``` js
{
    name: undefined,
    rules: undefined
}
```

## :material-code-json: 预期值

### `name`

方案名称。

### `rules`

色彩编码符号规则集，数组，见下文。

### `rules` 数组元素中的 `condition`

匹配条件，必须满足所有条件才能视为命中。

包含以下字段：

- `color`：色彩类型，可选，字符串或数组，为数组时仅需匹配其一。可以是以下值：
    - `red`、`yellow`、`blue`、`black`、`white`、`orange`、`green`、`brown`、`violet`、`pink` 和 `gray`。
- `brightness`：亮度，可选，字符串或数组，为数组时仅需匹配其一。可以是以下值：
    - `white`、`light`、`middle`、`dark` 和 `black`。
- `alpha`：不透明度，可选，数字或数组，为数组时匹配数组第 0 位与第 1 位之间（包含）的数字，取值范围为 0 ~ 100。

### `rules` 数组元素中的 `payload`

载荷，包含以下字段：

- `icon`：图标名称，用于在调色板色块中显示的图标，可选值为 [`icon`](icon.md) 注册表中的项目。