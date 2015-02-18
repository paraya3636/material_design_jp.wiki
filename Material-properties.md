# Material properties

Material has certain immutable characteristics and inherent behaviors. Understanding these qualities will help you manipulate material in a way that’s consistent with the vision of material design.

## Physical properties

Material has varying x & y dimensions (measured in dps) and a uniform thickness (1dp). Material never has a thickness of 0.

Material casts shadows.

Shadows result naturally from the relative elevation (z-position) between material elements.

Content is displayed on material, in any shape and color. Content does not add thickness to material.

Content behavior can be decoupled from the behavior of material. However, the bounds of the material can limit the display of the content.

Material is solid.
Input events cannot pass through material.

Multiple material elements cannot occupy the same point in space simultaneously.

Material cannot pass through other material.
For example, one sheet of material cannot pass through another sheet of material when changing elevation.

## Transforming material

Material can change shape.

Material grows and shrinks along only its plane.

Material never bends or folds.

Sheets of material can join together to become a single sheet of material.

When split, material can heal. For example, if you remove a portion of material from a sheet of material, the sheet of material will become a whole sheet again.

## Movement of material

Material can be spontaneously generated or destroyed anywhere in the environment.

Material can move along any axis.

Z-axis motion is typically a result of user interaction with material.