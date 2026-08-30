# Physics Models and Collision Mathematics

## 1. Continuous Collision Detection (CCD)
Discrete point checks fail during high-velocity katana slashes due to temporal tunneling. CamNinja resolves this by computing the perpendicular distance squared from fruit center $(C_x, C_y)$ to blade segment $(P_1, P_2)$:

$$t = \text{clamp}\left(\frac{(C - P_1) \cdot (P_2 - P_1)}{\|P_2 - P_1\|^2}, 0, 1\right)$$
$$P_{\text{proj}} = P_1 + t (P_2 - P_1)$$
$$\text{dist}^2 = \|C - P_{\text{proj}}\|^2 \le R^2$$

## 2. Parabolic Projectile Kinematics
Every projectile follows gravitational acceleration:
$$y(t) = y_0 + v_{y0}\cdot t + \frac{1}{2} g t^2$$
* Gravitational Constant: $g = 980\text{ px/s}^2$
* Initial Launch Impulse: $v_{y0} \in [-920, -740]\text{ px/s}$
* Horizontal Drift: $v_{x0} \in [-220, 220]\text{ px/s}$

## 3. Post-Slice Tangential Separation
When a fruit is sliced, two independent half sprites are instantiated:
* Tangential impulse: $v_x \pm 260\text{ px/s}$
* Upward bounce: $v_y - 120\text{ px/s}$
* Opposing angular spin: $\omega \pm 350^\circ/\text{s}$
