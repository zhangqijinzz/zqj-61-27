# 情景完成数据流设计文档

## 1. 数据流概述

"情景完成"是应用的核心节点，用户在 [TheaterPlay.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/TheaterPlay.tsx) 中完成最后一个场景的选择后，将触发一条贯穿多个模块的状态更新链路。这条链路的执行顺序和依赖关系对后续迭代维护至关重要。

```
触发点 → 核心状态更新 → 本地存储 → 下游页面响应刷新
   ↓            ↓            ↓             ↓
用户选择  →  completeScenario  →  saveToLocalStorage  →  主页/技能/徽章/剧场/布局
```

---

## 2. 触发点与核心执行链路

### 2.1 触发入口

**文件**: [TheaterPlay.tsx#L40-L57](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/TheaterPlay.tsx#L40-L57)

```typescript
function handleContinue() {
  if (!selectedOption) return;

  if (selectedOption.nextSceneId === null) {
    // 情景结束，触发完成逻辑
    completeScenario(scenario.id, choices);
    navigate(`/theater/${scenario.id}/review`, { state: { choices } });
    return;
  }
  // ... 继续下一个场景
}
```

**触发条件**:
- 用户在最后一个场景选择选项后
- 该选项的 `nextSceneId === null`（标记为情景终点）
- 点击"继续"按钮

### 2.2 核心执行逻辑

**文件**: [useGameStore.ts#L81-L104](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L81-L104)

```typescript
completeScenario: (scenarioId, choices) => {
  const state = get();
  if (!state.userProfile) return;

  // 步骤1: 创建情景完成记录
  const result: ScenarioResult = {
    scenarioId,
    choices,
    completedAt: new Date().toISOString(),
  };

  // 步骤2: 计算新等级和称号
  const newLevel = state.userProfile.level + 1;
  const newTitle = getTitleByLevel(newLevel);

  // 步骤3: 原子性状态更新
  set({
    scenarioResults: [...state.scenarioResults, result],
    userProfile: {
      ...state.userProfile,
      level: newLevel,
      title: newTitle,
      completedScenarios: [...state.userProfile.completedScenarios, scenarioId],
    },
  });

  // 步骤4: 持久化到本地存储
  saveToLocalStorage(get());
},
```

---

## 3. 状态变更顺序与存储读写时机

### 3.1 内存状态变更顺序（原子性）

| 顺序 | 操作内容 | 状态字段 | 依赖 |
|------|---------|---------|------|
| 1 | 追加情景完成记录 | `scenarioResults` | 无 |
| 2 | 提升角色等级 | `userProfile.level` | 原 level + 1 |
| 3 | 更新角色称号 | `userProfile.title` | 新 level 通过 `getTitleByLevel()` 映射 |
| 4 | 记录已完成情景ID | `userProfile.completedScenarios` | 原数组追加新ID |

**注意**: 以上4个操作在单个 `set()` 调用中原子执行，确保状态一致性。

### 3.2 称号等级映射规则

**文件**: [useGameStore.ts#L7-L12](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L7-L12)

```typescript
function getTitleByLevel(level: number): string {
  if (level <= 2) return '初出茅庐的爸爸';
  if (level <= 4) return '渐入佳境的爸爸';
  if (level <= 6) return '得心应手的爸爸';
  return '传说中的超级爸爸';
}
```

### 3.3 本地存储读写时机

**存储 Key**: `dad-adventure-state`

**文件**: [useGameStore.ts#L14-L32](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L14-L32)

| 时机 | 操作 | 位置 |
|------|------|------|
| 应用启动 | 读取并恢复状态 | 第56行 `loadFromLocalStorage()` |
| 情景完成后 | 写入完整状态 | 第103行 `saveToLocalStorage(get())` |
| 技能解锁后 | 写入完整状态 | 第122行 |
| 任务切换后 | 写入完整状态 | 第155行 |
| 重置游戏 | 删除存储 | 第217行 |

**写入数据结构**:
```typescript
interface GameState {
  userProfile: UserProfile | null;
  scenarioResults: ScenarioResult[];
  missions: Mission[];
  posts: TreeHolePost[];
}
```

---

## 4. 下游模块依赖与刷新机制

### 4.1 响应式刷新原理

应用使用 **Zustand** 状态管理库，所有订阅了相关状态字段的组件会在 `set()` 调用后自动重新渲染。

### 4.2 各模块刷新详情

#### 4.2.1 主页 Home.tsx

**文件**: [Home.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx)

**订阅状态**:
- `userProfile` (level, title, completedScenarios, unlockedSkills)
- `missions`

**刷新内容**:

| 模块 | 计算逻辑 | 依赖字段 |
|------|---------|---------|
| 角色等级展示 | `userProfile.level` + `userProfile.title` | level, title |
| 情景进度条 | `completedScenarios.length / scenarios.length * 100` | completedScenarios |
| 技能进度条 | `unlockedSkills.length / skills.length * 100` | unlockedSkills |
| 任务进度条 | `completedMissions / totalMissions * 100` | missions |
| 每日情景推荐 | 从 `scenarios` 中筛选未完成的随机一个 | completedScenarios |
| 每日技能推荐 | 从 `skills` 中筛选前置技能已满足的未解锁随机一个 | unlockedSkills |

**代码位置**:
- 情景进度: [Home.tsx#L36-L44](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx#L36-L44)
- 技能进度: [Home.tsx#L46-L54](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx#L46-L54)
- 任务进度: [Home.tsx#L56-L64](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx#L56-L64)
- 每日情景推荐: [Home.tsx#L66-L73](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx#L66-L73)
- 每日技能推荐: [Home.tsx#L75-L84](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx#L75-L84)

#### 4.2.2 剧场列表 Theater.tsx

**文件**: [Theater.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Theater.tsx)

**订阅状态**: `userProfile.completedScenarios`

**刷新内容**: 每个情景卡片显示"✅ 已完成"标记

**代码位置**: [Theater.tsx#L75-L99](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Theater.tsx#L75-L99)

#### 4.2.3 顶部导航 Layout.tsx

**文件**: [Layout.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/components/Layout.tsx)

**订阅状态**: `userProfile.nickname`, `userProfile.level`

**刷新内容**: 右上角用户昵称和等级徽章

**代码位置**: [Layout.tsx#L24-L33](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/components/Layout.tsx#L24-L33)

#### 4.2.4 技能树 Skills.tsx

**文件**: [Skills.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Skills.tsx)

**订阅状态**: `userProfile.unlockedSkills`

**刷新内容**:
- 技能卡片解锁状态（已解锁/锁定/可解锁）
- 前置技能满足判断
- "🔓 可解锁" 标记显示

**代码位置**:
- 解锁状态判断: [Skills.tsx#L53-L56](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Skills.tsx#L53-L56)
- 卡片渲染逻辑: [Skills.tsx#L135-L188](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Skills.tsx#L135-L188)

#### 4.2.5 徽章墙 Badges.tsx

**文件**: [Badges.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Badges.tsx)

**订阅状态**: `userProfile.earnedBadges`

**刷新内容**:
- 徽章已获得/未获得状态
- 已获得徽章数量统计

**代码位置**: [Badges.tsx#L30-L40](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Badges.tsx#L30-L40)

---

## 5. 关键决策节点

### 5.1 技能解锁触发时机

**当前设计**: 技能解锁不与情景完成直接关联，需要用户主动在技能树页面点击解锁。

**触发点**: [Skills.tsx#L79-L84](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Skills.tsx#L79-L84)

```typescript
const handleConfirmUnlock = () => {
  if (!confirmSkillId) return;
  unlockSkill(confirmSkillId);  // 独立的状态更新
  setConfirmSkillId(null);
  navigate(`/skills/${confirmSkillId}`);
};
```

**技能解锁副作用** ([useGameStore.ts#L106-L123](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L106-L123)):
1. 等级 + 1
2. 更新称号
3. 添加到 `unlockedSkills`
4. 添加对应徽章到 `earnedBadges`

### 5.2 徽章获取规则

**当前设计**: 徽章仅与技能解锁绑定，每解锁一个技能获得对应徽章。

**徽章ID格式**: `${skillId}-badge`

**示例**: 解锁 `skill-hair-tying` → 获得 `skill-hair-tying-badge`

### 5.3 每日推荐刷新策略

**当前设计**: 每次页面渲染时通过 `useMemo` 重新计算，基于当前 `userProfile` 状态。

**特点**:
- 不使用定时器，完全依赖状态变更触发
- 随机选择算法在每次状态变更后重新执行
- 如用户停留在主页，情景完成后推荐内容会自动刷新

---

## 6. 异常路径分析

### 6.1 本地存储写入失败

**代码位置**: [useGameStore.ts#L14-L20](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L14-L20)

```typescript
function saveToLocalStorage(state: GameState) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  } catch {
    // 静默忽略
  }
}
```

**风险**:
- 存储配额耗尽（localStorage 通常 5MB 限制）
- 隐私浏览模式限制
- 序列化失败（循环引用等）

**当前处理**: 静默捕获异常，不通知用户，不重试。

**潜在问题**: 内存状态与持久化状态不一致，刷新页面后数据丢失。

### 6.2 数据格式版本不兼容

**代码位置**: [useGameStore.ts#L22-L32](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L22-L32)

```typescript
function loadFromLocalStorage(): GameState | null {
  try {
    const data = localStorage.getItem(STORAGE_KEY);
    if (data) {
      return JSON.parse(data);  // 无版本检查和字段迁移
    }
  } catch {
    // 静默忽略
  }
  return null;
}
```

**风险场景**:
- 应用升级后新增字段，但旧数据缺少该字段
- 字段类型变更（如 string → number）
- 字段重命名或删除

**当前处理**: 直接 `JSON.parse`，无版本号、无迁移逻辑。

**潜在问题**: 运行时类型错误，页面白屏。

### 6.3 短时间内连续完成情景（并发）

**风险场景**:
- 用户快速连续完成多个情景（如通过浏览器返回快速操作）
- 网络延迟下的重复点击（虽然当前是纯前端，但状态更新也可能有竞态）

**竞态分析**:
```typescript
// 情景A完成
get() → 读取 level = 1
set() → 写入 level = 2

// 情景B完成（在A的set执行前调用）
get() → 读取 level = 1 （读取了旧值！）
set() → 写入 level = 2 （应该是3！）
```

**当前处理**: 无并发保护，依赖 `get()` 和 `set()` 的同步执行。

**Zustand 特性**: 单线程 JavaScript 中 `get()` + `set()` 是同步的，只要不引入异步操作，不会有竞态。但如果未来添加异步逻辑（如 API 调用），需要注意。

### 6.4 空用户档案防护

**代码位置**: [useGameStore.ts#L82-L83](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts#L82-L83)

```typescript
const state = get();
if (!state.userProfile) return;  // 提前返回，不执行后续操作
```

**防护场景**: 用户未完成引导流程（Onboarding）时，直接访问情景页面。

---

## 7. 数据流时序图

```
用户操作
   ↓
[TheaterPlay] handleContinue(nextSceneId === null)
   ↓
[useGameStore] completeScenario(scenarioId, choices)
   ├─ get() → 读取当前状态
   ├─ 检查 userProfile 是否存在
   ├─ 创建 ScenarioResult
   ├─ 计算 newLevel = level + 1
   ├─ 计算 newTitle = getTitleByLevel(newLevel)
   ├─ set() → 原子更新4个字段
   │    ├─ scenarioResults.push(result)
   │    ├─ userProfile.level = newLevel
   │    ├─ userProfile.title = newTitle
   │    └─ userProfile.completedScenarios.push(scenarioId)
   └─ saveToLocalStorage(get()) → 持久化
         ↓ (Zustand 自动通知订阅者)
         ├─ [Home] 重新计算进度条 + 每日推荐
         ├─ [Theater] 更新已完成标记
         ├─ [Layout] 更新右上角等级显示
         ├─ [Skills] 更新技能解锁状态
         └─ [Badges] 更新徽章状态
```

---

## 8. 迭代建议

### 8.1 存储可靠性增强
- 添加存储失败重试机制
- 增加存储配额检查
- 失败时向用户展示提示

### 8.2 数据版本管理
- 添加 `schemaVersion` 字段
- 实现数据迁移函数 `migrateFromV1ToV2()`
- 启动时检查版本并执行迁移

### 8.3 并发安全
- 如添加后端 API，使用乐观锁或队列机制
- 防止重复提交可添加 `isCompleting` 状态锁

### 8.4 监控埋点
- 在 `completeScenario` 入口添加埋点
- 记录情景ID、选择路径、耗时
- 异常时上报错误信息

---

## 9. 相关文件索引

| 模块 | 文件路径 | 关键行号 |
|------|---------|---------|
| 状态管理 | [useGameStore.ts](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/store/useGameStore.ts) | L81-L104 (completeScenario) |
| 触发点 | [TheaterPlay.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/TheaterPlay.tsx) | L40-L57 (handleContinue) |
| 主页 | [Home.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Home.tsx) | L36-L84 (进度与推荐计算) |
| 剧场列表 | [Theater.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Theater.tsx) | L75-L99 (已完成标记) |
| 技能树 | [Skills.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Skills.tsx) | L53-L56 (解锁判断) |
| 徽章墙 | [Badges.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/pages/Badges.tsx) | L30-L40 (徽章计算) |
| 布局 | [Layout.tsx](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/components/Layout.tsx) | L24-L33 (用户信息) |
| 类型定义 | [index.ts](file:///Users/zqj/Desktop/zqj-61/zqj-61-代码理解-27/zqj-61-27/src/types/index.ts) | L3-L14 (UserProfile) |
