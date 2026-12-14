---
layout:     post
title:      GMCR 冲突博弈图模型的 Python 实现
subtitle:   Nash、GMR、SMR、SEQ、SSEQ 五种稳定性判断
date:       2026-02-24
author:     查无此人_WZH
header-img: img/post-bg-hacker.jpg
catalog:    true
tags:
    - Python
    - 博弈论
    - GMCR
---

﻿本文将会讲解原始图模型框架下的五种稳定性判断代码实现包含：纳什均衡(Nash)、一般超理性均衡(GMR)、对称超理性均衡(SMR)、序列均衡(SEQ)、对称序列均衡(SSEQ)

## 一、符号约定

- s：当前状态
- k：决策者（我方）
- q：对手（其余决策者）
- R_k(s)：决策者 (k) 从状态 (s) 可单边移动到达的状态集合
- s \ge_k s'：对决策者 (k)，状态 (s) 不劣于 (s')

## 二、稳定性定义

### 定义 1 纳什均衡（Nash）

```text
s\in S_{\text{Nash}}^k \iff R_k(s)=\emptyset
```

一步稳定。

含义：决策者 (k) 没有任何单边改进可走，因此保持不动。

### 定义 2 一般超理性均衡（GMR）

```text
s\in S_{\text{GMR}}^k \iff \forall s_1\in R_k(s),\ \exists s_2\in R_q(s_1),\ s.t.\ s\ge_k s_2
```

两步稳定。

含义：只要 (k) 想动，对手 (q) 就会任意反击（不计代价），使 (k) 最终不优于原状态。

### 定义 3 对称超理性均衡（SMR）

```text
s\in S_{\text{SMR}}^k \iff
\begin{cases}
\forall s_1\in R_k(s),\ \exists s_2\in R_q(s_1),\ s\ge_k s_2 \\
\forall s_3\in R_k(s_2),\ s\ge_k s_3
\end{cases}
```

三步稳定。

在 GMR 基础上，(k) 再判断：被反击后自己也无法再改进，因此不动。

### 定义 4 序列均衡（SEQ）

```text
s\in S_{\text{SEQ}}^k \iff \forall s_1\in R_k(s),\ \exists s_2\in R_q(s_1),\ s.t.\ s\ge_k s_2
```

⚠️ 注意：传统 SEQ 与 GMR 形式相同，区别在图模型与可达集构造逻辑。

两步稳定。

对手只做改进型、理性反击，更贴近现实决策。

### 定义 5 对称序列均衡（SSEQ）

```text
s\in S_{\text{SSEQ}}^k \iff
\begin{cases}
\forall s_1\in R_k(s),\ \exists s_2\in R_q(s_1),\ s\ge_k s_2 \\
\forall s_3\in R_k(s_2),\ s\ge_k s_3
\end{cases}
```

三步稳定。

在 SEQ 基础上，(k) 预判被反击后自己无法再改进。

## 三、代码实现

### 3.1 基础信息

```python
# 假设已知决策者及其策略、策略偏好、以及初始状态等信息，具体信息格式以 GMCR+ 官方案例为例
gmcr_data = {"decisionMakers": [{"name": "US", "options": [0, 1],
                         "preferences": [[[2, "Y"]], [[3, "N"]], {"compound": True, "members": [[[0, "N"], [2, "Y"]]]},
                                         [[1, "N"], [2, "Y"]], [[0, "Y"], [3, "Y"]], [[1, "Y"], [3, "Y"]],
                                         {"compound": True,
                                          "members": [[[0, "Y"], [2, "N"]], [[1, "Y"], [3, "N"]], [[0, "Y"], [3, "N"]],
                                                      [[1, "Y"], [2, "N"]]]}, [[0, "N"], [2, "N"], [3, "N"]],
                                         [[1, "N"], [2, "N"], [3, "N"]]],
                         "payoffs": [5, 7, 8, 6, 12, 10, 11, 9, 1, 3, 2, 4], "misperceptions": []},
                        {"name": "USSR", "options": [2, 3], "preferences": [[[3, "N"]], {"compound": True, "members": [
                            [[0, "Y"], [3, "Y"]], [[0, "N"], [3, "N"]], [[0, "Y"], [3, "N"]]]}, {"compound": True,
                                                                                                 "members": [[[1, "Y"],
                                                                                                              [3, "Y"]],
                                                                                                             [[1, "N"],
                                                                                                              [3, "N"]],
                                                                                                             [[1, "Y"],
                                                                                                              [3,
                                                                                                               "N"]]]},
                                                                            [[0, "N"], [3, "N"]], [[1, "N"], [3, "N"]],
                                                                            {"compound": True,
                                                                             "members": [[[1, "Y"], [2, "Y"]],
                                                                                         [[1, "N"], [2, "N"]],
                                                                                         [[0, "Y"], [2, "Y"]]]},
                                                                            [[1, "Y"], [2, "N"], [3, "N"]],
                                                                            [[0, "Y"], [1, "N"], [2, "Y"], [3, "N"]]],
                         "payoffs": [12, 7, 9, 5, 11, 8, 10, 6, 1, 3, 2, 4], "misperceptions": []}],
     "coalitions": [0, 1], "coalitionsFull": [{"name": "US", "options": [0, 1]}, {"name": "USSR", "options": [2, 3]}],
     "options": [{"name": "Air Strike", "permittedDirection": "fwd"},
                 {"name": "Blockade", "permittedDirection": "both"}, {"name": "Withdraw", "permittedDirection": "both"},
                 {"name": "Escalate", "permittedDirection": "both"}], "infeasibles": [[[2, "Y"], [3, "Y"]]]}
```

### 3.2 改良可达集计算

```python

# =============================================================================
# 1. 工具：生成选项所有状态 → 过滤不可行 → 得到可行状态
# =============================================================================
def generate_all_states(n_options=4):
    states = []
    for b0 in [0, 1]:
        for b1 in [0, 1]:
            for b2 in [0, 1]:
                for b3 in [0, 1]:
                    states.append((b0, b1, b2, b3))
    return states

def state_matches_condition(state: tuple, cond: list) -> bool:
    for (opt_idx, yn) in cond:
        val = state[opt_idx]
        if yn == "Y" and val != 1:
            return False
        if yn == "N" and val != 0:
            return False
    return True

def is_infeasible(state: tuple, infeas_conds: list) -> bool:
    for cond in infeas_conds:
        if state_matches_condition(state, cond):
            return True
    return False

all_states = generate_all_states(4)
infeas_conds = gmcr_data["infeasibles"]
feasible_states = [s for s in all_states if not is_infeasible(s, infeas_conds)]

# =============================================================================
# 2. 从 payoff 构建「偏好序」：数字越大越偏好
# =============================================================================
def get_preference_order(payoffs: List[int]) -> List[tuple]:
    indexed = list(enumerate(payoffs))
    indexed.sort(key=lambda x: (-x[1], x[0]))
    return [feasible_states[i] for i, v in indexed]

dm_list = gmcr_data["decisionMakers"]
US = dm_list[0]
USSR = dm_list[1]

US_pref_order = get_preference_order(US["payoffs"])
USSR_pref_order = get_preference_order(USSR["payoffs"])

pref_map = {
    "US": {s: i for i, s in enumerate(US_pref_order)},
    "USSR": {s: i for i, s in enumerate(USSR_pref_order)}
}

def is_preferred_or_equal(dm: str, s: tuple, s_star: tuple) -> bool:
    return pref_map[dm][s_star] >= pref_map[dm][s]

def is_strictly_preferred(dm: str, s: tuple, s_star: tuple) -> bool:
    return pref_map[dm][s_star] > pref_map[dm][s]

# =============================================================================
# 3. 传统 GMCR 核心：改良可达集 R_i(s)
#    只改变 DM 自己控制的选项，且严格更偏好，一步可达
# =============================================================================
def get_controlled_options(dm_name: str) -> List[int]:
    for dm in dm_list:
        if dm["name"] == dm_name:
            return dm["options"].copy()
    return []

def improved_reachable(dm: str, s: tuple) -> Set[tuple]:
    controlled = get_controlled_options(dm)
    reach = set()
    for s_star in feasible_states:
        if s_star == s:
            continue
        # 只改自己控制的选项，其他不变
        same = True
        for opt in [0,1,2,3]:
            if opt not in controlled and s[opt] != s_star[opt]:
                same = False
                break
        if not same:
            continue
        if is_strictly_preferred(dm, s, s_star):
            reach.add(s_star)
    return reach

# 构建所有 DM 的 R：dict[dm][s] = set of states
R = {dm: {s: improved_reachable(dm, s) for s in feasible_states}
     for dm in ["US", "USSR"]}

```

### 3.3 均衡判断

```python
def is_Nash(dm: str, s: tuple) -> bool:
    return len(R[dm][s]) == 0

def is_GMR(dm: str, opp: str, s: tuple) -> bool:
    for s1 in R[dm][s]:
        has_counter = False
        for s2 in R[opp][s1]:
            if is_preferred_or_equal(dm, s, s2):
                has_counter = True
                break
        if not has_counter:
            return False
    return True

def is_SMR(dm: str, opp: str, s: tuple) -> bool:
    if not is_GMR(dm, opp, s):
        return False
    for s1 in R[dm][s]:
        for s2 in R[opp][s1]:
            if is_preferred_or_equal(dm, s, s2):
                for s3 in R[dm][s2]:
                    if not is_preferred_or_equal(dm, s, s3):
                        return False
    return True

def is_SEQ(dm: str, opp: str, s: tuple) -> bool:
    return is_GMR(dm, opp, s)

def is_SSEQ(dm: str, opp: str, s: tuple) -> bool:
    return is_SMR(dm, opp, s)
```

### 3.4 封装后的总体实现

```python
from typing import List, Dict, Set, Tuple, Any

def analyze_gmcr_stability(gmcr_data: Dict[str, Any]) -> List[Dict[str, Any]]:
    def generate_all_states(n_options=4) -> List[Tuple[int, ...]]:
        """生成所有2^4=16个状态（0/1组合）"""
        states = []
        for b0 in [0, 1]:
            for b1 in [0, 1]:
                for b2 in [0, 1]:
                    for b3 in [0, 1]:
                        states.append((b0, b1, b2, b3))
        return states

    def state_matches_condition(state: Tuple[int, ...], cond: list) -> bool:
        """判断状态是否满足某个条件（如不可行条件）"""
        for (opt_idx, yn) in cond:
            val = state[opt_idx]
            if yn == "Y" and val != 1:
                return False
            if yn == "N" and val != 0:
                return False
        return True

    def is_infeasible(state: Tuple[int, ...], infeas_conds: list) -> bool:
        """判断状态是否为不可行状态"""
        for cond in infeas_conds:
            if state_matches_condition(state, cond):
                return True
        return False

    def get_preference_order(payoffs: List[int], feasible_states: List[Tuple[int, ...]]) -> List[Tuple[int, ...]]:
        """从payoff构建偏好序（数字越大越偏好）"""
        indexed = list(enumerate(payoffs))
        indexed.sort(key=lambda x: (-x[1], x[0]))
        return [feasible_states[i] for i, v in indexed]

    def get_controlled_options(dm_list: List[Dict[str, Any]], dm_name: str) -> List[int]:
        """获取指定决策者控制的选项索引"""
        for dm in dm_list:
            if dm["name"] == dm_name:
                return dm["options"].copy()
        return []

    def improved_reachable(dm: str, s: Tuple[int, ...], feasible_states: List[Tuple[int, ...]], 
                           pref_map: Dict[str, Dict[Tuple[int, ...], int]], 
                           dm_list: List[Dict[str, Any]]) -> Set[Tuple[int, ...]]:
        """计算改良可达集：仅改自身控制选项+严格更偏好"""
        controlled = get_controlled_options(dm_list, dm)
        reach = set()
        for s_star in feasible_states:
            if s_star == s:
                continue
            # 非自身控制的选项必须保持不变
            same = True
            for opt in [0,1,2,3]:
                if opt not in controlled and s[opt] != s_star[opt]:
                    same = False
                    break
            if not same:
                continue
            # 严格更偏好才加入可达集
            if pref_map[dm][s_star] > pref_map[dm][s]:
                reach.add(s_star)
        return reach

    def is_Nash(dm: str, s: Tuple[int, ...], R: Dict[str, Dict[Tuple[int, ...], Set[Tuple[int, ...]]]]) -> bool:
        """判断是否满足Nash均衡"""
        return len(R[dm][s]) == 0

    def is_GMR(dm: str, opp: str, s: Tuple[int, ...], R: Dict[str, Dict[Tuple[int, ...], Set[Tuple[int, ...]]]],
               pref_map: Dict[str, Dict[Tuple[int, ...], int]]) -> bool:
        """判断是否满足GMR均衡"""
        for s1 in R[dm][s]:
            has_counter = False
            for s2 in R[opp][s1]:
                if pref_map[dm][s2] >= pref_map[dm][s]:
                    has_counter = True
                    break
            if not has_counter:
                return False
        return True

    def is_SMR(dm: str, opp: str, s: Tuple[int, ...], R: Dict[str, Dict[Tuple[int, ...], Set[Tuple[int, ...]]]],
               pref_map: Dict[str, Dict[Tuple[int, ...], int]]) -> bool:
        """判断是否满足SMR均衡"""
        if not is_GMR(dm, opp, s, R, pref_map):
            return False
        for s1 in R[dm][s]:
            for s2 in R[opp][s1]:
                if pref_map[dm][s2] >= pref_map[dm][s]:
                    for s3 in R[dm][s2]:
                        if not (pref_map[dm][s3] >= pref_map[dm][s]):
                            return False
        return True

    def is_SEQ(dm: str, opp: str, s: Tuple[int, ...], R: Dict[str, Dict[Tuple[int, ...], Set[Tuple[int, ...]]]],
               pref_map: Dict[str, Dict[Tuple[int, ...], int]]) -> bool:
        """判断是否满足SEQ均衡（与GMR逻辑一致）"""
        return is_GMR(dm, opp, s, R, pref_map)

    def is_SSEQ(dm: str, opp: str, s: Tuple[int, ...], R: Dict[str, Dict[Tuple[int, ...], Set[Tuple[int, ...]]]],
                pref_map: Dict[str, Dict[Tuple[int, ...], int]]) -> bool:
        """判断是否满足SSEQ均衡（与SMR逻辑一致）"""
        return is_SMR(dm, opp, s, R, pref_map)

    # ===================== 核心逻辑执行 =====================
    # 1. 生成所有状态并过滤不可行状态
    all_states = generate_all_states(4)
    infeas_conds = gmcr_data["infeasibles"]
    feasible_states = [s for s in all_states if not is_infeasible(s, infeas_conds)]
    
    # 2. 提取决策者信息
    dm_list = gmcr_data["decisionMakers"]
    US = next(dm for dm in dm_list if dm["name"] == "US")
    USSR = next(dm for dm in dm_list if dm["name"] == "USSR")
    
    # 3. 构建偏好序和偏好映射
    US_pref_order = get_preference_order(US["payoffs"], feasible_states)
    USSR_pref_order = get_preference_order(USSR["payoffs"], feasible_states)
    pref_map = {
        "US": {s: i for i, s in enumerate(US_pref_order)},
        "USSR": {s: i for i, s in enumerate(USSR_pref_order)}
    }
    
    # 4. 构建改良可达集
    R = {}
    for dm_name in ["US", "USSR"]:
        R[dm_name] = {}
        for s in feasible_states:
            R[dm_name][s] = improved_reachable(dm_name, s, feasible_states, pref_map, dm_list)
    
    # 5. 分析每个状态的稳定性
    results = []
    for s in feasible_states:
        # US的稳定性
        nash_us = is_Nash("US", s, R)
        gmr_us = is_GMR("US", "USSR", s, R, pref_map)
        smr_us = is_SMR("US", "USSR", s, R, pref_map)
        seq_us = is_SEQ("US", "USSR", s, R, pref_map)
        sseq_us = is_SSEQ("US", "USSR", s, R, pref_map)
        
        # USSR的稳定性
        nash_ussr = is_Nash("USSR", s, R)
        gmr_ussr = is_GMR("USSR", "US", s, R, pref_map)
        smr_ussr = is_SMR("USSR", "US", s, R, pref_map)
        seq_ussr = is_SEQ("USSR", "US", s, R, pref_map)
        sseq_ussr = is_SSEQ("USSR", "US", s, R, pref_map)
        
        # 封装单个状态的结果
        state_result = {
            "state": s,
            "US": {
                "Nash": nash_us,
                "GMR": gmr_us,
                "SMR": smr_us,
                "SEQ": seq_us,
                "SSEQ": sseq_us
            },
            "USSR": {
                "Nash": nash_ussr,
                "GMR": gmr_ussr,
                "SMR": smr_ussr,
                "SEQ": seq_ussr,
                "SSEQ": sseq_ussr
            }
        }
        results.append(state_result)
    
    return results

# ===================== 测试调用示例 =====================
if __name__ == "__main__":
    gmcr_data = {
        "decisionMakers": [
            {
                "name": "US",
                "options": [0, 1],
                "preferences": [
                    [[2, "Y"]],
                    [[3, "N"]],
                    {"compound": True, "members": [[[0, "N"], [2, "Y"]]]},
                    [[1, "N"], [2, "Y"]],
                    [[0, "Y"], [3, "Y"]],
                    [[1, "Y"], [3, "Y"]],
                    {"compound": True, "members": [
                        [[0, "Y"], [2, "N"]], [[1, "Y"], [3, "N"]],
                        [[0, "Y"], [3, "N"]], [[1, "Y"], [2, "N"]]
                    ]},
                    [[0, "N"], [2, "N"], [3, "N"]],
                    [[1, "N"], [2, "N"], [3, "N"]]
                ],
                "payoffs": [5, 7, 8, 6, 12, 10, 11, 9, 1, 3, 2, 4],
            },
            {
                "name": "USSR",
                "options": [2, 3],
                "preferences": [
                    [[3, "N"]],
                    {"compound": True, "members": [
                        [[0, "Y"], [3, "Y"]], [[0, "N"], [3, "N"]], [[0, "Y"], [3, "N"]]
                    ]},
                    {"compound": True, "members": [
                        [[1, "Y"], [3, "Y"]], [[1, "N"], [3, "N"]], [[1, "Y"], [3, "N"]]
                    ]},
                    [[0, "N"], [3, "N"]],
                    [[1, "N"], [3, "N"]],
                    {"compound": True, "members": [
                        [[1, "Y"], [2, "Y"]], [[1, "N"], [2, "N"]], [[0, "Y"], [2, "Y"]]
                    ]},
                    [[1, "Y"], [2, "N"], [3, "N"]],
                    [[0, "Y"], [1, "N"], [2, "Y"], [3, "N"]]
                ],
                "payoffs": [12, 7, 9, 5, 11, 8, 10, 6, 1, 3, 2, 4],
            }
        ],
        "options": [
            {"name": "Air Strike"},
            {"name": "Blockade"},
            {"name": "Withdraw"},
            {"name": "Escalate"}
        ],
        "infeasibles": [[[2, "Y"], [3, "Y"]]]
    }
 
    stability_results = analyze_gmcr_stability(gmcr_data)
    print("="*80)
    print("GMCR 传统稳定性分析结果")
    print("="*80)
    for res in stability_results:
        print(f"\n状态: {res['state']}")
        print(f"  US  - Nash: {res['US']['Nash']}, GMR: {res['US']['GMR']}, SMR: {res['US']['SMR']}, SEQ: {res['US']['SEQ']}, SSEQ: {res['US']['SSEQ']}")
        print(f"  USSR - Nash: {res['USSR']['Nash']}, GMR: {res['USSR']['GMR']}, SMR: {res['USSR']['SMR']}, SEQ: {res['USSR']['SEQ']}, SSEQ: {res['USSR']['SSEQ']}")
```

### 3.5 运行结果

```text
================================================================================
GMCR 传统稳定性分析结果
================================================================================
状态: (0, 0, 0, 0)
  US  - Nash: False, GMR: True, SMR: True, SEQ: True, SSEQ: True
  USSR - Nash: False, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (0, 0, 0, 1)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (0, 0, 1, 0)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (0, 1, 0, 0)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (0, 1, 0, 1)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (0, 1, 1, 0)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (1, 0, 0, 0)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
状态: (1, 0, 0, 1)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
状态: (1, 0, 1, 0)
  US  - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
  USSR - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (1, 1, 0, 0)
  US  - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
  USSR - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
状态: (1, 1, 0, 1)
  US  - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
  USSR - Nash: True, GMR: True, SMR: True, SEQ: True, SSEQ: True
状态: (1, 1, 1, 0)
  US  - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
  USSR - Nash: False, GMR: False, SMR: False, SEQ: False, SSEQ: False
```


## 小结

这份代码把 GMCR 的图模型拆成“状态生成 → 不可行状态过滤 → 偏好序 → 改良可达集 → 稳定性判断”几个部分。五种稳定性中，Nash 只看一步，GMR/SEQ 看两步，SMR/SSEQ 看三步；SEQ 与 GMR、SSEQ 与 SMR 在当前实现中逻辑一致，区别主要在可达集的构造方式。实际使用时，把 `decisionMakers`、`options` 和 `infeasibles` 按案例填好即可复用。
