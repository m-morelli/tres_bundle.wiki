# Problem Description

We need to drive (trigger) the execution of Subsystem blocks at specific time steps, including zero (t=0, i.e., the beginning of the simulation). The most natural solution seems to be the use of [Triggered Subsystems](http://www.mathworks.com/help/simulink/examples/triggered-subsystems.html). However, this does not work at t=0, since the "edge" that triggers a Subsystem is, by definition, computed onto two samples. Solving this issue is not that trivial.

# Related Work

There are three approaches that have been proposed on [Matlab Answers](http://fr.mathworks.com/matlabcentral/answers/5476-triggered-subsystems-at-time-t-0) to address this problem:

  1. Use Function-Call Generators and Function-Call Subsystems instead of Triggered Subsystems;
  2. Use Stateflow Charts instead of Function-Call Generators, to allow complex connections among Function-Call Subsystems;
  3. Use a Detect Increase Block connected to an Enabled Subsystem.

The problem with 1. is that it works only with specific set-ups. The function-call mechanism is "fragile" and you can easily run into function-call dependency violations. See e.g.: https://github.com/m-morelli/tres_bundle/issues/2

Solution 2. greatly helps to solve these issues, but at expenses of requiring an additional MathWorks product to manage the activation logics. If possible, we would like to solve the problem using only the basic capabilities offered by Simulink, without any additional product (this also excludes the use of SimEvents).

Method 3. as proposed is wrong. Consider an Enabled Subsystem that samples the output of a Ramp block every 3 seconds (the Ramp output is 5 at t=0). The following diagram implements method (3) as proposed on Matlab Answers.
file:///tmp/method3_simple.png

Synch realizes the sampling. It is an empty Subsystem with just the input and the output ports connected. ​​The Ramp output is in fact sampled at t=0 and every 3 seconds, but the output is different from what is expected. In particular, we don't want that the portion of the Ramp output circled in red be in the output of the Enabled Subsystem. We wouldn't have that piece of signal if we were using a Function-Call-based sampler.
file:///tmp/method3_results.png

The problem is caused by a misuse of the semantics of the Enabled Subsystem, which, by definition, enables the flowing of data _between_ the time steps in which the state changes from enabled (time steps 3, 6, and so on) to not enabled (3+one time step, 6+one time step and so on).