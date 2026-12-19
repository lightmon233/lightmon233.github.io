---
title: "考研数学のSHUFFLE"
date: 2026-12-03T17:35:28+08:00
draft: false
description: ""
categories: ["知识梳理"]
tags: ["考研", "高等数学", "线性代数", "概率论"]
---

{{< katex >}}

## 不定积分

$$
\int \frac{\mathrm{d}x}{a^2+x^2} = \frac{1}{a} \arctan \frac{x}{a} + C
$$

$$
\int \frac{\mathrm{d}x}{a^2-x^2} = \frac{1}{2a} \ln \left| \frac{a+x}{a-x} \right| + C
$$

$$
\int \frac{\mathrm{d}x}{\sqrt{a^2-x^2}} = \arcsin \frac{x}{a} + C
$$

$$
\int \frac{\mathrm{d}x}{\sqrt{x^2+a^2}} = \ln \left( x+\sqrt{x^2+a^2} \right) + C
$$

$$
\int \frac{\mathrm{d}x}{\sqrt{x^2-a^2}} = \ln \left| x+\sqrt{x^2-a^2} \right| + C
$$

$$
\int \sec^2 x \, \mathrm{d}x = \tan x + C
$$

$$
\int \csc^2 x \, \mathrm{d}x = -\cot x + C
$$

$$
\int \sec x \tan x \, \mathrm{d}x = \sec x + C
$$

$$
\int \csc x \cot x \, \mathrm{d}x = -\csc x + C
$$

$$
\int \sec x \, \mathrm{d}x = \ln \left| \sec x + \tan x \right| + C
$$

$$
\int \csc x \, \mathrm{d}x = - \ln \left| \csc x + \cot x \right| + C
$$

## 常系数非齐次线性微分方程

### 一般形式

$$
a_n y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = f(x)
$$f(x) = P_m(x) e^{\lambda x}

### 特解

#### \(f(x) = P_m(x) e^{\lambda x}\)

$$
y^* = x^k Q_m(x) e^{\lambda x}
$$

#### \(f(x) = e^{\alpha x} [P_l(x) \cos(\beta x) + P_n(x) \sin(\beta x)]\)

$$
y^* = x^k e^{\alpha x} [R_m(x) \cos(\beta x) + S_m(x) \sin(\beta x)]
$$

其中\(m = \max(l, n)\)，\(k\)为特征根的重数。

## 幂级数

$$
\frac{1}{1-x} = 1 + x + x^2 + \cdots + x^n + \cdots = \sum_{n=0}^{\infty}x^n \quad (-1 < x < 1)
$$

$$
\frac{1}{1+x} = 1 - x + x^2 - \cdots + (-1)^n x^n + \cdots = \sum_{n=0}^{\infty}(-1)^n x^n \quad (-1 < x < 1)
$$

$$
e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+...+\frac{x^{n}}{n!}+... = \sum_{n=0}^{\infty}\frac{x^n}{n!} \quad (-\infty < x < +\infty)
$$

$$
\sin x=x-\frac{x^{3}}{3!}+\frac{x^{5}}{5!}+...+\left( -1 \right)^{n}\cdot \frac{x^{2n+1}}{\left(2n+1 \right)!}+... = \sum_{n=0}^{\infty}\left( -1 \right)^{n}\cdot \frac{x^{2n+1}}{\left(2n+1 \right)!} \quad (-\infty < x < +\infty)
$$

$$
\cos x=1-\frac{x^{2}}{2!}+\frac{x^{4}}{4!}-...+\left( -1 \right)^{n}\frac{x^{2n}}{\left( 2n \right)!}+... = \sum_{n=0}^{\infty} \left( -1 \right)^{n}\frac{x^{2n}}{\left( 2n \right)!} \quad (-\infty < x < +\infty)
$$

$$
\ln(1+x) = x - \frac{x^{2}}{2} + \frac{x^{3}}{3} + ... + (-1)^{n-1}\frac{x^{n}}{n} + \cdots = \sum_{n=1}^{\infty} (-1)^{n-1}\frac{x^{n}}{n} \quad (-1 < x \le 1)
$$

$$
-\ln(1-x) = x + \frac{x^2}{2} + \cdots + \frac{x^n}{n} = \sum_{n=1}^{\infty} \frac{x^n}{n} \quad (-1 \le x < 1)
$$

$$
(1+x)^\alpha = 1 + \alpha x + \frac{\alpha (\alpha-1)}{2!}x^2 + \cdots + \frac{\alpha(\alpha-1)\cdots(\alpha-n+1)}{n!}x^n + \cdots = \sum_{n=0}^{\infty}\frac{\alpha(\alpha-1)\cdots(\alpha-n+1)}{n!}x^n \quad (-1 < x < 1)
$$

## \(\Gamma\)函数

$$ \Gamma(s) = \int_0^{+\infty} x^{s-1} e^{-x} \, dx (z>0) $$

### 性质

#### 递推公式

$$ \Gamma(s+1) = s \Gamma(s) $$

由此递推公式, 可以推出其阶乘公式:

$$ \Gamma(n+1) = n! $$

#### 当\(s \rightarrow 0^+\)时, \(\Gamma(s) \rightarrow +\infty\) 

#### 余元公式

$$
\Gamma(s)\Gamma(1-s) = \frac{\pi}{\sin(\pi s)} \quad (0 < s < 1)
$$

#### 概率论相关

在 \(\Gamma(s) = \int_0^{+\infty} e^{-x} x^{s-1} dx\) 中，作代换 \(x = u^2\)，有

$$
\Gamma(s) = 2 \int_0^{+\infty} e^{-u^2} u^{2s-1} du. \tag{*}
$$

再令 \(2s-1 = t\) 或 \(s = \frac{1+t}{2}\)，即有

$$
\int_0^{+\infty} e^{-u^2} u^t du = \frac{1}{2} \Gamma\left( \frac{1+t}{2} \right) \quad (t > -1).
$$

上式左端是实际应用中常见的积分，它的值可以通过上式用 \(\Gamma\) 函数计算出来。

在\(*\)中，令 \(s = \frac{1}{2}\)，得

$$
2 \int_0^{+\infty} e^{-u^2} du = \Gamma\left( \frac{1}{2} \right) = \sqrt{\pi}.
$$

从而

$$
\int_0^{+\infty} e^{-u^2} du = \frac{\sqrt{\pi}}{2}.
$$

上式左端的积分是在概率论中常用的积分.

> 关于此函数的介绍可见高等数学第七版p268

## 矩阵的迹(\(tr\))

矩阵的tr是其特征值的总和

相似矩阵的tr相同, 因为他们的特征值完全相同.

实际上,

$$ \det(\lambda \boldsymbol{I} - \boldsymbol{B}) = \det(\boldsymbol{P}^{-1}(-\lambda \boldsymbol{I} - \boldsymbol{A})\boldsymbol{P}) = \det(\boldsymbol{P}^{-1})\det(\lambda \boldsymbol{I} - \boldsymbol{A})\det(\boldsymbol{P}) = \det(\lambda \boldsymbol{I} - \boldsymbol{A}) $$

其中\(I\)为单位矩阵

## 曲率

$$ K = \frac{\left | {y}'' \right |}{(1 + {y}'^2)^{\frac{3}{2}}} $$

### 曲率圆

在点\(M\)处的曲线的法线上, 在凹的一侧取一点\(D\), 使\(|DM|=\frac{1}{K}=\rho\), 以\(D\)为圆心, \(\rho\)为半径作圆, 这个圆即为曲线在点\(M\)处的曲率圆

#### 曲率中心

即曲率圆的圆心, 有以下计算公式:

$$ (\alpha, \beta) = \left( x - \frac{y'(1 + y'^2)}{y''}, \ y + \frac{1 + y'^2}{y''} \right) $$

## 为什么梯度和散度都可以表达为向量微分算子

### 哈密顿算子

$$
\nabla = \boldsymbol{i}\frac{\partial}{\partial x} + \boldsymbol{j}\frac{\partial}{\partial y} + \boldsymbol{k}\frac{\partial}{\partial z}
$$

#### 数乘形式(梯度)

$$
\nabla f = \left( \boldsymbol{i}\frac{\partial}{\partial x} + \boldsymbol{j}\frac{\partial}{\partial y} + \boldsymbol{k}\frac{\partial}{\partial z} \right) f = \frac{\partial f}{\partial x}\boldsymbol{i} + \frac{\partial f}{\partial y}\boldsymbol{j} + \frac{\partial f}{\partial z}\boldsymbol{k}
$$

#### 点乘形式(散度)

$$
\nabla \cdot \boldsymbol{F} = \left( \boldsymbol{i}\frac{\partial}{\partial x} + \boldsymbol{j}\frac{\partial}{\partial y} + \boldsymbol{k}\frac{\partial}{\partial z} \right) \cdot \left( P\boldsymbol{i} + Q\boldsymbol{j} + R\boldsymbol{k} \right) = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z}
$$
