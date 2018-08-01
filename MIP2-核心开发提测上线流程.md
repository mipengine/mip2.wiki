需要提前明确的事情

1. MIP2 核心每周上线时间固定为每周四下午 16 点
2. 每周安排值周的同学，值周的同学负责上线和 review 工作
3. 重点项目需要安排评审

## 开发

1. 每个开发需求都需要有对应的 ISSUE
2. 在 Projects 栏中将对应的 ISSUE 拖到对应的阶段中
3. 通知 QA(yuyutong)，当前 ISSUE 计划什么时候上线
3. 值周的同学负责将 dev 分支更新到 master 最新代码
4. 从 `dev` 分支拉取自己对应 ISSUE 的分支，如 `dev-101-title`

## 提测

1. 发起 PR 到 dev 分支
2. 本地自测 sf、mip 和极速服务，填写自测 checklist 等内容
3. 将对应的 ISSUE 在 Projects 中拖到对应的阶段
4. 通知值周同学、其他同学和 QA 进行 Review
5. 通知 QA 进行测试

## 测试

1. QA 根据 dev 分支进行测试
2. 将对应 ISSUE 在 Projects 中拖到对应的阶段 

## 上线

1. 值周同学从 dev 分支发起 PR 到 master
2. 通知其他同学进行 Final Review 和检查
3. 将 dev 合到 master，根据当前版本打一个 tag
4. 在 Hi 群通知上线
5. 开发者在上线完成之后，将对应 ISSUE 移到已上线，并且关闭 ISSUE