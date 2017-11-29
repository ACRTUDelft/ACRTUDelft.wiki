# //TODO
> Art is never finished, only abandoned.  
> \- Leonardo da Vinci  

As this repository can be viewed as art, it is also never finished :stuck_out_tongue:.  
Listed below are some things that you might want to improve, change or add. 

- Improve the behavior  
  The robot now has a very simple behavioral pattern which is very predictable and boring.
  - Add more advanced behavior
  - Use more sensor data than only distance and PoI
  - Add some non-deterministic (random) aspects in the behavior to make it look less programmed
  - Add tests for the behavior
  - Possibly switch to the [Smach](http://wiki.ros.org/smach) framework for the state machine

- Improve cameraToAngle node  
 This node 'works' and is in the good-for-now-phase, but to be useful needs some tweaking.
  - Improve the parameters of the detector to make it consistent
  - Maybe apply more pre-processing to the image
  - Replace the placeholder images in the test suite with more (and real world) images.

- Testing  
 Many nodes are not tested, but should be.

- Improve Travis speeds  
 Travis needs to download and build several dependencies before it can run the tests. Caching these dependencies should improve build times significantly.

- Test environment
  - RViz / gazebo with robot model and mocked sensors