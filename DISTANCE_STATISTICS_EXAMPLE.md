# 距离统计功能使用示例

## 完整的 HTML + JavaScript 示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>点云距离统计示例</title>
    <style>
      body {
        margin: 0;
        overflow: hidden;
        font-family: Arial, sans-serif;
      }

      #canvas-container {
        width: 100vw;
        height: 100vh;
      }

      #controls {
        position: absolute;
        top: 20px;
        left: 20px;
        background: rgba(255, 255, 255, 0.95);
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        max-width: 350px;
      }

      h3 {
        margin-top: 0;
        color: #333;
      }

      .control-group {
        margin-bottom: 15px;
      }

      label {
        display: block;
        margin-bottom: 5px;
        font-weight: bold;
        color: #555;
      }

      input[type='number'],
      input[type='range'],
      select {
        width: 100%;
        padding: 8px;
        border: 1px solid #ddd;
        border-radius: 4px;
        box-sizing: border-box;
      }

      input[type='range'] {
        padding: 0;
      }

      .value-display {
        display: inline-block;
        margin-left: 10px;
        color: #666;
        font-size: 14px;
      }

      button {
        width: 100%;
        padding: 10px;
        background: #007bff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        font-size: 14px;
        margin-top: 10px;
      }

      button:hover {
        background: #0056b3;
      }

      #stats-panel {
        margin-top: 20px;
        padding: 15px;
        background: #f8f9fa;
        border-radius: 4px;
      }

      #stats-panel h4 {
        margin-top: 0;
        margin-bottom: 10px;
        color: #333;
      }

      .stat-row {
        display: flex;
        justify-content: space-between;
        margin-bottom: 8px;
        font-size: 14px;
      }

      .stat-label {
        color: #666;
      }

      .stat-value {
        font-weight: bold;
        color: #333;
      }

      .stat-blue {
        color: #0066cc;
      }

      .stat-green {
        color: #28a745;
      }

      .stat-red {
        color: #dc3545;
      }

      .progress-bar {
        width: 100%;
        height: 20px;
        background: #e9ecef;
        border-radius: 4px;
        overflow: hidden;
        margin-top: 10px;
      }

      .progress-fill {
        height: 100%;
        transition: width 0.3s ease;
      }

      .progress-below {
        background: #0066cc;
      }

      .progress-in-range {
        background: #28a745;
      }

      .progress-above {
        background: #dc3545;
      }
    </style>
  </head>
  <body>
    <div id="canvas-container"></div>

    <div id="controls">
      <h3>距离着色控制</h3>

      <div class="control-group">
        <label>颜色模式</label>
        <select id="colorMode">
          <option value="0">RGB</option>
          <option value="1">颜色</option>
          <option value="3">高度</option>
          <option value="4">强度</option>
          <option value="14" selected>距离</option>
        </select>
      </div>

      <div class="control-group">
        <label>
          最小距离 (蓝色)
          <span class="value-display" id="distanceMinValue">-0.50</span>
        </label>
        <input type="range" id="distanceMin" min="-5" max="5" step="0.01" value="-0.5" />
      </div>

      <div class="control-group">
        <label>
          最大距离 (红色)
          <span class="value-display" id="distanceMaxValue">0.50</span>
        </label>
        <input type="range" id="distanceMax" min="-5" max="5" step="0.01" value="0.5" />
      </div>

      <button id="autoAdjustBtn">自动调整范围 (95%)</button>
      <button id="analyzeBtn">分析距离分布</button>

      <div id="stats-panel">
        <h4>统计信息</h4>
        <div id="stats-content">
          <div class="stat-row">
            <span class="stat-label">总点数:</span>
            <span class="stat-value" id="totalPoints">-</span>
          </div>
          <div class="stat-row stat-green">
            <span class="stat-label">范围内:</span>
            <span class="stat-value" id="pointsInRange">-</span>
          </div>
          <div class="stat-row stat-blue">
            <span class="stat-label">低于最小值:</span>
            <span class="stat-value" id="pointsBelowMin">-</span>
          </div>
          <div class="stat-row stat-red">
            <span class="stat-label">高于最大值:</span>
            <span class="stat-value" id="pointsAboveMax">-</span>
          </div>

          <div class="progress-bar" id="progressBar"></div>
        </div>
      </div>

      <div
        id="click-info"
        style="margin-top: 15px; padding: 10px; background: #fff3cd; border-radius: 4px; display: none;"
      >
        <strong>点击的点信息:</strong>
        <div id="clickedPointInfo"></div>
      </div>
    </div>

    <script type="module">
      import * as THREE from 'three';
      import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
      import { Potree, PointColorType } from '@pnext/three-loader';

      // 场景设置
      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0x1a1a1a);

      const camera = new THREE.PerspectiveCamera(
        75,
        window.innerWidth / window.innerHeight,
        0.1,
        1000,
      );

      const renderer = new THREE.WebGLRenderer({ antialias: true });
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(window.devicePixelRatio);
      document.getElementById('canvas-container').appendChild(renderer.domElement);

      const controls = new OrbitControls(camera, renderer.domElement);
      controls.enableDamping = true;

      // 光照
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
      scene.add(ambientLight);

      let pointcloud = null;
      let material = null;
      let picker = null;

      // 加载点云
      async function loadPointCloud() {
        try {
          pointcloud = await Potree.loadPointCloud(
            'cloud.js',
            (url) => `http://your-server.com/pointclouds/${url}`,
          );

          scene.add(pointcloud);
          material = pointcloud.material;

          // 初始设置
          material.pointColorType = PointColorType.DISTANCE;
          material.distanceMin = -0.5;
          material.distanceMax = 0.5;
          material.size = 1.0;
          material.pointSizeType = 1; // ADAPTIVE

          // 设置相机位置
          const boundingBox = pointcloud.pcoGeometry.boundingBox;
          const center = boundingBox.getCenter(new THREE.Vector3());
          const size = boundingBox.getSize(new THREE.Vector3());
          camera.position.copy(center);
          camera.position.z += size.length() * 1.5;
          camera.lookAt(center);
          controls.target.copy(center);

          // 创建 Picker
          picker = new Potree.PointCloudOctreePicker(renderer, camera, scene, [pointcloud]);

          // 初始统计
          updateStatistics();

          console.log('点云加载成功');
        } catch (error) {
          console.error('加载点云失败:', error);
        }
      }

      // 更新统计信息
      function updateStatistics() {
        if (!pointcloud) return;

        const stats = pointcloud.getDistanceStatistics();

        document.getElementById('totalPoints').textContent = stats.totalPoints.toLocaleString();
        document.getElementById('pointsInRange').textContent =
          `${stats.pointsInRange.toLocaleString()} (${stats.percentageInRange.toFixed(1)}%)`;
        document.getElementById('pointsBelowMin').textContent =
          `${stats.pointsBelowMin.toLocaleString()} (${stats.percentageBelowMin.toFixed(1)}%)`;
        document.getElementById('pointsAboveMax').textContent =
          `${stats.pointsAboveMax.toLocaleString()} (${stats.percentageAboveMax.toFixed(1)}%)`;

        // 更新进度条
        updateProgressBar(stats);
      }

      // 更新进度条
      function updateProgressBar(stats) {
        const progressBar = document.getElementById('progressBar');
        progressBar.innerHTML = `
        <div class="progress-fill progress-below" style="width: ${stats.percentageBelowMin}%; display: inline-block;"></div>
        <div class="progress-fill progress-in-range" style="width: ${stats.percentageInRange}%; display: inline-block;"></div>
        <div class="progress-fill progress-above" style="width: ${stats.percentageAboveMax}%; display: inline-block;"></div>
      `;
      }

      // 自动调整距离范围
      function autoAdjustDistanceRange(targetPercentage = 95) {
        if (!pointcloud) return;

        const valueStats = pointcloud.getDistanceValueStatistics();
        if (!valueStats) {
          console.log('没有可用的距离数据');
          return;
        }

        console.log('距离值统计:', valueStats);

        // 收集所有距离值
        let allDistances = [];
        for (const node of pointcloud.visibleNodes) {
          const geometry = node.sceneNode?.geometry;
          if (!geometry) continue;

          const distanceAttr = geometry.getAttribute('SCALAR_C2M_SIGNED_DISTANCES');
          if (!distanceAttr) continue;

          allDistances.push(...Array.from(distanceAttr.array));
        }

        if (allDistances.length === 0) return;

        // 排序并计算百分位数
        allDistances.sort((a, b) => a - b);
        const lowerIndex = Math.floor((allDistances.length * (100 - targetPercentage)) / 200);
        const upperIndex = Math.floor((allDistances.length * (100 + targetPercentage)) / 200);

        material.distanceMin = allDistances[lowerIndex];
        material.distanceMax = allDistances[upperIndex];

        // 更新UI
        document.getElementById('distanceMin').value = material.distanceMin;
        document.getElementById('distanceMax').value = material.distanceMax;
        document.getElementById('distanceMinValue').textContent = material.distanceMin.toFixed(2);
        document.getElementById('distanceMaxValue').textContent = material.distanceMax.toFixed(2);

        updateStatistics();

        console.log(
          `自动调整范围: [${material.distanceMin.toFixed(3)}, ${material.distanceMax.toFixed(3)}]`,
        );
      }

      // 分析距离分布
      function analyzeDistanceDistribution() {
        if (!pointcloud) return;

        const valueStats = pointcloud.getDistanceValueStatistics();
        if (!valueStats) {
          alert('没有可用的距离数据');
          return;
        }

        const info = `
距离值统计分析:
━━━━━━━━━━━━━━━━━━━━
总点数: ${valueStats.totalPoints.toLocaleString()}
最小值: ${valueStats.min.toFixed(4)}
最大值: ${valueStats.max.toFixed(4)}
平均值: ${valueStats.mean.toFixed(4)}
中位数: ${valueStats.median.toFixed(4)}
范围: ${(valueStats.max - valueStats.min).toFixed(4)}
━━━━━━━━━━━━━━━━━━━━

建议设置:
• 宽松范围 (99%): [${(valueStats.mean - (valueStats.max - valueStats.min) * 0.495).toFixed(3)}, ${(valueStats.mean + (valueStats.max - valueStats.min) * 0.495).toFixed(3)}]
• 标准范围 (95%): [${(valueStats.mean - (valueStats.max - valueStats.min) * 0.475).toFixed(3)}, ${(valueStats.mean + (valueStats.max - valueStats.min) * 0.475).toFixed(3)}]
• 紧凑范围 (90%): [${(valueStats.mean - (valueStats.max - valueStats.min) * 0.45).toFixed(3)}, ${(valueStats.mean + (valueStats.max - valueStats.min) * 0.45).toFixed(3)}]
      `.trim();

        console.log(info);
        alert(info);
      }

      // UI 事件监听
      document.getElementById('colorMode').addEventListener('change', (e) => {
        if (material) {
          material.pointColorType = parseInt(e.target.value);
        }
      });

      document.getElementById('distanceMin').addEventListener('input', (e) => {
        const value = parseFloat(e.target.value);
        if (material) {
          material.distanceMin = value;
        }
        document.getElementById('distanceMinValue').textContent = value.toFixed(2);
        updateStatistics();
      });

      document.getElementById('distanceMax').addEventListener('input', (e) => {
        const value = parseFloat(e.target.value);
        if (material) {
          material.distanceMax = value;
        }
        document.getElementById('distanceMaxValue').textContent = value.toFixed(2);
        updateStatistics();
      });

      document.getElementById('autoAdjustBtn').addEventListener('click', () => {
        autoAdjustDistanceRange(95);
      });

      document.getElementById('analyzeBtn').addEventListener('click', () => {
        analyzeDistanceDistribution();
      });

      // 点击拾取
      renderer.domElement.addEventListener('click', (event) => {
        if (!picker) return;

        const rect = renderer.domElement.getBoundingClientRect();
        const mouse = {
          x: event.clientX - rect.left,
          y: event.clientY - rect.top,
        };

        const result = picker.pick(mouse, { pickWindowSize: 17 });

        if (result && result.point) {
          const info = document.getElementById('click-info');
          const content = document.getElementById('clickedPointInfo');

          content.innerHTML = `
          <div style="margin-top: 5px; font-size: 12px;">
            <div>距离: <strong>${result.point.distance?.toFixed(4) ?? 'N/A'}</strong></div>
            <div>位置: (${result.point.position?.x.toFixed(2)}, ${result.point.position?.y.toFixed(2)}, ${result.point.position?.z.toFixed(2)})</div>
          </div>
        `;

          info.style.display = 'block';

          console.log('点击的点:', result.point);
        }
      });

      // 窗口大小调整
      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      // 渲染循环
      let lastStatsUpdate = 0;
      function animate() {
        requestAnimationFrame(animate);

        controls.update();

        if (pointcloud) {
          pointcloud.update(camera);

          // 每2秒更新一次统计（避免过于频繁）
          const now = Date.now();
          if (now - lastStatsUpdate > 2000) {
            updateStatistics();
            lastStatsUpdate = now;
          }
        }

        renderer.render(scene, camera);
      }

      // 启动
      loadPointCloud();
      animate();
    </script>
  </body>
</html>
```

## 使用说明

1. **加载点云**: 修改 `loadPointCloud()` 函数中的点云路径
2. **调整范围**: 使用滑块手动调整 `distanceMin` 和 `distanceMax`
3. **自动优化**: 点击"自动调整范围"按钮，系统会分析数据并设置合理的范围
4. **查看分析**: 点击"分析距离分布"查看详细的统计信息和建议设置
5. **实时统计**: 面板会显示实时的点数统计和百分比
6. **点击查看**: 点击点云上的点，可以查看该点的具体距离值

## 性能优化建议

- 统计更新频率设置为每2秒一次（可调整）
- `getDistanceValueStatistics()` 包含排序操作，建议仅在用户请求时调用
- 对于超大型点云，可以考虑采样统计而非全量统计
