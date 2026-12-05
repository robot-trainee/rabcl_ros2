# rabcl_ros2
[![CI](https://github.com/rabbits-robotics/rabcl_ros2/actions/workflows/ci.yml/badge.svg)](https://github.com/rabbits-robotics/rabcl_ros2/actions/workflows/ci.yml)

Rabbits Common Library の ROS 2 向けラッパー。ROS 2 のメッセージと [rabcl](https://github.com/rabbits-robotics/rabcl) の共通プロトコル（`rabcl::protocol`）を相互に変換する。

## 構成

| ディレクトリ | 内容 |
|---|---|
| `include/rabcl_ros2/` / `src/` | `Convert`（共通プロトコルのメッセージ ⇔ `sensor_msgs/JointState`、`sensor_msgs/Imu`、`rabbits_msgs/MotorStatus`、`rabbits_msgs/ReferenceCommand`）、`Utils`（共通プロトコルより前の旧形式の変換） |
| `test/` | gtest |

## 使い方

### ROS 2 から

`rabbits_ws` の `default_package_list.repos` と、`rabbits_bringup` の `機体名.repos` に、rabcl と一緒に追加する。パッケージからは `package.xml` と `CMakeLists.txt` で `rabcl_ros2` に依存し、`#include <rabcl_ros2/convert.hpp>` で使う（[rabbits_bridge](https://github.com/rabbits-robotics/rabbits_bridge) が例）。

## ビルド・テスト

```bash
colcon build --packages-select rabcl_ros2
colcon test --packages-select rabcl_ros2
colcon test-result --verbose
```

テストは `test/` に gtest で置いている。

## 設計方針

- ROS 2 に固有の変換だけを置く。rabcl 自体を ROS 2 に依存させないため
- 機体の情報（関節名とモード名の並び）は持たない。呼び出し側が渡す

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
