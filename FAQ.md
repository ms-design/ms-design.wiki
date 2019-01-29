Q: 为什么使用`yarn commit`而不是`git commit`提交代码?

A: `yarn commit`会以交互的方式生成commit信息, 可以使commit信息更规范。如果`yarn commit`运行有问题, 可以直接运行`git commit`


***

Q: 为什么有时候`git commit`也会不通过呢?

A: 首先请确保提交信息是以`(feat|fix|docs|style|refactor|perf|test|workflow|ci|chore|types|build): `开头, 例如`feat: add the button component`;其次请确保代码通过eslint, 否则不会通过
