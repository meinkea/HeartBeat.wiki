Welcome to the HeartBeat wiki!

This goes through the basic setup process for running the UKF.

#### Table of contents

# Setup

To help get you started, there is a template for the information that needs to be provided called "template.txt".

The file looks like this...

```
%%
%==========================================================================
%========================= User  System Setup =============================
%==========================================================================

% ===================== Import User System Directory =====================

addpath('./simulation/   /');

% ======================== Measurement Simulation ========================

% -- Measurement Time
t_sim_start =          % start time
t_sim_end   =          % end time
dt_sim      =          % time between measurements

tm = 

% -- True Inital State
x_init = 

true_meas = 

% -- Noisy Measurements
zm = 


% ============================ USER UKF DESIGN ============================

% STATE DESIGN

% -- Parameter Initialization
x_init =
p_init =

% -- State Vector
x_user = {     zm(1) 'state'     'lognormal';...
               zm(2) 'state'     'lognormal';...
           p_init(1) 'parameter' 'lognormal';...
           p_init(2) 'parameter' 'lognormal'};
        

% -- State Estimator Variance and Covariance Matrix
P_user = 


% PROCESS DESIGN

% -- Process Model
process_model_function__user = 

% -- Process Model Forcast Time
t_last_update =        % time at last update
t_prior =              % time at prior, this is updated in loop
dtp =                  % time per step in sigma predecition projection

% -- Process Model Variance and Covariance Matrix
Q_user = 

% -- State Function Model parameters (vargz for state_transition())
state_transition__vargz = 


% MEASUREMENT DESIGN

% -- Measurement function
get_measurement__user = 
get_measurement__vargz = 

% -- Measurement Variance and Covariance Matrix
R_user = 

% -- State to Measurement function
meas_to_state__user = 
meas_to_state__vargz = 


% UKF PARAMETER DESIGN

% -- Sigma Points tuning parameters
alpha =      
beta  =      
kappa =  


% === End of User Input ===
```

##Import Implementation

### Import User System Directory

The first line provides a way to import your specific implementation.
```
addpath('./simulation/XXX/');
```
Replace XXX with your folder name.  This folder should be kept in the `simulation` folder.


### Measurement Time
Currently, this UKF is for batch preprocessing purposes.  Because of this, this is where you tell where the time stamps are for when measurements were generated.

Time of first measurement (start of simulation)
```
t_sim_start =          % start time
```
Typically you can set this to zero.

The time of last measurement (end of simulation)
```
t_sim_end   =          % end time
```

The time between simulated measurements
```
dt_sim      =          % time between measurements
```
Matlab's ODE solvers will take a step size that it thinks is appropriate, regardless of what is set here, and interpolate for the step size you defined.

Measurement timestamp array
```
tm = 
```
Unless you are doing something special in particular, it is recommended to set `tm` as follows
```
tm = t_sim_start:dt_sim:t_sim_end;
```

## User UKF Design

###State Design
#### Parameter Initialization 
This is for aiding in making the state vector.
```
x_init =
p_init =
```
It is optional to use.

#### State Vector
```
x_user = { state_init, type, distribution_type }
```
`state_init` can be any reasonable value.  States can typically use the first measurement as an initial value.
`type` can be 'state' or 'parameter'
`distribution_type` can be 'gaussian' or 'lognormal'

Here is an example
```
x_user = {     zm(1) 'state'      'lognormal';...
               zm(2) 'state'      'lognormal';...
           p_init(1) 'parameter'  'lognormal';...
           p_init(2) 'parameter'  'lognormal'};
```

####System Covariance Matrix
This is the initial variance and covariance of the initial state in the state vector.
```
P_user = 
```
If these are guesses, set to high-ish values.
You only need to set the diagonal values.

example
```
P_user = [[  10.0     0.0     0.0     0.0    ];...
          [   0.0    10.0     0.0     0.0    ];...
          [   0.0     0.0    10.0     0.0    ];...
          [   0.0     0.0     0.0    10.0    ]];
```

###Process Design
Give a handle to your process model here
```
process_model_function__user =
```
The function must take