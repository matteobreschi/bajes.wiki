In this page, we show how to setup a customized inference and how to use
the pipeline for gravitational-wave data supplied together with the *bajes* package.

[[_TOC_]]

## Customized inference

The user might be interested in running a parameter estimation job
providing a customized likelihood and prior.
In *bajes* this is possible employing the `main` routine.

The user should write a `prior.ini` file
containing the information associated to every 
parameter, e.g.
```
[x1]
min=-10
max=10

[x2]
min=-10
max=10

[x3]
min=-10
max=10
prior=custom
```
The names of the parameters are taken from the string contained in 
the brackets. 
The `min` and `max` arguments are mandatory and they define the
prior bounds for each parameter.
Additional information can be passed to the prior object:
the `periodic` argument activates periodic boundary conditions
and the `prior` option modifies the prior distribution.
For the latter, the following keywords are allowed:
* `uniform` (default)
* `log-uniform`
* `linear`
* `quadratic`
* `cosinusoidal`
* `sinusoidal`
* `power-law` (requires `deg`)
* `triangular` (requires `mode`)
* `exponential` (requires `tau`)
* `normal` (requires `mu` and `sigma`)
* `custom`

In our example, the `prior.ini` file will generate a three-dimensional
parameter space, where `x1` and `x2` are uniformly distributed,
while `x3` has a customized prior distribution.
With the option `prior=custom`, 
the routine will inspect the `like.py` file for a `log_prior_{parameter-name}` method.

Then, the user can write a customized likelihood in a `like.py` file
defining a standard Python method. The function should be named `log_like`
and it should take a single argument corrisponding to a parameter dictionary. 
Following the previous example, we can define a Gaussian likelihood as
```python
import numpy as np

def log_prior_x3(x):
    return 0.5*np.log(1+x**2)

def log_like(pars):
    x = np.array([pars['x1'], pars['x2'], pars['x3']])
    return -0.5*np.sum(x**2)
```
Note that the `like.py` contains also the method for the prior of `x3`,
named `log_prior_x3` and
requested by the argument `prior=custom`.
In this case the prior method is expected to receive a float number. 

Given the `prior.ini` and `like.py` files, 
the parameter estimation run can be submitted with the command 
```
python -m bajes -p prior.ini -l like.py -o ./outdir/
```
where the command `-o` points to the output directory.
The full list of arguments can be found typing `python -m bajes --help`.
Visit [`inf_tutorial`](https://git.tpi.uni-jena.de/mbreschi/bajes/-/blob/master/docs/inf_tutorial.ipynb) for more details.

## The gravitational-wave pipeline

*bajes* provides a pipeline targeted for GW parameter estimation.
The submission file for the pipeline can be generated though a configuration file
running the command
```
bajes_pipe.py config.ini
```
For the full options available for the configuration file see [config_example](https://git.tpi.uni-jena.de/mbreschi/bajes/-/blob/master/docs/config_example.ini).
In general, the pipeline includes specific functionalities for the GW events 
released with [GWTC-1](https://dcc.ligo.org/LIGO-P1800307/public), such as power spectral densities and calibration envelopes.
For these events, the user can used the specific flag, e.g. `event=GW150914` in the `[gw-data]` section. For the events that are not included in GWTC-1, the user has to specify the correct GPS time `t-gps` consistently with [GWOSC](https://www.gw-openscience.org/). 
We recall that the nominal GPS time corresponds to the central value of the analyzed time axis.
Moreover, for these events,
the user has to provide the related data, e.g. power spectral densities.
*bajes* includes a functionality, i.e. [`evaluate_psd`](https://git.tpi.uni-jena.de/mbreschi/bajes/-/blob/master/bajes/obs/gw/noise.py#L6),
for the PSD estimation based Welch's method.
The available detecors are:
* `H1` for LIGO Hanford
* `L1` for LIGO Livingston
* `V1` for Virgo
* `K1` for KAGRA
* `G1` for GEO600
* `I1` for the fiducial location of LIGO India
* `ET1`, `ET2` and `ET3` for the fiducial locations of Einstein Telescope 
* `CE` for the fiducial location of Cosmic Explorer
* `CE-North` and `CE-South` for the updated fiducial locations of Cosmic Explorer. The corresponding fiducial design ASD can be selected using the flags: `CE-North-40`, `CE-North-20`, `CE-North-lf`, `CE-North-pm`, and analogously for `CE-South`.


The final output of the *bajes* GW pipeline is a `summary.hdf5`. The file can be converted to a dictionary using the function [`bajes.pipe.load_dict_from_hdf5`](https://git.tpi.uni-jena.de/mbreschi/bajes/-/blob/master/bajes/pipe/__init__.py#L208).
The output summary contains the following keys:
* `parameters`: parameter space information
    * `names` : list of parameters names
    * `bounds` : list of parameters bounds
* `constants` : constant values
    * `seglen` : duration of the segment [seconds]
    * `srate` : sampling rate [Hertz]
    * `t_gps` : nominal GPS time
    * ...
* `data`: analyzed data information
    * `strain` : information on the analyzed data
        * detector ifo, e.g. `H1` [one entry for each detector]
            * `time` : time axis
            * `series` : data in time-domain
            * `freq` : frequency axis
            * `spectrum` : spectrum in frequency-domain
    * noise : information on the PSD
        * detector ifo, e.g. `H1` [one entry for each detector]
            * `freq` : frequency axis
            * `spectrum` : amplitude spectral density
    * `waveform` : information on the reconstructed waveform
        * `time` : time axis
        * `series` : median reconstructed waveform
        * `series_up` : upper bound (90% c.l.) reconstructed waveform
        * `series_lo` : lower bound (90% c.l.) reconstructed waveform
        * `freq` : frequency axis
        * `spectrum` : spectrum reconstructed waveform
        * `series_whiten` : whitened median reconstructed waveform
        * `series_whiten_up` : whitened upper bound (90% c.l.) reconstructed waveform
        * `series_whiten_lo` : whitened lower bound (90% c.l.) reconstructed waveform
* `prior_samples` : prior samples for each parameter
    * parameter name, e.g. `mchirp` [one entry for each parameter]
* `posterior_samples` : posterior samples for each parameter
    * parameter name, e.g. `mchirp` [one entry for each parameter]
* `SNR` : posterior on the SNR
    * `indeces` : corresponding indeces of the posterior file used to compute the SNR (for reproducibility)
    * `network_mf` : network matched-filtered SNR
    * `network_opt` : network optimal SNR
    * `H1_mf` : matched-filtered SNR for H1
    * `H1_opt` : optimal SNR for H1
    * (so on for the other detectors)