Run an input signal to a function, like a mathematical function $f(x) = \text{...}$ where X-axis (the horizontal, left to right) is the input signal and the Y-axis (the vertical, down to up) is the output signal.

[Wikipedia](https://en.wikipedia.org/wiki/Waveshaper)

<div align="center">
    The following is the variables for below:
</div>

$$
\begin{align}
\text{Let } x &= \text{Input signal} \\
            A &= \text{"Function Parameter" slider}
\end{align}
$$

## Hard Clip
<div align="center">
    <div><img src="https://raw.githubusercontent.com/azur1s/penare/main/assets/g_hardclip.png" width="25%"/></div>
</div>

$$
max(min(x, A), -A)
$$

## Scaled Clip
<div align="center">
    <div><img src="https://raw.githubusercontent.com/azur1s/penare/main/assets/g_scaled.png" width="25%"/></div>
    Blue dotted line is the <a name="hard-clip">Hard Clip</a> function
</div>

$$
HardClip(x * A)
$$

## 2Tanh
<div align="center">
    <div><img src="https://raw.githubusercontent.com/azur1s/penare/main/assets/g_2tanh.png" width="25%"/></div>
</div>

$$
tanh(2x) * A
$$

## Repiprocal
<div align="center">
    <div><img src="https://raw.githubusercontent.com/azur1s/penare/main/assets/g_reciprocal.png" width="25%"/></div>
</div>

$$
2 * sign(x) * (A - {A \over |x| + 1})
$$

## Softdrive
<div align="center">
    TODO: im not graphing allat 💀
</div>

$$
sign(x) * R \\
\text{ where } R =
\begin{cases}
2x                       ,& \text{ if } 0           \leq |x| \leq {1 \over 2} \\
\frac{3 - (2 - 3x)^2}{3} ,& \text{ if } {1 \over 2} \lt  |x| \leq {2 \over 3} \\
A                        ,& \text{ otherwise }
\end{cases}
$$

## Tanh2Atanh
<div align="center">
    <div><img src="https://raw.githubusercontent.com/azur1s/penare/main/assets/g_tanh2atanh.png" width="25%"/></div>
</div>

$$
sign(x) * R \\
\text{ where } R =
\begin{cases}
A * tanh(2atanh(\frac{2|x|}{A})) & \text{for } x \lt \frac{A}{2} \\
A                                & \text{otherwise}
\end{cases}
$$