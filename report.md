# Thin Airfoil Coding Assignment Report

## 1. Introduction

The objective of this assignment was to study the effect of ground proximity on the aerodynamic performance of an airfoil using Thin Airfoil Theory. Ground effect is an important aerodynamic phenomenon that occurs when a wing or airfoil flies close to the ground. In such conditions, the airflow pattern changes, resulting in an increase in lift and a decrease in induced drag.

For this assignment, the NACA 2412 airfoil was selected. Different ground height ratios ($h/c$) were considered to understand how the airfoil behaves at different distances from the ground.

## 2. Methodology

The aerodynamic behavior of the airfoil was studied using Thin Airfoil Theory. According to this theory, the lift coefficient of an airfoil is directly proportional to the angle of attack.

The basic lift equation used was:

$$
C_L = 2\pi\alpha
$$

where:

* $C_L$ = Lift coefficient
* $\alpha$ = Angle of attack in radians

To include the effect of ground proximity, a correction factor was applied to the lift coefficient. The modified equation used was:

$$
C_{L,ground} = \frac{C_L}{1 - \left(\frac{1}{4h/c}\right)^2}
$$

Different values of height-to-chord ratio ($h/c$) were selected:

* 0.3
* 0.5
* 1
* 2
* 5

The angle of attack was varied from -8° to 14°.

Two types of plots were generated:

1. Lift coefficient ($C_L$) versus angle of attack ($\alpha$)
2. Pressure coefficient ($C_p$) versus chordwise position ($x/c$)

The $C_p$ plots were generated for the following angles of attack:

* -4°
* 0°
* 4°
* 8°
* 12°

The plots were created using Python in Google Colab using NumPy and Matplotlib libraries.

## 3. Observations from $C_L$ vs $\alpha$ Plot

The graph of lift coefficient versus angle of attack showed that:

* The lift coefficient increased almost linearly with angle of attack.
* Lower values of $h/c$ resulted in higher lift coefficients.
* When the airfoil was very close to the ground ($h/c = 0.3$), the lift increased significantly.
* As the value of $h/c$ increased, the effect of the ground became weaker.
* For large values such as $h/c = 5$, the airfoil behaved almost like a normal airfoil far from the ground.

This confirms that ground effect becomes stronger when the airfoil is closer to the ground.

## 4. Observations from $C_p$ Plots

The pressure coefficient plots showed the variation of pressure along the chord length of the airfoil.

The main observations were:

* Near the leading edge, the pressure coefficient changed rapidly.
* At higher angles of attack, the pressure difference became larger.
* Lower $h/c$ values produced stronger pressure variations.
* As the airfoil moved farther from the ground, the pressure distribution became less intense.
* The strongest pressure effects were seen for $h/c = 0.3$.

These results indicate that the ground effect influences not only lift but also the pressure distribution around the airfoil.

## 5. Conclusion

From this assignment, it can be concluded that ground effect has a major influence on airfoil performance.

When the airfoil is closer to the ground:

* Lift coefficient increases
* Pressure difference increases
* Aerodynamic efficiency improves

As the airfoil moves away from the ground, these effects reduce gradually.

Thin Airfoil Theory provided a simple and effective way to study these aerodynamic changes. The results obtained from the graphs clearly show the importance of considering ground effect in aircraft design, especially during takeoff and landing conditions.
