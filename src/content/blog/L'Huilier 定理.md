---
title: "L'Huilier 定理"
description: '想写什么写什么'
pubDate: 'Jul 08 2022'
---

**L'Huilier 定理（L'Huilier's Theorem）** 是球面几何学中一个非常精妙且重要的定理。它本质上是平面几何中**海伦公式（Heron's Formula）**在球面三角形上的推广，用于直接通过边长计算球面三角形的面积。

---
### 1. 背景知识与核心概念
在球面几何中，三角形位于球面上，其边是球面大圆弧：
- **球面角盈 $E$**：球面三角形三个内角之和与平面三角形内角和的差值，定义为 $E = A + B + C - \pi$（弧度）
- **面积公式**：球面三角形的面积 $S = R^2 \cdot E$，其中 $R$ 是球体半径
- **边长单位**：定理中的边长 $a, b, c$ 是对应的球心角弧度（弧长除以半径）

---
### 2. 定理公式
设球面三角形的三条边长（弧度）为 $a, b, c$，半周长 $s = \frac{a+b+c}{2}$。

L'Huilier 定理给出了角盈 $E$ 与边长的直接关系：
$$\tan\left(\frac{E}{4}\right) = \sqrt{\tan\left(\frac{s}{2}\right) \tan\left(\frac{s-a}{2}\right) \tan\left(\frac{s-b}{2}\right) \tan\left(\frac{s-c}{2}\right)}$$

由此可得面积公式：
$$S = R^2 \cdot E = 4R^2 \cdot \arctan\left( \sqrt{\tan\left(\frac{s}{2}\right) \tan\left(\frac{s-a}{2}\right) \tan\left(\frac{s-b}{2}\right) \tan\left(\frac{s-c}{2}\right)} \right)$$

---
### 3. 证明思路（简要）
定理的证明基于球面三角学中的半角公式：
1. 从球面余弦定理出发，将角的余弦表示为边长的函数
2. 利用三角恒等式 $\tan^2(\theta/2) = (1-\cos\theta)/(1+\cos\theta)$ 得到半角公式
3. 将三个内角的半角正切相乘，通过代数化简得到定理形式
4. 关键步骤利用了球面三角学中的恒等式，体现了球面几何与平面几何的深刻联系

---
### 4. 数值稳定性分析
该公式在计算小三角形时具有优势：
- 当边长很小时，$\tan(x) \approx x$，公式退化为海伦公式的近似形式
- 避免了直接计算角度时的舍入误差累积
- 特别适用于地球表面测量等实际应用

对比其他方法：
- **余弦定理法**：需先求三个角，计算步骤多，误差累积大
- **格拉德公式**：涉及角的余弦，在角接近直角时精度下降
- **L'Huilier 公式**：直接由边求面积，中间变量少，数值稳定

---
### 5. 应用实例

**地理测量示例**：
计算地球表面一个三角形的面积，已知三顶点间的大圆弧长（弧度）：
- $a = 0.05$ rad（约 286.5 km）
- $b = 0.06$ rad（约 343.8 km）
- $c = 0.07$ rad（约 401.1 km）
- 地球半径 $R = 6371$ km

计算过程：
1. $s = (0.05+0.06+0.07)/2 = 0.09$
2. 代入公式计算 $\tan(E/4)$
3. $E = 4\arctan(\text{结果}) \approx 0.000174$ rad
4. $S = R^2 \cdot E \approx 6371^2 \times 0.000174 \approx 7057 \text{ km}^2$

---
### 6. 与其他公式的关系

**与海伦公式的关系**：
当 $R \to \infty$（球面曲率趋于0），利用 $\tan(x) \approx x$，可得：
$$\lim_{R\to\infty} \frac{S}{R^2} = \sqrt{s(s-a)(s-b)(s-c)}$$
这正是平面海伦公式（需注意单位转换）。

**与球面三角公式的联系**：
- 可作为[[球面余弦定理]]的推论
- 与[[球面正弦定理]]共同构成球面三角的核心工具
- 是[[球面半角公式]]的重要应用

---
### 7. 实现代码（增强版）

```rust
/// 使用 L'Huilier 定理计算球面角盈
/// # 参数
/// - a, b, c: 球面三角形的边长（弧度），必须满足球面三角不等式
/// - 返回：角盈 E（弧度）或错误信息
/// # 注意
/// - 对于极小的三角形，使用泰勒展开避免数值问题
/// - 自动处理接近退化的情况
fn lhuilier_excess(a: f64, b: f64, c: f64) -> Result<f64, String> {
    // 1. 输入验证
    if !(a > 0.0 && b > 0.0 && c > 0.0) {
        return Err("边长必须为正".to_string());
    }
    
    // 球面三角不等式：任意两边之和大于第三边
    let eps = 1e-10;
    if a + b <= c + eps || a + c <= b + eps || b + c <= a + eps {
        return Err("不满足球面三角不等式".to_string());
    }
    
    // 2. 计算半周长
    let s = (a + b + c) / 2.0;
    
    // 3. 处理退化情况（共线点）
    if (s - a).abs() < eps || (s - b).abs() < eps || (s - c).abs() < eps {
        return Ok(0.0); // 退化三角形的角盈为0
    }
    
    // 4. 计算四个半角正切
    let tan_half_s = (s / 2.0).tan();
    let tan_half_sa = ((s - a) / 2.0).tan();
    let tan_half_sb = ((s - b) / 2.0).tan();
    let tan_half_sc = ((s - c) / 2.0).tan();
    
    // 5. 数值稳定性处理
    let product = tan_half_s * tan_half_sa * tan_half_sb * tan_half_sc;
    
    if product < 0.0 {
        // 理论上不应发生，处理数值误差
        if product > -1e-15 {
            return Ok(0.0);
        }
        return Err("计算出现负值，检查输入".to_string());
    }
    
    // 6. 小量近似优化
    let sqrt_product = if product < 1e-8 {
        // 使用泰勒展开：atan(sqrt(x)) ≈ sqrt(x) - x^(3/2)/3
        let sqrt_p = product.sqrt();
        sqrt_p - sqrt_p.powi(3) / 3.0
    } else {
        product.sqrt().atan()
    };
    
    Ok(4.0 * sqrt_product)
}

/// 计算球面三角形面积
fn spherical_triangle_area(R: f64, a: f64, b: f64, c: f64) -> Result<f64, String> {
    let excess = lhuilier_excess(a, b, c)?;
    Ok(R * R * excess)
}

/// 示例：地球表面三角形面积计算
fn example_earth_triangle() {
    // 北京-上海-广州近似形成的三角形
    // 这里使用近似的大圆弧长（弧度）
    let beijing_shanghai = 0.05;  // 约 1060 km
    let shanghai_guangzhou = 0.03; // 约 640 km
    let guangzhou_beijing = 0.06;  // 约 1280 km
    
    let earth_radius = 6371.0; // km
    
    match spherical_triangle_area(earth_radius, 
                                 beijing_shanghai, 
                                 shanghai_guangzhou, 
                                 guangzhou_beijing) {
        Ok(area) => println!("近似面积: {:.0} km²", area),
        Err(e) => println!("计算错误: {}", e),
    }
}
```

---
### 8. 历史与意义

**Simon Antoine Jean L'Huilier (1750–1840)**：
- 瑞士数学家，主要贡献在几何学、拓扑学前身
- 解决了欧拉公式在多面体中的例外情况
- 在球面三角学、无穷级数方面有深入研究

**定理的历史地位**：
- 19世纪球面三角学发展的重要成果
- 连接了平面几何与球面几何的桥梁
- 为后来的微分几何和流形理论提供了启发

---
### 9. 扩展阅读与联系
- [[球面三角学]]：基础理论框架
- [[海伦公式]]：平面版本的特殊情况
- [[高斯-博内定理]]：更一般的曲面上三角形公式
- [[球面余弦定理]]：推导L'Huilier定理的基础
- [[大圆导航]]：实际应用场景

---
### 10. 注意事项
1. **单位统一**：所有角度必须使用弧度制
2. **球面三角不等式**：$a+b>c, a+c>b, b+c>a$ 且 $a+b+c<2\pi$
3. **数值范围**：对于接近半球的三角形，计算精度会下降
4. **实际应用**：在地理信息系统(GIS)中，通常使用改进的算法处理椭球面

---
