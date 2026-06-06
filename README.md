# 01 — House Formula Intuition

## Purpose

* Models ion position above a chip from electrode geometry parameters `a`, `b`, and `c` in µm
* Uses House Eq. 26 to calculate the RF-null position analytically
* Computes `x0`, the horizontal ion position above the electrode surface
* Computes `y0`, the ion height above the chip
* Shows that electrode geometry directly controls where the ion wants to sit
* Confirms the example `a = 100 µm`, `b = c = 120 µm`, giving about `x0 = 50 µm` and `y0 = 92.2 µm`
* Defines a loss function that measures how far a predicted ion position is from a target
* Squares the x and y errors so negatives cancel out and larger mistakes are penalized more
* Uses `scipy.optimize.minimize` to search for geometry values that match a target ion position
* Builds the core intuition: geometry → ion position → error/loss → optimized geometry

# 02 — House Formula Trap Depth

## Conclusion

* Implements House Eq. 28 for the symmetric five-wire surface-electrode trap where `c = b`
* Calculates trap depth, which is the pseudopotential energy barrier for ion escape
* Uses House’s example settings: `a = 100 µm`, `b = 120 µm`, `Vrf = 300 V`, and `Ω = 2π × 50 MHz`
* Reproduces a trap depth of about `0.184 eV` for the House example geometry
* Scans the ratio `b/a` to see how RF electrode width affects trap depth
* Confirms that trap depth is maximized near `b/a ≈ 1.19`
* Shows that RF electrodes that are too narrow or too wide weaken the trap
* Compares different ion species and shows that trap depth scales with ion mass
* Explains that lighter ions have deeper traps in this simplified model because trap depth scales like `1/m`
* Clarifies that trap depth is an energy, not a physical height

# 03 — Target Height Constrained Design

## Purpose

* Combines House Eq. 26 ion-height prediction with House Eq. 28 trap-depth calculation
* Uses design variables `a` and `r = b/a` instead of independently optimizing `a`, `b`, and `c`
* Assumes the symmetric five-wire case where `b = r*a` and `c = b`
* Defines `design_from_a_and_ratio(a, r)` to compute geometry, ion position, and trap depth together
* Sets a target ion height, such as `y0 = 100 µm`
* Builds a cost function that rewards high trap depth while penalizing ion-height error
* Uses both gradient-based optimization and simulated annealing to search for good designs
* Finds a design near `a ≈ 73.75 µm`, `b/a = 3.0`, `b ≈ 221.25 µm`, `y0 ≈ 97.56 µm`, and depth `≈ 0.2374 eV`
* Shows that both optimizers agree but push `b/a` to the upper bound
* Concludes that the simple cost function is incomplete because it does not penalize large RF electrodes, capacitance, power, fabrication limits, optical access, or unrealistic geometry

# 04 — Toy Optimization Landscapes

## Purpose

* Builds optimization intuition without using House equations or trap physics
* Introduces the idea of a cost landscape as a surface that assigns a cost to every possible design point
* Uses a 1D bowl to show the simplest possible optimization landscape
* Uses a 2D bowl to show a smooth landscape with one clear global minimum
* Uses a multi-minimum landscape to show local minima and global minima
* Uses a rugged/random Gaussian landscape with random bump heights, widths, and locations
* Uses a step/discontinuous landscape to show why gradients can fail on non-smooth problems
* Explains why smooth landscapes are easier for gradient descent
* Explains why rugged or discontinuous landscapes may need simulated annealing or genetic algorithms
* Sets up the intuition needed before visualizing optimizers in later notebooks

# 05 — Gradient Descent Visualizer

## Purpose

* Implements a basic numerical-gradient function to estimate local slope
* Implements gradient descent as repeated downhill steps on a cost landscape
* Visualizes the optimizer path across a smooth 2D bowl
* Shows that gradient descent works well when the landscape is smooth and has one clear minimum
* Runs gradient descent on a multi-minimum landscape to show how it can get trapped
* Compares different starting points to show that gradient descent can end in different local minima
* Plots cost over time to show whether the optimizer is improving
* Tests different learning rates to show how step size affects convergence
* Shows that small learning rates can be slow and large learning rates can overshoot or behave badly
* Concludes that gradient descent is fast and useful but depends heavily on smoothness, starting point, and learning rate

# 06 — Simulated Annealing Visualizer

## Purpose

* Implements simulated annealing as a random-search optimizer with temperature and cooling
* Shows that simulated annealing always accepts better moves
* Shows that simulated annealing sometimes accepts worse moves to escape local minima
* Uses temperature to control how exploratory the optimizer is
* Uses a cooling schedule to gradually shift from exploration to exploitation
* Visualizes simulated annealing on smooth and multi-minimum landscapes
* Compares simulated annealing against gradient descent on the same landscape
* Shows that simulated annealing can move uphill temporarily while still finding lower-cost regions later
* Demonstrates that simulated annealing can still get stuck if temperature, cooling rate, step size, or number of steps are poorly chosen
* Concludes that simulated annealing is useful for rugged landscapes but requires careful parameter tuning

# 07 — Genetic Algorithm Visualizer

## Purpose

* Implements a genetic algorithm using a population of candidate solutions
* Represents each candidate as a point `[x, y]` on a toy cost landscape
* Initializes a random population across the search space
* Evaluates each candidate using a cost function
* Uses tournament selection to choose stronger candidates as parents
* Uses crossover to blend two parent candidates into a child
* Uses mutation to randomly perturb candidates and explore new regions
* Uses elitism to preserve the best candidates across generations
* Visualizes how the population moves toward lower-cost regions over time
* Concludes that genetic algorithms are useful for rugged, weird, or discontinuous landscapes, but can be slower because they evaluate many candidates

# 08 — House Trap Optimization with Improved Constraints

## Purpose

* Returns to the House trap model after building optimizer intuition with toy landscapes
* Uses design variables `a` and `r = b/a`, with `b = r*a` and `c = b`
* Uses House Eq. 26 to compute ion position and House Eq. 28 to compute trap depth
* Improves the Notebook 3 cost function by adding more realistic penalty terms
* Rewards high trap depth by minimizing negative trap depth
* Penalizes ion-height error relative to the target height
* Penalizes large RF electrode widths so the optimizer does not freely push `b/a` upward
* Penalizes large overall geometry and extreme `b/a` ratios
* Compares L-BFGS-B, simulated annealing, and a genetic algorithm on the improved House cost landscape
* Concludes that optimizer results depend strongly on the cost function, so realistic trap optimization must include both physics performance and engineering constraints
