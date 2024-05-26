## Short overview of the organization of the `pyGPR` package

* [01. GPR data representation](https://github.com/emanuelhuber/pyGPR/wiki/01.-GPR-data-representation)
* [02. Classes](https://github.com/emanuelhuber/pyGPR/wiki/02.-Classes)
* [03. Read GPR data](https://github.com/emanuelhuber/pyGPR/wiki/03.-Read-GPR-data)


## Introduction to GPR data


### GPR trace (A-scan)

**GPR trace.** During GPR data acquision, an electromagnetic wave is emitted and its electric 
voltage is recorded by one or more receivers. For every emitted electromagnetic 
wave, each receiver generate a one-dimensional time-series signal called *trace* or 
*A-scan*. This trace can be written as an amplitude as a function of time $g(t)$.

![GPR-trace-example-1](https://github.com/emanuelhuber/pyGPR/assets/12541363/80878807-4906-49a5-a0c8-641b0faf8e87)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/25423296/163456776-7f95b81a-f1ed-45f7-b7ab-8fa810d529fa.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>


**Trace coordinates.** Coordinates $\left(x, y, z \right)$ can be assigned to every trace. The trace coordinates
are generally set to equal to coordinates of the mid-point between transmitter and receiver. In this case, the trace coordinates are virtual.

**Trace orientation.** Because of
the spatial configuration of the transmitter and receiver with regard to the
investigated media and of the antenna design, only a part of the emitted electromagnetic wave is recorded.
Therefore, a trace (recorded signal) is only representative of a spatially limited part
of the investigated media, generally between the transmitter and the receiver. That is why the traces are conveniently represented perpendicularly to the acquisition 
surface and the trace orientation is defined by two angles $\varphi$ 
and $\theta$ (called yaw and pitch in aerospace).


The *virtual* trace position and orientation is therefore defined by $\left(x, y, z, \varphi, \theta \right)$.

![GPR_trace](https://github.com/emanuelhuber/pyGPR/assets/12541363/8b9de620-7764-46e0-9112-a80e093a6eaf)



### Acquisition modes


The Figure below shows the most common GPR acquisition modes for surface data collection. 

The *common-offset* reflection (CO) mode is the most popular. In this mode,
the electromagnetic waves are emitted and recorded by a transmitter-receiver 
pair with constant separation distance (offset).

Surveys were the measurements are performed at different distances between 
transmitter and receiver are called *multi-offset* and include the following 
survey modes:

- *common mid-point* (CMP) mode where the distance between transmitter and receiver is increased stepwise while keeping the center point (mid-point) at the same place.
- *wide-angle relfection and refraction* (WARR) mode where the distance between transmitter and receiver is increased stepwise while the transmitter or emitter position is fix.
- *multifold* (MO) mode: multi-offset survey performed at each stations



![GPR_modes](https://github.com/emanuelhuber/pyGPR/assets/12541363/6e4633e9-4912-46d3-bdc7-fb948cc4ba20)



**WARR vs. CMP.** WARR data are, up to our knowledge, processed the same way as CMP data and therefore `RGPR` does not distinguish between both modes at the exception of the coordinates of the trace, transmitter, and receiver.

> Multi-offset  GPR  data  are  typically  analyzed  by  applying normal-moveout  (NMO)  corrections  to  determine  the  one-dimensional  velocity  structure  of  the  subsurface
> source: https://www.hydrol-earth-syst-sci.net/16/4009/2012/hess-16-4009-2012.pdf



**Transillumination modes.** The transillumination (i.e., cross-boreholes) survey modes (zero-offset profiling and multi-offset gather) are not yet directly supported by RGPR. Nevertheless, you can use RGPR to read and process these data.





### GPR data representation


![GPR_2D3D](https://github.com/emanuelhuber/pyGPR/assets/12541363/381f395a-6ead-4a38-9fc9-3a84ae9bfe88)



