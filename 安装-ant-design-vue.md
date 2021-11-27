## 安装 `ant-design-vue`

```bash
pnpm add ant-design-vue@next
```

### 配置按需加载

```bash
pnpm add unplugin-vue-components -D
```

```js
// vite.config.js
import { defineConfig } from 'vite'
import Components from 'unplugin-vue-components/vite'
import { AntDesignVueResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    Components({
      dts: true, // enabled by default if `typescript` is installed
      resolvers: [AntDesignVueResolver()],
    }),
  ],
});
```

### 创建组件加载器
> 在 `src/plugins` 下创建 `UILoader.ts`

```js
import { App } from 'vue'
import { Button } from 'ant-design-vue'

export default {
  install(app: App) {
    app.use(Button)
  },
}

```

> 修改 `src/plugins/index.ts` 引入 `UILoader.ts`

```js
import UILoader from './UILoader'
import { App } from 'vue'

export default {
  install(app: App) {
    //TODO: 加载需要的 Plugins
    app.use(UILoader)
  },
}

```


### 自定义主题颜色（可选）

```bash
# 如果没有安装 less
pnpm add -D less
```


```js
// vite.config.js
import { defineConfig } from 'vite'
import Components from 'unplugin-vue-components/vite'
import { AntDesignVueResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    Components({
      dts: true, // enabled by default if `typescript` is installed
      resolvers: [
        AntDesignVueResolver({
          // 开启引入 less 样式
          importLess: true,
        }),
      ],
    }),
  ],
  css: {
    preprocessorOptions: {
      less: {
        // 修改变量。参考https://next.antdv.com/docs/vue/customize-theme-cn
        modifyVars: {
          'primary-color': '#FF0000',
        },
        javascriptEnabled: true,
      },
    },
  },
});
```