# f1-sf24-aero-cfd
Ferrari SF-24 一级方程式赛车 外流场空气动力学CFD仿真

## 📁 项目目录
- `geometry/source_glb/` ：Trice3D原始导出GLB模型
- `geometry/repaired_stl/` ：修复后水密封闭STL（CFD计算几何）
- `cfd_case/` ：OpenFOAM仿真算例文件
- `scripts/` ：网格生成、仿真启动、后处理自动化脚本
- `docs/` 仿真报告、气动数据分析、云图结果

## 🚗 仿真工况
来流速度：83.33 m/s (300 km/h)
湍流模型：k-ω SST
地面：移动地面边界条件
目标：计算整车下压力、阻力、气流分离特性
