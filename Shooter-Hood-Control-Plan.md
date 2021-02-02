**January 30 - For four different distances, what ball angle/speed can hit the target?**

Projectile trajectory

![Drawing of the projectile's trajectory](https://media.discordapp.net/attachments/793228892369322049/805298106244530206/unknown.png)

Formula #1

![Formula for finding maximum height from angle/speed](https://media.discordapp.net/attachments/793228892369322049/805298184456372234/unknown.png)

Formula #2 (credit to Jason)

![Formula for finding displacement from angle/speed](https://media.discordapp.net/attachments/793228892369322049/805298375192084500/unknown.png)

The reason the formula is divided by 2 is because the target is halfway of the total distance the ball would travel in this formula.

After some additional calculations, we figured out the formula for the angle given a distance using a System of equations.

![Substitute and simplify](https://media.discordapp.net/attachments/793228892369322049/805298819242655794/unknown.png)

The final formula we got as a subgroup: `θ = arccot(d/2h)` (h is the height defined in meters, we can get the height in Inches with `Constants.targetHeight - Constants.cameraHeight`

I tested this method on a PhET simulator (without using the half distance)

![](https://media.discordapp.net/attachments/800915097689128985/805239136339755078/unknown.png)

We also talked with the Shooter speed team about these formulas.

TODO: Verify this formula is correct with mentors

**February 1 - Add method to adjust shooter hood angle based on distance**

TODO: Implement method to calculate the hood angle using the distance reported by the Limelight. Assigned to Luke.

The method should use the formula calculated previously (making sure the Height is converted to meters) to get the angle, and set the hood angle after.

Use `θ = arctan(2h/d)` instead so that you can use `Math.atan()` to calculate the value. Make sure that the angle is in radians since Java uses radians in their trigonometric methods.

Luke has completed this method. We are far ahead of schedule. We are hoping to get the command programmed and verified by mentors on Wednesday.

![Luke's method. Gets the current limelight reported distance and returns a double angle (IN DEGREES)](https://media.discordapp.net/attachments/800915097689128985/806003961525567538/unknown.png)

**February 3 - Add new shooter hood command to adjust hood angle based on distance reported by Limelight**

Assigned to Travis. This command will automatically adjust the hood angle using the angle that Luke's method calculates. It will utilize the methods in the Limelight Subsystem to complete this.

**February 6 - Find and delete unused and unfinished commands and command groups**

Not sure who will do this one, maybe do it together?