需要提前明确的事情

1. MIP2 核心每周上线时间固定为每周二下午16点、每周四下午 16 点，_修复线上问题除外，需走邮件审批，抄送fe负责人（taoqingqian，pengxing） QA（yuyutong）、经理（qa经理lvlingfei，fe经理wangjunjie）和组内邮件组（psqa-sebdp，mip-fe）_
2. 每周安排值周的同学，值周的同学负责上线和 review 工作
3. 重点项目需要安排评审

## 日常需求

### 开发

1. 每个开发需求都需要有对应的 ISSUE
2. 在 Projects 栏中将对应的 ISSUE 拖到对应的阶段中
3. 通知 QA(yuyutong)，当前 ISSUE 计划什么时候上线
3. 值周的同学负责将 dev 分支更新到 master 最新代码
4. 从 `dev` 分支拉取自己对应 ISSUE 的分支，如 `dev-101-title`

### 提测

**提测时间为每周一上午 12:00 前、每周三上午 12:00 前**

1. 发起 PR 到 dev 分支
2. 本地自测 sf、mip 和极速服务，填写自测 checklist 等内容
3. 将对应的 ISSUE 在 Projects 中拖到对应的阶段
4. 通知值周同学、其他同学和 QA 进行 Review
5. 通知 QA 进行测试

### 测试

1. QA 根据 dev 分支进行测试
2. 将对应 ISSUE 在 Projects 中拖到对应的阶段 

### 上线

1. 值周同学从 dev 分支发起 PR 到 master
2. 通知其他同学进行 Final Review 和检查
3. 将 dev 合到 master，根据当前版本打一个 tag
4. 在 Hi 群通知上线
5. 开发者在上线完成之后，将对应 ISSUE 移到已上线，并且关闭 ISSUE

## 紧急需求

1. 建立对应的 ISSUE
2. 从 master 拉取分支，命名为 `bugfix-101`
3. 开发完成之后，发 PR 到 master 分支
4. review 通过之后提交 QA 测试，_如特殊，可走自测免测_
5. 发紧急上线邮件，发送给 QA、经理和抄送相关邮件组
6. 通知值周同学发起上线

紧急需求整个过程中，bug 负责人需要负责推动整个流程和维护 ISSUE 状态
