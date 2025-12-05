# Distance Coloring Feature

## 概述

点云现在支持基于 `SCALAR_C2M_SIGNED_DISTANCES` 属性的距离着色功能。当启用此功能时，点的颜色将根据其距离值进行渐变着色。

## 颜色渐变方案

距离值在 `distanceMin` 和 `distanceMax` 之间按以下方式着色：

- **蓝色 (Blue)**: `distance < distanceMin` 或 `t = 0.0`
- **青色 (Cyan)**: `t ≈ 0.2`
- **绿色 (Green)**: `t ≈ 0.4`
- **黄色 (Yellow)**: `t ≈ 0.6`
- **橙色 (Orange)**: `t ≈ 0.8`
- **红色 (Red)**: `distance > distanceMax` 或 `t = 1.0`

其中 `t = (distance - distanceMin) / (distanceMax - distanceMin)`

## 使用方法

### 1. 设置颜色模式为 DISTANCE

```typescript
import { PointColorType } from '@pnext/three-loader';

// 设置材质的颜色模式为距离着色
material.pointColorType = PointColorType.DISTANCE;
```

### 2. 设置距离范围

```typescript
// 设置最小距离值（蓝色）
material.distanceMin = -0.5;

// 设置最大距离值（红色）
material.distanceMax = 0.5;
```

### 完整示例

```typescript
import { Potree, PointColorType } from '@pnext/three-loader';

// 加载点云
const pointcloud = await Potree.loadPointCloud('cloud.js', (url) => `${baseUrl}/${url}`);

// 获取材质
const material = pointcloud.material;

// 启用距离着色
material.pointColorType = PointColorType.DISTANCE;

// 设置距离范围
// 小于 -0.5 的点显示为蓝色
// 大于 0.5 的点显示为红色
// 中间值按渐变显示
material.distanceMin = -0.5;
material.distanceMax = 0.5;

// 将点云添加到场景
scene.add(pointcloud);
```

## 点击获取距离值

使用 picker 点击点时，可以获取该点的距离值：

```typescript
import { PointCloudOctreePicker } from '@pnext/three-loader';

const picker = new PointCloudOctreePicker(renderer, camera, scene, [pointcloud]);

// 在点击事件中
const result = picker.pick(mouse, { pickWindowSize: 17 });

if (result) {
  console.log('Distance value:', result.point.distance);
  console.log('Position:', result.point.position);
  console.log('Color:', result.point.color);
}
```

## 注意事项

1. **数据要求**: 点云数据必须包含 `SCALAR_C2M_SIGNED_DISTANCES` 属性
2. **性能**: 距离着色在 GPU 上计算，性能开销极小
3. **范围设置**: 合理设置 `distanceMin` 和 `distanceMax` 以获得最佳可视化效果
4. **动态调整**: 可以在运行时动态修改距离范围，材质会自动更新

## API 参考

### PointColorType.DISTANCE

新增的颜色模式枚举值：

```typescript
enum PointColorType {
  // ... 其他模式
  DISTANCE = 14,
}
```

### Material Properties

```typescript
interface PointCloudMaterial {
  // 距离着色的最小值（蓝色）
  distanceMin: number;

  // 距离着色的最大值（红色）
  distanceMax: number;

  // 颜色模式
  pointColorType: PointColorType;
}
```

### PickPoint Interface

```typescript
interface PickPoint {
  position?: Vector3;
  normal?: Vector3;
  color?: Color;
  // 距离值（当点云包含 SCALAR_C2M_SIGNED_DISTANCES 属性时可用）
  distance?: number;
}
```

## 调试

如果距离着色不工作，请检查：

1. 点云数据是否包含 `SCALAR_C2M_SIGNED_DISTANCES` 属性
2. `distanceMin` 和 `distanceMax` 是否设置正确
3. 查看浏览器控制台是否有相关错误信息
4. 确认 `pointColorType` 已设置为 `PointColorType.DISTANCE`

## 统计功能

### 获取距离范围内点的统计

您可以使用 `getDistanceStatistics()` 方法来统计位于 `distanceMin` 和 `distanceMax` 之间的点的数量和比例：

```typescript
// 在渲染循环或需要统计的地方调用
const stats = pointcloud.getDistanceStatistics();

console.log('统计信息:', {
  总点数: stats.totalPoints,
  范围内点数: stats.pointsInRange,
  低于最小值点数: stats.pointsBelowMin,
  高于最大值点数: stats.pointsAboveMax,
  范围内比例: `${stats.percentageInRange.toFixed(2)}%`,
  低于最小值比例: `${stats.percentageBelowMin.toFixed(2)}%`,
  高于最大值比例: `${stats.percentageAboveMax.toFixed(2)}%`,
});
```

### 获取距离值的全局统计

使用 `getDistanceValueStatistics()` 方法获取所有可见点的距离值统计信息，帮助您确定合适的 `distanceMin` 和 `distanceMax`：

```typescript
const valueStats = pointcloud.getDistanceValueStatistics();

if (valueStats) {
  console.log('距离值统计:', {
    最小值: valueStats.min,
    最大值: valueStats.max,
    平均值: valueStats.mean,
    中位数: valueStats.median,
    总点数: valueStats.totalPoints,
  });

  // 根据统计信息自动设置合理的范围
  // 例如：使用平均值 ± 2倍标准差
  const range = valueStats.max - valueStats.min;
  material.distanceMin = valueStats.mean - range * 0.3;
  material.distanceMax = valueStats.mean + range * 0.3;
}
```

### 实时统计显示示例

```typescript
// HTML
<div id="stats-panel">
  <h4>距离统计</h4>
  <div id="stats-content"></div>
</div>

// JavaScript
function updateStatistics() {
  const stats = pointcloud.getDistanceStatistics();
  const statsContent = document.getElementById('stats-content');

  statsContent.innerHTML = `
    <p>总点数: ${stats.totalPoints.toLocaleString()}</p>
    <p>范围内点数: ${stats.pointsInRange.toLocaleString()} (${stats.percentageInRange.toFixed(2)}%)</p>
    <p style="color: blue;">低于最小值: ${stats.pointsBelowMin.toLocaleString()} (${stats.percentageBelowMin.toFixed(2)}%)</p>
    <p style="color: red;">高于最大值: ${stats.pointsAboveMax.toLocaleString()} (${stats.percentageAboveMax.toFixed(2)}%)</p>
  `;
}

// 在距离范围改变时更新统计
document.getElementById('distanceMin').addEventListener('input', () => {
  // ... 更新 material.distanceMin
  updateStatistics();
});

document.getElementById('distanceMax').addEventListener('input', () => {
  // ... 更新 material.distanceMax
  updateStatistics();
});

// 在渲染循环中定期更新（可选，可能影响性能）
function animate() {
  requestAnimationFrame(animate);

  pointcloud.update(camera);
  renderer.render(scene, camera);

  // 每秒更新一次统计（避免过于频繁）
  if (Date.now() % 1000 < 16) {
    updateStatistics();
  }
}
```

### 自动优化距离范围

```typescript
/**
 * 自动设置距离范围，使得大部分点（例如95%）落在范围内
 */
function autoAdjustDistanceRange(targetPercentage = 95) {
  const valueStats = pointcloud.getDistanceValueStatistics();
  if (!valueStats) return;

  // 使用百分位数方法
  // 先收集所有距离值
  let allDistances: number[] = [];
  for (const node of pointcloud.visibleNodes) {
    const geometry = node.sceneNode?.geometry;
    if (!geometry) continue;

    const distanceAttr = geometry.getAttribute('SCALAR_C2M_SIGNED_DISTANCES');
    if (!distanceAttr) continue;

    allDistances.push(...Array.from(distanceAttr.array as Float32Array));
  }

  if (allDistances.length === 0) return;

  // 排序
  allDistances.sort((a, b) => a - b);

  // 计算百分位数
  const lowerIndex = Math.floor((allDistances.length * (100 - targetPercentage)) / 200);
  const upperIndex = Math.floor((allDistances.length * (100 + targetPercentage)) / 200);

  material.distanceMin = allDistances[lowerIndex];
  material.distanceMax = allDistances[upperIndex];

  console.log(
    `自动调整距离范围: [${material.distanceMin.toFixed(3)}, ${material.distanceMax.toFixed(3)}]`,
  );
}

// 使用示例
autoAdjustDistanceRange(95); // 使95%的点落在颜色范围内
```

### API 参考 - 统计方法

#### `getDistanceStatistics()`

返回距离范围统计信息。

**返回值:**

```typescript
{
  totalPoints: number; // 总点数
  pointsInRange: number; // 在 [distanceMin, distanceMax] 范围内的点数
  pointsBelowMin: number; // 小于 distanceMin 的点数
  pointsAboveMax: number; // 大于 distanceMax 的点数
  percentageInRange: number; // 范围内点数的百分比
  percentageBelowMin: number; // 低于最小值点数的百分比
  percentageAboveMax: number; // 高于最大值点数的百分比
}
```

**注意:**

- 此方法只统计当前可见的节点
- 统计结果会随着相机移动和LOD变化而改变

#### `getDistanceValueStatistics()`

返回所有可见点的距离值统计信息。

**返回值:**

```typescript
{
  min: number;        // 最小距离值
  max: number;        // 最大距离值
  mean: number;       // 平均距离值
  median: number;     // 中位数
  totalPoints: number; // 总点数
} | null              // 如果没有距离数据则返回 null
```

**性能提示:**

- 此方法需要遍历所有可见点的距离值，对于大型点云可能较慢
- 建议在用户交互（如点击按钮）时调用，而不是在渲染循环中频繁调用
- 可以缓存结果，仅在视角大幅变化时重新计算
