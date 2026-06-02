# Pacman AI - Reinforcement Learning

Berkeley CS188 Pacman 强化学习项目，实现了三种强化学习算法。

## 算法

| 算法 | 文件 | 说明 |
|------|------|------|
| Value Iteration | `valueIterationAgents.py` | 基于 MDP 的值迭代求解 |
| Q-Learning | `qlearningAgents.py` | 表格型 Q-Learning 智能体 |
| Deep Q-Learning | `deepQLearningAgents.py` | 神经网络逼近 Q 函数的 DQN |

## 运行

```bash
# Q-Learning 训练
python pacman.py -p PacmanQAgent -x 2000 -n 2010 -l smallGrid

# Deep Q-Learning
python pacman.py -p PacmanDeepQAgent -x 2000 -n 2010 -l smallGrid

# Value Iteration
python gridworld.py -a value -i 100
```

## 依赖

- Python 3.x
- NumPy
- Matplotlib

## 文件结构

```
├── pacman.py              # 主游戏引擎
├── game.py                # 游戏逻辑
├── learningAgents.py      # 学习智能体基类
├── qlearningAgents.py     # Q-Learning 实现
├── deepQLearningAgents.py # Deep Q-Network 实现
├── valueIterationAgents.py# Value Iteration 实现
├── nn.py                  # 神经网络模块
├── model.py               # 模型定义
├── backend.py             # 经验回放缓冲区
├── featureExtractors.py   # 特征提取器
├── layouts/               # 地图布局
└── test_cases/            # 自动评分测试用例
```
