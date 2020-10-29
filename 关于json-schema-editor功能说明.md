## json-schema-editor功能组件（简称JSONSchema）
> 主要用于json结构/格式的可视化编辑，通过JSONSchema可视化界面可以生成一份对应的schema数据；

## 新版JSONSchema功能点
1. 支持11种基础类型组件（input、boolean、 date、date-time、 time、 url、 textarea、number、color、radio、 select）
1. 支持9个特殊类型组件（Object、Array、Json、datasource、dynamic-data、Event、CodeArea、htmlArea、quantity）
1. 拖拽排序：用于调整字段显示顺序
1. 复制功能：复用现有的类型字段，比如直接复用已经设置了相似属性字段的Object类型
1. 复杂嵌套（支持Object嵌套Object和Array类型、支持Array嵌套Array类型）
1. 高级配置功能（用于编辑description、placeholder、isRequired、default、readOnly、数值类型的minimum和maximum、数组类型的minimum-child、maximum-child属性）

## 功能示例

##### JSON结构数据源（jsonSchema）：
```
{
        type: 'object',
        format: 'object',
        title: '功能设置',
        readOnly: false,
        properties: {
          field_1: {
            type: 'string',
            title: '单文本框',
            format: 'input',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_2: {
            type: 'boolean',
            title: '布尔值',
            format: 'boolean',
            isRequired: false,
            default: true,
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_3: {
            type: 'string',
            title: '日期',
            format: 'date',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_4: {
            type: 'string',
            title: '日期',
            format: 'date-time',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_5: {
            type: 'string',
            title: '时间',
            format: 'time',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_6: {
            type: 'string',
            title: 'URL',
            format: 'url',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_7: {
            type: 'string',
            title: '多行文本框',
            format: 'textarea',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
          },
          field_8: {
            type: 'number',
            title: '数值',
            format: 'number',
            isRequired: false,
            default: 50,
            description: '',
            placeholder: '',
            readOnly: false,
            minimum: 0,
            maximum: 100,
          },
          field_9: {
            type: 'string',
            title: '单选',
            format: 'radio',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
            items: {
              type: 'string',
              enum: ['a', 'b', 'c'],
              enumextra: ['选项a', '选项b', '选项c'],
              format: 'string',
            },
          },
          field_10: {
            type: 'array',
            title: '多选',
            format: 'select',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
            items: {
              type: 'string',
              enum: ['a', 'b', 'c'],
              enumextra: ['选项a', '选项b', '选项c'],
              format: 'string',
            },
          },
          field_11: {
            type: 'array',
            title: '数组',
            format: 'array',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
            items: {
              type: 'object',
              format: 'object',
              title: '数组项',
              readOnly: false,
              isRequired: false,
              description: '',
              properties: {
                name: {
                  type: 'string',
                  format: 'input',
                  title: '名字',
                  isRequired: false,
                  default: '',
                  description: '',
                  placeholder: '',
                  readOnly: false,
                },
                field_1: {
                  type: 'string',
                  title: '单文本框',
                  format: 'input',
                  default: '',
                  description: '',
                  placeholder: '',
                  isRequired: false,
                  readOnly: false,
                },
              },
              required: ['name', 'field_1'],
              propertyOrder: ['name', 'field_1'],
            },
          },
          field_12: {
            type: 'object',
            title: '对象类型',
            format: 'object',
            isRequired: false,
            default: '',
            description: '',
            placeholder: '',
            readOnly: false,
            properties: {
              a: {
                type: 'string',
                title: '单文本框',
                format: 'input',
                isRequired: false,
                default: '',
                description: '',
                placeholder: '',
                readOnly: false,
              },
              field_2: {
                type: 'string',
                title: '单文本框',
                format: 'input',
                default: '',
                description: '',
                placeholder: '',
                isRequired: false,
                readOnly: false,
              },
              field_3: {
                type: 'string',
                title: '单文本框',
                format: 'input',
                default: '',
                description: '',
                placeholder: '',
                isRequired: false,
                readOnly: false,
              },
            },
            required: ['a', 'field_2', 'field_3'],
            propertyOrder: ['a', 'field_2', 'field_3'],
          },
        },
        required: [
          'field_1',
          'field_2',
          'field_3',
          'field_4',
          'field_5',
          'field_6',
          'field_7',
          'field_8',
          'field_9',
          'field_10',
          'field_11',
          'field_12',
        ],
      }
```

##### JSONSchema编辑界面：
![image](https://user-images.githubusercontent.com/11958920/97534045-4a0cce80-19f4-11eb-9cad-4373fc23495f.png)

***



### 11种基础类型组件简介
1. input 文本输入类型组件
1. textarea 多行文本输入类型组件
1. boolean 开发选择类型组件
1. date 时间类型组件(用于选择年月日)
1. date-time 时间类型组件(用于选择年月日时分秒)
1. time 时间类型组件(用于选择时分秒)
1. url 地址输入类型组件
1. number 数值输入类型组件
1. color 颜色选择类型组件
1. radio 单选类型组件
1. select 多选类型组件


### 9个特殊类型组件简介
1. Quantity  计量单位输入类型(组合类型组件，用于输出尺寸、大小类型的数值)
1. Json  json数据类型组件(用于编辑和展示JSON数据)
1. CodeArea  函数类型组件(用于编辑和展示JS function类型的数据)
1. HtmlArea  页面代码类型组件(用于编辑和展示HTML代码片段)
1. Object  对象类型组件，可嵌套11种基础类型组件，以及Oject和Array复杂类型（Object嵌套Object和Array可以设置复杂数据类型）
1. Array  数组类型组件，一级子项只能放置Object对象类型，其Object子项可嵌套11种基础类型组件和Array复杂类型（Object子项没有放开嵌套Object，避免数据过于复杂）
1. DataSource  数据源类型组件，包含本地数据源类型和远程数据源类型
1. Event 事件类型组件，包含触发事件类型和注册监听事件类型
1. DynamicData 动态数据组件，用于定义一个动态抓取第三方接口数据的组件

### 高级配置功能简介
> 高级配置功能：在JSONSchema的高级设置模态框，主要用于配置当前数据的各类提示和限制
1. 在JSONSchema设置description内容后，在JSONEditor中，鼠标hover到Title时可以查看到更详细的描述内容
1. 在JSONSchema设置placeholder内容后，在JSONEditor中，输入类型未添数值的时候可以看到输入提示
1. 在JSONSchema设置isRequired后，在JSONEditor中，暂未实现
1. 在JSONSchema设置default内容后，在JSONEditor中对应的字段有了默认值
1. 在JSONSchema设置readOnly后，在JSONEditor中对应的字段会处于是否可编辑状态
1. 在JSONSchema设置数值类型的minimum和maximum的数值后，在JSONEditor中对应的Number字段只能填写在minimum和maximum之间的数值，添加超过范围时会对用户进行提示
1. 在JSONSchema设置Array数组类型的minimum-child、maximum-child的数值后，在JSONEditor中对应的Array字段至少需要保留minimum-child个子项，最多能添加maximum-child个子项


### 其他功能点
1. 提供大屏和小屏两中展示模式；
1. 支持JSONView模式的类型组件：2个特殊类型组件（Object、Array）
