1. 创建 `src.rem.ts`，实现尺寸变化时，自动更新根`font-size`
```ts
export default function setRemInit() {
  // postcss-px2rem的内容
  // 基准大小
  const baseSize = 192
  // 设置 rem 函数
  function setRem() {
    // 当前页面宽度相对于 1920 px(设计稿尺寸)的缩放比例，可根据自己需要修改。
    const scale = document.documentElement.clientWidth / 1920
    // 设置页面根节点字体大小
    document.documentElement.style.fontSize = `${baseSize * scale}px`

    // 这个if语句代码，是用来控制屏幕的最小宽度，不需要可以可以不写
    if (Number(document.documentElement.style.fontSize.slice(0, -2)) <= 130) {
      document.documentElement.style.fontSize = '130px'
    }
  }
  // 初始化
  setRem()
  // 改变窗口大小时重新设置 rem
  window.addEventListener('resize', setRem)
}

```

2. 在 `src/main.ts` 中引入

```ts
import setRemInit from './rem'
setRemInit()
```

3. 安装 `postcss-plugin-px2rem`，实现 px 转 rem 
```bash
pnpm add autoprefixer postcss-plugin-px2rem
```

4. 修改`vite.config.ts`
```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import px2rem from 'postcss-plugin-px2rem'

import { join } from 'path'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    vue(),
  ],
  resolve: {
    alias: {
      '@': join(__dirname, './src'),
    },
  },
  css: {
    postcss: {
      plugins: [
        px2rem({
          rootValue: 192, //换算基数， 默认100  ，这样的话把根标签的字体规定为1rem为50px,这样就可以从设计稿上量出多少个px直接在代码中写多上px了。
          // unitPrecision: 5, //允许REM单位增长到的十进制数字。
          //propWhiteList: [],  //默认值是一个空数组，这意味着禁用白名单并启用所有属性。
          // propBlackList: [], //黑名单
          exclude: /leaflet.markercluster/,
          // selectorBlackList: [], //要忽略并保留为px的选择器
          // ignoreIdentifier: false,  //（boolean/string）忽略单个属性的方法，启用ignoreidentifier后，replace将自动设置为true。
          // replace: true, // （布尔值）替换包含REM的规则，而不是添加回退。
          mediaQuery: false, //（布尔值）允许在媒体查询中转换px。
          minPixelValue: 3, //设置要替换的最小像素值(3px会被转rem)。 默认 0
        }),
      ],
    },
  },
})
```