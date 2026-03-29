# Thin-Airfoil-Ground-Effect

## Objective

To study the effect of ground height on the aerodynamic performance of a NACA 2412 airfoil using Thin Airfoil Theory.

## Airfoil Chosen

NACA 2412

## Parameters Used

* Angle of attack range: -8° to 14°
* Ground height ratios (h/c): 0.3, 0.5, 1, 2, 5
* Pressure coefficient plots generated at:

  * -4°
  * 0°
  * 4°
  * 8°
  * 12°

## Theory Used

Thin airfoil theory gives:

CL = 2π α

Ground effect correction:

CL_ground = CL / (1 - (1 / (4h/c))²)

## Results

* Lift coefficient increases as the airfoil gets closer to the ground.
* Lower h/c values produce stronger ground effect.
* Pressure coefficient changes more strongly near the leading edge.
* Higher angle of attack produces larger pressure differences.

## Files Included

* thin_airfoil_assignment.ipynb
* cl_vs_alpha.png
* cp_alpha_-4.png
* cp_alpha_0.png
* cp_alpha_4.png
* cp_alpha_8.png
* cp_alpha_12.png

## Conclusion

Ground effect significantly increases lift when the airfoil is close to the ground. Thin airfoil theory can be used to estimate this trend effectively.
