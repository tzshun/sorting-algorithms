Sorting Algorithms Library本仓库旨在提供高效、易读且符合工程实践的经典排序算法实现。所有算法均采用 Python 编写，并配备完整的单元测试，适用于学习研究及参考验证。
目录算法实现快速开始测试复杂度分析贡献指南开源协议算法实现目前仓库包含以下算法实现：
算法名称状态复杂度 (平均)稳定性快速排序 (Quick Sort)已完成$O(n \log n)$不稳定冒泡排序 (Bubble Sort)已完成$O(n^2)$稳定快速开始克隆项目Bashgit clone https://github.com/yourusername/sorting-algorithms.git
cd sorting-algorithms
使用示例Pythonfrom src.quick_sort import quick_sort

data = [5, 2, 9, 1, 5, 6]
sorted_data = quick_sort(data)
print(f"Sorted: {sorted_data}")
测试本项目使用 Python 标准库 unittest 进行单元测试。运行以下命令以验证算法正确性：Bashpython3 -m unittest discover tests
复杂度分析算法时间复杂度 (平均)时间复杂度 (最坏)空间复杂度Quick Sort$O(n \log n)$$O(n^2)$$O(\log n)$Bubble Sort$O(n^2)$$O(n^2)$$O(1)$贡献指南欢迎通过提交 Pull Request 的方式贡献新的排序算法实现。在提交前，请确保：遵循仓库的代码风格规范。在 tests/ 目录下添加相应的单元测试。更新 README.md 中的算法列表。开源协议本项目基于 MIT License 协议开源。详情请见 LICENSE 文件
