# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

任务主管给一颗卫星补建遥测作业时，误把另一项任务的卫星编号带进了请求，接口仍然返回创建成功，随后两项任务的进度和审计记录交叉了。请在必要的生产实现中修复这条创建链路，卫星不属于指定任务时必须在任何作业或审计落库前拒绝。现有测试文件不要改，也不能通过跳过相关验证或削弱断言来掩盖交叉写入。

## 含 Bug 版本

- 仓库：vance1028/orbitrelay-01
- 仓库地址：https://github.com/vance1028/orbitrelay-01.git
- parent SHA：cd0c71b8edd350cc05d1b249867993f7bda8a3ba

## 复现步骤

```bash
git clone -- https://github.com/vance1028/orbitrelay-01.git bug-repro
cd bug-repro
git checkout --detach cd0c71b8edd350cc05d1b249867993f7bda8a3ba
go test ./internal/integration -run ^TestTelemetryJobRejectsSatelliteFromAnotherMission$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestTelemetryJobRejectsSatelliteFromAnotherMission$ -count=1 -v
=== RUN   TestTelemetryJobRejectsSatelliteFromAnotherMission
    business_contract_test.go:155: error=<nil>
--- FAIL: TestTelemetryJobRejectsSatelliteFromAnotherMission (0.54s)
FAIL
FAIL	satlink-command-center/internal/integration	0.546s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestTelemetryJobRejectsSatelliteFromAnotherMission$ -count=1 -v
=== RUN   TestTelemetryJobRejectsSatelliteFromAnotherMission
    business_contract_test.go:155: error=<nil>
--- FAIL: TestTelemetryJobRejectsSatelliteFromAnotherMission (0.60s)
FAIL
FAIL	satlink-command-center/internal/integration	0.837s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

卫星不属于指定任务时必须在任何作业或审计落库前拒绝，并且这一结果要由 TestTelemetryJobRejectsSatelliteFromAnotherMission 的原始断言直接证明。该命令在固定 main 上应为 red，在被测模型结果的独立 post_fix 会话中应为 green；相关生产路径继续可用，现有测试内容保持原样。
