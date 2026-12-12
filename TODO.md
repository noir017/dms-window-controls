# TODO

## P2

- [ ] **宽度档位设置：常见写法不再悄悄出错**
  - 做什么：分隔符加上全角 `，；、`；不带 % 的数字在 0 到 1 之间时当比例，大于 1 才当百分数；解析时丢掉的写法用 console.warn 报出来。补测试。
  - 为什么：文档里的写法（百分比、分数、`fullscreen`）都能正常解析，但 `0.25, 0.5, 0.75, 1` 会变成 0.25%–1%，全角逗号写的整串会被丢掉、悄悄回到默认档位，设置页不给任何提示。
  - 出处：`steps.js:15`、`steps.js:31-34`、`tests/steps.test.mjs:17`

- [ ] **测试里检查打包结果**
  - 做什么：测试里跑一遍 `scripts/package.sh`，检查 zip 里有 manifest 指向的 component、settings，以及 QML import 的每个 js。
  - 为什么：release 只依赖 node 测试，打包要到发版时才第一次跑，漏打包的文件要装进 DMS 才会报错。
  - 出处：`scripts/package.sh`、`.github/workflows/ci.yml:17`

- [ ] **README 补写总览，改正「加一个后端对象」的说法**
  - 做什么：Compositors 一节补上总览（只支持 niri 和 mango）；补写 `showOverview` 设置；IPC 一节补上 `close`、`overview` 的返回值（`closed`、`open`、`unsupported`）；删掉或改写「加一种混成器只要加一个后端对象」。以后真要加第三种混成器时，再让后端对象自带 `hasOverview` 和档位名。
  - 为什么：Compositors 一节没写总览，`showOverview` 设置没写，`README.md:55` 只写了 shrink/expand 的返回值；总览支持和档位名都写在后端对象之外，「加一个后端对象」的说法不成立。
  - 出处：`README.md:55`、`README.md` Compositors 一节、`WindowControls.qml:20-21`、`WindowControls.qml:60-70`

- [ ] **多显示器时 IPC `overview` 作用到当前聚焦的屏幕**
  - 做什么：IPC 调 `toggleOverview` 时传当前聚焦屏幕的名字（DMS 2.1 起有 `BarWidgetService.getWidgetOnFocusedScreen`），不用回答 IPC 的那个栏实例所在的屏。
  - 为什么：mango 的总览是按屏幕分的，现在 IPC 只会切第一个注册的栏实例所在的屏；niri 的总览是全局的，不受影响。未在 mango 上实测。
  - 出处：`WindowControls.qml:48-54`、`WindowControls.qml:279`
