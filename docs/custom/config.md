# 配置

`config.json` 是配置文件，可以在这里更改配置。更改配置后，需要刷新页面才能生效。

## :material-cog-box: 使用配置文件编辑器 { id="config-editor" }

<span class="feature-tag" title="最早可用版本" markdown>
    <span class="icon">:material-tag:</span>
    <span class="text">1.3.0</span>
</span>

`settings.html` 是配置文件编辑器，直接在浏览器中打开即可使用。通常情况下，配置文件编辑器会自动读取默认位置的配置文件。

由于配置文件编辑器使用了一些最新技术，建议您使用最新版 Chrome 或 Edge 浏览器打开。

![配置文件编辑器](../image/settgins/settings_01.png)

### :material-import: 导入配置文件

选择 “导入” 标签页，将配置文件拖入页面中的虚线框内或点击虚线框内即可导入配置文件。

如果导入的配置文件正确，您有可能会遇到以下提示：

- 无法安全读取 —— 这通常是因为配置文件来自于早期版本。如果您认为您的配置文件没有问题，并且没有被植入恶意代码的可能，可以点击 “不安全读取” 继续。
- 需要升级 —— 配置文件来自旧版本，需要升级才能使用。

当您解决了以上问题，或是没有遇到任何问题，配置文件便已成功导入了。接下来，切换到 “编辑” 标签页即可编辑配置文件。

### :material-pencil: 编辑配置文件

在 “编辑” 标签页中，您可以编辑所有配置文件项目。

当您更改了一项配置时，底部会出现三个按钮：

- 撤销 —— 撤销所有更改。
- 暂存 —— 保存更改，但不导出文件。
- 保存 —— 保存更改，立即导出文件。如果您的浏览器支持某项新技术（具体表现为弹出系统对话框选择文件保存位置），在完成一次导出后，再次点击保存按钮可以直接写入文件而不再弹窗。

### :material-export: 导出配置文件

在 “导出” 标签页中，您可以导出配置文件。

此页面中列出了最终会写入配置文件的内容，您可以在此直接修改。如果您搞砸了，点击 “重新导出” 按钮即可重新导出配置文件内容。

点击 “保存” 按钮时：

- 如果您的浏览器支持某项新技术，将会弹出系统对话框选择文件保存位置。如果您没有特殊需要，建议您将文件保存在 Echo-Live 根目录处以覆盖配置文件，之后再点击 “保存” 按钮时将会直接写入文件。
- 如果您的浏览器不支持，将会直接下载文件，请您自行将文件移动到正确位置。

“另存为” 按钮和 “保存” 按钮唯一的区别是 “另存为” 按钮无论如何都会弹出系统对话框选择文件保存位置。

## :material-format-list-bulleted: 配置列表

### :material-earth: 全局配置
前缀：`global.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `language` | "zho-Hans" | 界面语言。可用的配置值见[语言列表](language.md#list)。 |
| `theme` | "vanilla" | 全局主题，控制前台页面的主题。可用的主题请见[主题列表](theme.md#theme-list)。 |
| `theme_variant` | "" | 全局主题变体。一些主题具有多种样式变体，如更换配色方案、调整不透明度等。留空则使用默认样式。 |
| `theme_script_enable` | false | 启用全局主题脚本。 |
| `color_scheme` | "auto" | 后台页面配色方案，可选择 `auto`（跟随系统）、`light`（浅色）和 `dark`（深色）。 |
| `touchscreen_layout` | false | 启用触屏布局。 |
| `controller_layout_reverse` | false | 反转控制器按钮布局。根据阅读方向将重要按钮放置于最先被阅读的位置。 |
| `thin_scrollbar` | false | 启用细滚动条。 |
| `live_font_weight` | "inherit" | 前台默认字重。 |

### :material-code-braces-box: Echo 相关配置
前缀：`echo.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `print_speed` | 30 | 滚动速度，每个字符打印循环的延迟时间（毫秒），最小值为 4。 |
| `html_format_enable` | true | 启用 HTML 过滤器。启用后，HTML 语义元素会被转义。 |

### :material-message-text: Echo Live 相关配置
#### 主题样式
前缀：`echolive.style.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `live_theme` | "" | 对话框主题，留空则使用全局主题。可用的主题请见[主题列表](theme.md#theme-list)。 |
| `live_theme_variant` | "" | 对话框主题变体。留空则使用全局主题变体。 |
| `live_theme_script_enable` | false | 启用主题脚本。 |

#### 布局
前缀：`echolive.layout.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `username_text_align_right` | false | 说话人靠右对齐。 |
| `diplay_controller` | true | 显示底部控制栏。 |
| `controller` | "new_icon" | 控制栏内容。 |

#### 广播
前缀：`echolive.broadcast.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | true | 启用广播，可通过编辑器直接发送消息，启用此项将禁用消息轮询。 |
| `channel` | "sheep-realms:echolive" | 广播频道名称。 |
| `websocket_enable` | false | 启用 WebSocket。广播模式下启用 WebSocket 可连接至服务器以从第三方软件获取消息。 |
| `websocket_url` | "ws://127.0.0.1:3000" | WebSocket 连接地址。 |
| `websocket_reconnect_limit` | 5 | WebSocket 最大重连尝试次数。 |
| `experimental_api_enable` | false | 启用实验性 API。 |

#### 消息轮询
前缀：`echolive.messages_polling.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | true | 启用消息轮询，无需手动刷新，关闭则使用旧版手动操作。 |
| `tick` | 250 | 消息轮询间隔（毫秒），值越小响应越快，性能消耗越高。 |

#### 休眠机制
前缀：`echolive.sleep.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | true | 启用休眠机制，当页面不可见时休眠以防止计时器失效所引发的灾难性演出。 |
| `during_printing_stop_print` | true | 在打印期间休眠立即停止打印。 |

#### 打字音效
前缀：`echolive.print_audio.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用打字音效，`false` 为禁用，`true` 为启用。 |
| `name` | "typewriter_loop" | 音效名称，详见[音效列表](sound.md#list)。 |
| `volume` | 0.5 | 音效音量，`1` 为最大。 |
| `rate` | 1 | 音效播放速度，`1` 为原速。 |
| `subtrack_volume` | 0.15 | 当主轨道打印结束且子轨道仍在打印时的音量。 |
| `subtrack_rate` | 1 | 当主轨道打印结束且子轨道仍在打印时的播放速度。 |

#### 字符打印动效
前缀：`echolive.print_effect.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `name` | "none" | 动效名称，可用的动效名称请见[打印动效列表](char-effect.md#list)。 |
| `duration` | 250 | 动效用时。 |
| `scale` | 1 | 动效规模乘数。 |
| `timing_function` | "ease-out" | 动效时间曲线，等效于 CSS 中的 [`easing-function`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/easing-function){ target="_blank" }。 |

#### 新对话入场音效
前缀：`echolive.next_audio.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用新对话入场音效，`false` 为禁用，`true` 为启用。 |
| `name` | "enter" | 音效名称，详见[音效列表](sound.md#list)。 |
| `volume` | 0.5 | 音效音量，`1` 为最大。 |
| `rate` | 1 | 音效播放速度，`1` 为原速。 |

#### 隐去与显现动画
前缀：`echolive.display.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `auto` | false | 闲置时是否自动隐去。 |
| `hidden_wait_time` | 20000 | 闲置等候时间，单位毫秒。 |
| `long_text_compensation_rate` | 0.15 | 长文本等候时间补偿率。当消息文本过长时会额外补偿一些等候时间，设为 0 则禁用。 |
| `hidden_time` | 1000 | 隐去动画用时，单位毫秒。 |
| `show_time` | 500 | 显现动画用时，单位毫秒。 |

#### 输入提示
前缀：`echolive.typing.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用输入提示。启用后，当编辑器正在输入时，对话框底部的控制栏会被替换为输入提示消息。 |
| `username_enable` | false | 在输入提示消息中显示说话人，这在多人联动时很有用。 |
| `max_username_length` | 16 | 说话人名称的最大长度，超出此长度的部分会被截断。 |
| `label` | "typing" | 消息内容。 |

#### 讲述人
前缀：`echolive.speech_synthesis.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用讲述人。 |
| `voice` | "" | 语音资源，留空则使用系统默认值。 |
| `pitch` | 1 | 音高，`1` 为基准。 |
| `rate` | 1 | 语速，`1` 为原速。 |
| `delay` | 0 | 延迟，单位毫秒。 |
| `speech_emoji` | false | 读出表情符号。 |
| `speech_subtrack` | false | 读出子轨道。 |
| `ignored_characters` | "" | 忽略的字符。 |

#### 消息过滤器
前缀：`echolive.filter.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | true | 启用过滤器。启用后，Echo-Live 会在收到消息时运行已注册的过滤器。 |
| `duplicate_chinese_mood_symbol_slice_enable` | true | 连续重复的中文语气符号切片过滤器。将连续重复的中文语气符号切分为不连续的语义单元，以修复连续使用符号产生意外折行的问题。 |

### :material-pencil-circle: 编辑器相关配置
#### 功能
前缀：`editor.function.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `tabpage_config_enable` | true | 显示配置标签页。 |
| `tabpage_output_enable` | true | 显示输出标签页。 |
| `client_state_panel_enable` | false | 显示对话框状态仪表板。 |
| `history_resend_bubble` | false | 历史消息再次发送时是否使历史记录回到顶部。 |
| `history_maximum` | 128 | 历史消息数量上限。设为 `-1` 则不设上限。 |
| `log_line_maximum` | 512 | 日志行数上限。设为 `-1` 则不设上限。 |
| `images_cache_maximum` | 64 | 自定义消息图片缓存数上限。设为 `-1` 则不设上限。 |

#### WebSocket 
前缀：`editor.websocket.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用 WebSocket。广播模式下启用 WebSocket 可连接至服务器以从通过第三方软件发送消息。 |
| `url` | "ws://127.0.0.1:3000" | WebSocket 连接地址。 |
| `auto_url` | true | 自动设置连接地址。通过 HTTP(S) 协议访问编辑器时，直接使用访问地址作为连接地址，无需手动设置。 |
| `reconnect_limit` | 5 | WebSocket 最大重连尝试次数。 |
| `disable_broadcast` | false | 启用 WebSocket 时禁用广播频道。 |

#### 拾色器
前缀：`editor.color_picker.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `palette` | "all" | 拾色器中启用的色板。设为 `all` 视为启用所有可用色板，否则类型为数组，数组元素为字符串，填写需要启用的色板名称，可排序。 |
| `recently_auto_sort` | true | 最近使用色板重新排序。 |
| `color_contrast_enable` | false | 拾色器是否启用 WCAG 颜色对比度测试面板。 |
| `color_contrast_background_color` | "#ffffff" | 拾色器 WCAG 颜色对比度测试面板参考背景色。仅支持十六进制颜色码，背景色的 Alpha 通道会被忽略。 |
| `color_contrast_threshold` | 3.8 | 拾色器 WCAG 颜色对比度测试面板对比度参考阈值。 |

#### 表情选择器
前缀：`editor.emoji_picker.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `emoji` | "all" | 表情选择器中启用的表情包。设为 `all` 视为启用所有可用表情包，否则类型为数组，数组元素为字符串，填写需要启用的表情包名称，可排序。 |

#### 表单预填充
前缀：`editor.form.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `username` | "" | 初始说话人。 |
| `quote_before` | "「" | 引用符号（开头）。 |
| `quote_after` | "」" | 引用符号（结尾）。 |
| `output_before` | "echolive.send(" | 在输出内容之前插入的内容。 |
| `ontput_before_enable` | 1 | 启用上述功能，`0` 为禁用，`1` 为启用。 |
| `output_after` | ");" | 在输出内容之后插入的内容。 |
| `ontput_after_enable` | 1 | 启用上述功能，`0` 为禁用，`1` 为启用。 |

### :material-history: 历史记录相关配置
#### 主题样式
前缀：`history.style.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `history_theme` | "" | 历史记录主题，留空则使用全局主题。可用的主题请见[主题列表](theme.md#theme-list)。 |
| `history_theme_variant` | "" | 历史记录主题变体。留空则使用全局主题变体。 |
| `history_theme_script_enable` | false | 启用主题脚本。 |

#### 布局
前缀：`history.layout.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `message_list_reverse` | false | 历史记录倒序排列。 |
| `message_item_reverse` | false | 历史记录布局左右翻转。 |
| `display_username` | true | 显示说话人。 |
| `display_time` | true | 显示发送时间。 |

#### 消息
前缀：`history.message.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `remove_continuous_duplicate` | true | 去除连续的重复消息。如果场景中有多个对话框同时接收消息，启用此项可避免重复记录历史消息。 |
| `latest_message_hide` | true | 隐藏最新的历史记录。 |

#### 文本样式
前缀：`history.text_style.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `enable` | false | 启用富文本解析。 |
| `allow_basic_style` | true | 允许解析基本样式。包括粗体、斜体、下划线、删除线、字重、上标和下标。 |
| `allow_color` | false | 允许解析文本颜色。 |
| `allow_background_color` | false | 允许解析背景颜色。 |
| `allow_font_size` | false | 允许解析字号。 |

### :material-account-box: 形象播放器相关配置

#### 默认形象
前缀：`character.avatar.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `name` | "echo_otone" | 形象名称。 |
| `action` | "" | 动作名称。 |
| `scene` | "" | 镜头名称。 |

#### 形象切换动效
前缀：`character.avatar_switch_effect.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `name` | "fade-in" | 动效名称。 |
| `duration` | 250 | 动效用时。 |
| `scale` | 1 | 动效规模乘数。 |
| `timing_function` | "ease-out" | 动效时间曲线。 |

### :material-wheelchair-accessibility: 可访问性相关配置
前缀：`accessibility.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `font_size` | 16 | 字体大小。 |
| `use_short_language_iso_code` | false | 使用短 ISO 语言代码。 |
| `unlock_page_width` | false | 解锁页面宽度。 |
| `high_contrast` | false | 高对比度。 |
| `high_contrast_outline_color` | "#00E9FF" | 焦点高亮边框颜色。 |
| `high_contrast_outline_size` | "2px" | 焦点高亮边框尺寸。 |
| `high_contrast_outline_style` | "solid" | 焦点高亮边框样式。 |
| `protanopia_and_deuteranopia` | false | 红绿色盲。 |
| `color_identification_rule` | "none" | 色彩编码符号方案。 |
| `link_underline` | false | 总是显示链接下划线。 |
| `animation_disable` | false | 禁用动画。 |
| `power_saving_mode` | false | 禁用高开销效果。 |
| `send_on_enter` | false | 按 Enter 键发送消息。 |

### :material-cog: 高级设置
除非您知道您在干什么，否则请不要动这里的设置。

前缀：`advanced.`

| 配置项 | 预设值 | 描述 |
| - | - | - |
| `broadcast.allow_name_duplicate` | false | 允许识别名重复。 |
| `broadcast.allow_send_duplicate_message` | false | 允许发送重复消息。 |
| `broadcast.websocket_heartbeat_backoff_scale` | 1 | WebSocket 心跳包并发退避比率。 |
| `broadcast.websocket_heartbeat_duration` | 20000 | WebSocket 心跳包间隔。 |
| `editor.forced_display_split_message` | false | 强制显示 “多行文本分割为消息队列” 选项。 |
| `editor.history_minimum_breaker_threshold` | 128 | 历史记录底部游标熔断阈值。设为 `-1` 可禁用此机制。 |
| `settings.display_config_key` | false | 显示配置项键名。 |
| `settings.display_hidden_option` | false | 显示隐藏选项。 |
| `settings.speech_synthesis_voices_maximum` | 64 | 讲述人语音资源列表最大显示数量。在某些操作系统中可能会列出大量项目从而影响渲染性能，设为 `-1` 则不设上限。 |
| `performance.foreach_text_style_by_message_data` | false | 基于消息数据遍历文本样式。 |
| `performance.row_search_threshold` | 1 | 横向搜索触发阈值。 |
| `device.enable` | true | 启用硬件设备控制。 |
| `obs_api.allow_scene_name_set_attribute` | true | 允许场景名称控制页面属性。通过在 OBS 场景名称末尾写入像 `[color=dark]` 这样的键值对来更改页面属性，以便于在不同的场景中应用不同的样式。 |
| `obs_api.echolive_mini_size_coefficient` | true | 对话框迷你尺寸计算系数。通过在 OBS 场景名称末尾写入 `[mini]` 即可启用对话框的迷你尺寸，迷你尺寸仅在部分主题中可用。 |