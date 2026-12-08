# 玩转 Argo CD Hooks：基于 GitOps 的微服务全生命周期编排

在云原生 GitOps 落地过程中，Argo CD 凭借“以 Git 为单一事实来源”的理念，解决了“部署最终态”的问题。然而，在实际的微服务交付中，单纯的声明式同步往往不够

例如：**`DailyJournal` 业务上线前需要先执行数据库表结构变更（Migration）；发布完成后需要立即进行接口冒烟测试；如果测试失败，需要保留现场并触发告警。** 这些具有“时序性”和“动作性”的任务，无法用普通的 Deployment 描述

为此，Argo CD 提供了 **Hooks（钩子）** 机制。通过简单的注解，我们可以在同步生命周期的特定节点（前、中、后、失败时）插入执行任何 K8s 资源（通常是 Job）。本文将结合 `DailyJournal` 项目的实战场景，拆解这五种核心 Hook 的高阶用法

------

## 一、 核心机制：注解与执行规则

Argo CD 的 Hook 本质上是带有特定 Annotation 的普通 Kubernetes 资源。主要依赖三个注解：

1. **`argocd.argoproj.io/hook`**：声明阶段（`PreSync`, `Sync`, `PostSync`, `SyncFail`, `Skip`）
2. **`argocd.argoproj.io/sync-wave`**：波次控制。同一阶段内，数字越小越先执行（支持负数），相同波次则并发
3. **`argocd.argoproj.io/hook-delete-policy`**：清理时机。如 `BeforeHookCreation`（下次创建前清理旧的）或 `HookSucceeded`（成功后立刻删除，适合临时测试）

------

## 二、 场景一：PreSync —— 数据库自动化迁移

**背景**：`DailyJournal` 的 `expense`（开支表）需要新增一个 `is_deleted` 软删除字段。如果直接更新 Spring Boot 代码，由于数据库没有该字段，服务启动时会直接报错
**方案**：利用 `PreSync` 钩子，在业务 Deployment 更新**之前**，先跑一个 Job 完成表结构变更

### 1. 用 ConfigMap 挂载迁移脚本

我们将 SQL 脚本放在 ConfigMap 中，并将它标记为 `PreSync` 且波次设为 `-1`，确保它最先被创建

daily-journal-migration-sql.yaml

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: daily-journal-migration-sql
  namespace: default
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/sync-wave: "-1" # 优先于迁移 Job 创建
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
data:
  upgrade.sql: |
    -- 为开支表补充软删除字段
    ALTER TABLE expense ADD COLUMN is_deleted TINYINT(1) DEFAULT 0 COMMENT '是否删除';
    -- 为常用查询增加索引
    ALTER TABLE expense ADD INDEX idx_is_deleted (is_deleted);
```



### 2. 执行迁移的 Hook Job

波次设为 `0`，排在 ConfigMap 之后执行

daily-journal-db-migrate.yaml

```
apiVersion: batch/v1
kind: Job
metadata:
  name: daily-journal-db-migrate
  namespace: default
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/sync-wave: "0" # 晚于上面 ConfigMap 的 -1
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 2 # 允许网络抖动重试
  activeDeadlineSeconds: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: mysql:8.0
          command: ["bash", "-c"]
          args:
            - |
              # 等待数据库端口就绪
              for i in $(seq 1 60); do
                mysqladmin ping -h"$DB_HOST" -P"$DB_PORT" -u"$DB_USER" -p"$DB_PASS" --silent && break
                sleep 1
              done
              # 执行挂载进来的 SQL 脚本
              mysql -h"$DB_HOST" -P"$DB_PORT" -u"$DB_USER" -p"$DB_PASS" "$DB_NAME" < /sql/upgrade.sql
          env:
            - name: DB_HOST
              value: mysql.default.svc.cluster.local
            - name: DB_PORT
              value: "3306"
            - name: DB_NAME
              value: daily_journal
            - name: DB_USER
              value: root
            - name: DB_PASS
              valueFrom:
                secretKeyRef:
                  name: mysql-secret # 你的密码 Secret
                  key: root-password
          volumeMounts:
            - name: sql-file
              mountPath: /sql
      volumes:
        - name: sql-file
          configMap:
            name: daily-journal-migration-sql
```



------

## 三、 场景二：PostSync —— 部署后的自动化冒烟测试

**背景**：代码更新完毕，Pod 也变成了 Running，但这并不代表业务真的可用。我们需要一个 `PostSync` 钩子来验证新功能是否生效。
**方案**：启动一个 `curl` 容器，向 `DailyJournal` 发起真实的 API 请求

daily-journal-postsync-smoke-test.yaml

```
apiVersion: batch/v1
kind: Job
metadata:
  name: daily-journal-smoke-test
  namespace: default
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded # 测试通过就自动删掉，别占地方
spec:
  backoffLimit: 1
  activeDeadlineSeconds: 120
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: smoke
          image: curlimages/curl:8.6.0
          command: ["sh", "-c"]
          args:
            - |
              set -e # 任何一步失败立刻退出
              echo "1. 探活..."
              curl -fsS http://daily-journal.default.svc:8080/actuator/health
              
              echo "2. 业务接口冒烟（模拟新增一笔开支）..."
              curl -fsS -X POST http://daily-journal.default.svc:8080/api/expense \
                -H 'Content-Type: application/json' \
                -d '{"amount": 99.9, "category": "SMOKE-TEST", "remark": "ArgoCD Hook 测试"}'
```



------

## 四、 场景三：PostSync + 波次 —— 发布成功的通知

**背景**：冒烟测试通过后，团队需要收到一条钉钉/企业微信通知。
**方案**：使用 `sync-wave: "1"`，确保通知 Job 一定排在冒烟测试（默认波次 0）之后执行

daily-journal-postsync-notify.yaml

```
apiVersion: batch/v1
kind: Job
metadata:
  name: notify-deploy-success
  namespace: default
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/sync-wave: "1" # 排在冒烟测试后
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: notify
          image: curlimages/curl:8.6.0
          command: ["sh", "-c"]
          args:
            - |
              curl -fsS -X POST \
                'https://oapi.dingtalk.com/robot/send?access_token=你的机器人Token' \
                -H 'Content-Type: application/json' \
                -d '{
                  "msgtype": "text",
                  "text": {"content": "DailyJournal 新版本发布成功，冒烟测试通过！"}
                }'
```



------

## 五、 场景四：SyncFail —— 失败时的“急救包”

**背景**：如果上述的同步或冒烟测试失败，我们需要保留现场，并通知运维人员排查
**方案**：`SyncFail` 钩子会在同步进入 Degraded 或失败时触发

daily-journal-syncfail-alert.yaml

```
apiVersion: v1
kind: Pod
metadata:
  name: sync-fail-debugger
  namespace: default
  annotations:
    argocd.argoproj.io/hook: SyncFail
    argocd.argoproj.io/hook-delete-policy: HookFailed # 失败后保留，供开发排查
spec:
  containers:
    - name: alert
      image: curlimages/curl:8.6.0
      command: ["sh", "-c"]
      args:
        - |
          # 发送告警，并附带一些排查信息
          curl -s -X POST 'https://oapi.dingtalk.com/robot/send?access_token=你的Token' \
            -H 'Content-Type: application/json' \
            -d '{"msgtype": "text", "text": {"content": "🚨 警告：DailyJournal 同步失败，请立即检查 ArgoCD 面板！"}}'
```



------

## 六、 场景五：Skip —— 隐形的运维调试舱

**背景**：日常排障时，开发人员需要一个预装了 `mysql-client` 和 `curl` 的纯净容器来测试内网网络，但又不想让它一直挂在集群里
**方案**：使用 `Skip` 钩子。它平时同步时会被 ArgoCD 彻底忽略，只有当你手动在 ArgoCD UI 里点击执行时，它才会被创建

daily-journal-skip-debug-toolkit.yaml

```
apiVersion: v1
kind: Pod
metadata:
  name: debug-toolkit
  namespace: default
  annotations:
    argocd.argoproj.io/hook: Skip
spec:
  containers:
    - name: debug
      image: nicolaka/netshoot # 强大的网络排障镜像
      command: ["sleep", "infinity"]
      # 平时不创建，真正遇到网络问题时，在 Argo CD UI 点击运行
```



------

## 七、 验证与排错 (CLI 实战)

配置好这些 Hook 后，通过命令行见证其执行：


```
# 1. 手动触发同步（会依次执行 PreSync -> 主应用 -> PostSync）
argocd app sync daily-journal

# 2. 查看应用状态和钩子执行序列
argocd app get daily-journal

# 3. 如果冒烟测试失败，查看特定 Hook 的日志
kubectl -n default logs job/daily-journal-postsync-smoke-test

# 4. 快速查看当前有哪些残留的 Hook Job
kubectl -n default get jobs -o json | jq '.items[] | select(.metadata.annotations["argocd.argoproj.io/hook"] != null) | .metadata.name'
```



## 八、 最佳实践总结

1. **清理策略是灵魂**：`BeforeHookCreation` 是最常用的策略，它可以防止重复同步时因为资源名冲突导致同步失败。对于排障用的 Job，则用 `HookFailed` 保留现场
2. **波次控制依赖**：只要同一阶段有多个任务，一定要用 `sync-wave` 明确依赖，尤其是数据库配置先行、业务测试后置的场景
3. **敏感信息不要硬编码**：无论是 DB 密码还是告警 Webhook 的 Token，坚决通过 K8s Secret 注入，在 Job 中通过 `valueFrom` 引用

通过引入 Argo CD Hooks，你的 GitOps 交付不再是一堆冰冷的 Deployment YAML，而是一条具备**自检能力**和**完整生命周期管理**的现代化交付流水线
