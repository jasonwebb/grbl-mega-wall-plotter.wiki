Although all of my changes will be obvious by comparing the various commits of this branch to the master, I've created a descriptive list of tasks to help me focus my efforts and verify my thought processes. If you feel that any of these changes are not needed, or that there are other things that need to be changed that I did not think of, please get in touch.

---

_Currently this branch is an extension of Grbl v1.1. If newer versions of Grbl come out I cannot guarantee that this branch will be updated along with it, though you are welcome to do so in a new fork._

---

- [X] **config.h** - add a new high-level ``#define`` flag (``WALL_PLOTTER``) that can be used throughout the system to control program flow ([see lines 182-184](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/config.h#L182-L184)).

- [ ] **defaults.h**
  - [X] Add a new defaults group (``DEFAULTS_WALL_PLOTTER``) and update all values to match my test rig ([see lines 455-492](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/defaults.h#L455-L492)).
  - [ ] Add an additional documentation block to describe how various ``#define``s are used that may not be as intuitive as typical Cartesian machines.

- [ ] **limits.c** - update to include new custom homing routine. Need to test out a few homing routine ideas before deciding on one, so I’ll opt to skip this in favor of manual calibration for first release.

- [X] **nuts_and_bolts.h** - extend ``#ifdef`` conditional for mapping the ``X_AXIS``, ``Y_AXIS`` motors to ``A_MOTOR``, ``B_MOTOR`` (see [line 39](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/nuts_bolts.h#L39)) to also include ``WALL_PLOTTER``.

- [X] **planner.c**
  - [X] _plan_buffer_line()_
    - [X] Add a new conditional to update ``position_steps`` using new custom wall plotter kinematic calculation functions (see [lines 335-338](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/planner.c#L335-L338))
    - [X] Add a new conditional to update ``target_steps`` (see [lines 344-347](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/planner.c#L344-L347)) and ``block->steps`` (see [lines 352-354](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/planner.c#L352-L354)) based on new kinematic calculations.
    - [X] Add a new conditional to calculate ``delta_mm`` based on kinematic calculations (see [lines 377-384](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/planner.c#L377-L384)).
  - [ ] _plan_sync_position()_ - update to call new custom system functions to convert X,Y to polar coordinates (see [lines 511-518](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/planner.c#L511-L518)).

        _Make sure to follow the NOTE ([line 478](https://github.com/gnea/grbl/blob/af17f0071f1b964c32962d486f0351bdc6f7a6d9/grbl/planner.c#L478-L479)) about accommodating motor configurations that are not in the same coordinate frame as the machine._

- [X] **report.c** - update _report_buld_info()_ to output a new, unique character over serial to indicate ``WALL_PLOTTER`` has been defined (see [lines 364-366](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/report.c#L364-L366)). Since 'P', 'W' and 'V' are all used already, I need to decide on a new one. How about 'G'?``

- [X] **system.c** - add new kinematic equations allowing other parts of the system to convert back and forth between X,Y and A,B coordinates.
  - [X] Add new kinematic functions to convert position to steps (see [lines 330-342](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/system.c#L330-L342)):
    - [X] _system_convert_wall_plotter_to_x_axis_steps()_
    - [X] _system_convert_wall_plotter_to_y_axis_steps()_
  - [X] Update _system_convert_axis_steps_to_mpos()_ to call custom kinematic functions for converting Cartesian position to steps (see [lines 392-399](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/system.c#L392-L399)).

- [X] **system.h** - add function headers to reflect new custom kinematic functions (see [lines 182-186](https://github.com/jasonwebb/grbl-mega-wall-plotter/blob/master/grbl/system.h#L182-L186)).
