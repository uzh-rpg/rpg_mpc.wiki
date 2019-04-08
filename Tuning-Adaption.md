# Tuning

Our implementation allows to be tuned by using the ROS parameters in the parameter file [/parameters/default.yaml](https://github.com/uzh-rpg/rpg_mpc/blob/master/parameters/default.yaml).
State costs are denoted with `Q_`, while input/actuation costs are denoted with `R_`.
All inputs are bounded and their bounds are respected in the MPC over the full lookahead horizon.
The thrust input is bounded by the positive bounds `min_thrust <= thrust <= max_thrust`, while the bodyrates are bounded by their absolute bound `|bodyrate_xy| <= max_bodyrate_xy` for pitch/roll and separately for yaw around `z`.

For the perception cost, the parameters `p_B_C = [x, y, z]` and `q_B_C = [w, x, y, z]` represent the position and quaternion rotation of the camera with respect to the body in the body frame.

Additionally, the cost on states and inputs in the lookahead horizon can be scaled exponentially to lower the weight on states further in the future. It is implemented as a exponential weighting `W_i = W * exp(-i/N * cost_scaling)` for the i-th state on the horizon (i=0 for actual state, i=20 for the last/furthest state).
It can be set individually for states (`state_cost_exponential`) and inputs (`input_cost_exponential`).


# Model Adaption
The description of the underlying model resides in the folder [/model](https://github.com/uzh-rpg/rpg_mpc/tree/master/model).
To adapt the model, the [ACADO](http://acado.github.io/) framework must be installed.
The model is described in [/model/quadrotor_model_thrustrates.cpp](https://github.com/uzh-rpg/rpg_mpc/blob/master/model/quadrotor_model_thrustrates.cpp).
After adapting the description in this file, it needs to be built and executed to generate the code files used in the MPC. This will update the files in [/model/quadrotor_mpc_codegen/](https://github.com/uzh-rpg/rpg_mpc/tree/master/model/quadrotor_mpc_codegen).
If your changes affect dimensionality or structure of the MPC, you will also have to adapt the wrapper and controller to handle additional states, inputs or other variables.

Adaption can be done following these steps:
1. Adapt the model as you wish
2. Build the new model description: `cd rpg_mpc/model` or `roscd rpg_mpc/model` and then `make`
3. Execute the new model description to generate the adapted files by executing `./quadrotor_model_codegen`
4. Rebuild the ROS package `catkin build rpg_mpc`
5. If this fails, you likely have changed the dimensions of variables used in the MPC and need to adapt the wrapper and controller.

Wrapper and controller can be adapted by changing the concerned variables in the following files:
* [mpc_wrapper.h](https://github.com/uzh-rpg/rpg_mpc/blob/master/include/rpg_mpc/mpc_wrapper.h)
* [mpc_wrapper.cpp](https://github.com/uzh-rpg/rpg_mpc/blob/master/src/mpc_wrapper.cpp)
* [mpc_controller.h](https://github.com/uzh-rpg/rpg_mpc/blob/master/include/rpg_mpc/mpc_controller.h)
* [mpc_controller.cpp](https://github.com/uzh-rpg/rpg_mpc/blob/master/src/mpc_controller.cpp)