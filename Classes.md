
## `GPRvirtual` class

```r
setClass(
  Class = "GPRvirtual",
  contains = "VIRTUAL",
  slots = c(
    version      = "character",  # class version
    name         = "character",  # data name
    path         = "character",  # data file path
    desc         = "character",  # data description
    mode         = "character",  # reflection/CMP/WARR (CMPAnalysis/spectrum/...)?
    date         = "Date",       # survey date (format %Y-%m-%d)
    freq         = "numeric",    # antenna frequency
    
    data         = "array",      # data
    dunit        = "character",  # data unit
    dlab         = "character", 
    
    spunit       = "character",  # spatial unit
    crs          = "CRS",        # coordinate reference system of @coord
    # ? coordref = "numeric",    # coordinates references or "center" or "centroid"
    
    # removed because GPRcube use dx:  x = "numeric",    # trace position
    xunit        = "character",  # horizontal unit
    xlab         = "character",
    
    # removed because GPRcube use dz:  z = "numeric",    # depth/time position (vertical)
    zunit        = "character",  # time/depth unit
    zlab         = "character",
    
    vel          = "list",   # velocity model (function of x, y, z)
    
    proc         = "list",       # processing steps
    delineations = "list",       # delineations
    md           = "list"        # data from header file/meta-data
  )
)
```




### `GPRvirtual` slots: default values, empty check

Slot            | Dim    | Default                          | Empty check
----------------|--------|----------------------------------|-------------------------------------
`@version`      | 1      | `"0.9.1.2"`                      |  X
`@name   `      | 1      | file name without extension      |  X
`@path`         | 1      | file path/`""`                   |  X
`@desc`         | 1      | `""          `                   |  X
`@mode`         | 1      | `"CO"`/`"CMP"`/`"WARR"`          |  X
`@date`         | 1      | `Sys.Date()`                     |  X
`@freq`         | 1      | `NA_real_`                       | `is.na(x@freq)`
`@data`         | n,m,k  | data                             |  X
`@dunit `       | 1      | `"mV"`/`""`                      |  X
`@dlab`         | 1      | amplitude/semblance/energy/`""`  |  X
`@spunit`       | 1      | `""`                             | `x@spunit == ""`
`@crs`          | 1      | `NA_character_`                  | `is.na(x@crs)`
`@xunit`        | 1      | `"m"`/`""`                       | `x@xunit == ""`
`@xlab`         | 1      | `"Position"`                     |  X
`@zunit`        | 1      | `"ns"`/`""`                      | `x@zunit == ""`
`@zlab`         | 1      | `"Two-way travel time"`          |  X
`@vel `         | 1/...  | `list(0.1)`                      | `length(x@vel) == 0`
`@proc`         |0/...   | `list()`                         | `length(x@proc) == 0`
`@delineations` |0/...   | `list()`                         | `length(x@delineations) == 0`
`@md  `         |0/...   | `list()`                         | `length(x@md) == 0`

"X" means "no need to check" (has never zero-length)

Check:

- **`@z`**: 
  - depth (reverse axis) or elevation or anything else...
  - check for increasing/decreasing values
- **`@vel`**: 
    - problem in `plot.GPR()`: right axis that displays depth, how to do when velocity is not constant? (take the mean velocity?)
    - must be zero-length when `z` is depth (e.g., after migration)?
- **`@#unit`**, two options
    - change the units with `xunit()`
    - update the units by unit conversion: `convertXunit()`
    - `isZDepth()` (opposite of `isZTime()`)
- **`@mode`**:
    - `CO`, `CMP`, (`WARR` ?)
    - `velSpec`
    - `vel`
- **`@mode` checker:**
    - `isCommonOffset()`, `isCMP()`, `isWARR()`, (`isMO()`??)
    - `isVelSpectrum()` 
- **`@md`:**
    
    A list of:
    - `$clip`: the clipped amplitude values
    - `$GPS`: the GPS data red with `readGPR()`

Check that too:

- **`surveymode()`**
    `surveymodeCMP(x) <- antsep` (or `surveymodeCMP(x, antsep)`) as a shortcut for
    If `antsep = NULL`, `@x` is not changed
    
    ```
    surveymode(x) <- "CMP"
    xpos(x) <- seq(1, by = 0.5, length.out = ncol(x))
    ```

IDEA:

- Add a slot `@temp` to store some secondary informations returned by a function
  that will be automatically deleted by the next function. Example of 
  information stored:
  
  deconvolution: 
  
  - filter power $b^T b$
  - squared error filter $e^T e$


### Links between slots

Updated slot | Slot to update  | Notes
-------------|-----------------|----------------------------
`@xunit`     | `@vel`          | todo: `convertXunit()`: also convert the unit of `@vel`
`@zunit`     | `@vel`          | todo: `convertZunit()`: also convert the unit of `@vel`
`@crs`       | `@spunit`       | `crsUnit()`
`@mode`      | `@antsep`/`@x`  | todo: `surveymode()`/ `surveymodeCMP(x)` 
`@vel`       | `@zunit`        | e.g., `m` in case of time-to-depth conversion
~            | `@zlab`         | e.g., `depth` in case of time-to-depth conversion


## `GPR` class

**can be manipulated like a matrix**


```r
setClass(
  Class    = "GPR",
  contains = "GPRvirtual",
  slots    = c(
    z0           = "numeric",    # time-zero or depth zero
    time         = "numeric",    # time of the trace recording
    antsep       = "numeric",    # antenna separation
    markers      = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    
    x            = "numeric",    # trace position
    z            = "numeric",    # depth/time position (vertical)
    
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
    
    angles      = "matrix"       # theta, phi
  )
)
```



### `GPR` slots: default values, empty check


Slot        | Dim    | Default                      | Check "emptyness"
------------|--------|------------------------------|-------------------------------------
`@z0`       | n      | `rep(0, ncol(x))`            | `isTime0Zero()`/ `all(x@z == 0)`
`@time`     | m      | `rep(0, ncol(x))`            | `all(x@z == 0)`
`@antsep`   | 1/m    | `NA_real_`                   | `is.na(x@antsep)`
`@markers`  | m      | `rep("", ncol(x))`           | `sum(trimStr(x@makers) != "") == 0`
`@ann`      | m      | `rep("", ncol(x))`           | `sum(trimStr(x@ann) != "") == 0`
`@x   `     | m      | trace position               |  X
`@z   `     | n      | time/depth                   |  X
`@coord`    | m,3    | `matrix(nrow = 0, ncol = 3)` | `length(x@coord) == 0`
`@rec  `    | m,3    | `matrix(nrow = 0, ncol = 3)` | `length(x@rec) == 0`
`@trans`    | m,3    | `matrix(nrow = 0, ncol = 3)` | `length(x@trans) == 0`
`@angles`   | m,2    | `matrix(nrow = 0, ncol = 2)` | `length(x@angles) == 0`

Check:

- do not shift the traces of the migrated data but store the elevation in coordinates (?)
- When subsetting or croping (`crop()`) a GPR data, do not recompute `@x` based
  on the croped `x@coord` but subset `@x` (so that the user see that the data
  is a subset of the original data)
- **`@z0`** no need if `@z` is depth
- **`@freq`** could be used to (BUT maybe better to estimate the return frequency) 
  - determine the period length of the signal,
  - estimate the Fresnel zone
  
- **`@antsep`** 
    - Our GPR-scanner works with stepped frequency between 0,2 - 4,0 GHz. Is there any guide on how to set up for that? (because RGPR ask to set antsep and freq...)
- **`@ann`** could be: (position along profile, annotation) = data.frame? 
  But is it necessary? Can project any spatial data on GPR line with `closestTr()`
- **`@time`**

    ```r
    # dd = date, n = ncol(x)
    setRecTime <- function(dd, n)
    as.double(as.POSIXct(
      strptime(paste(dd, "01:30:00"), "%Y-%m-%d %H:%M:%S")
    )) + 1:n
    ```

### Links between slots

Updated slot | Slot to update  | Notes
-------------|-----------------|----------------------------
`@z`         | `@z0`           | `???`
`@coord`     | `@x`/all        | `.updateXpos()`/ `spRmDuplicates()`
`@x`         | `@antsep`/      | if mode CMP -> `xpos()` OK

Never let the user update `@x`, let him only update `x@coord`!

## `GPRset` class

**can be manipulated like a matrix/3D array**


When to use?

* multiple-frequency recording GPR: `@y` <-> `@freq`
* output of transforms:
    * 1-D spectrum: phase + amplitude (`@y` <-> spectrum frequencies)
    * SVD: eigenimages (`@y` <- eigenvalues)
* multiple-CMP (CMP along y-values, `@y` <-> antenna separation distance)

```r
setClass(
  Class = "GPRset",
  contains = "GPR",
  slots = c(
    y            = "numeric",    # y-values, length = p
    yunit        = "character",  # set units, length = 1|p
    ylab         = "character",  # set names, length = 1|p
    formula      = "expression"   # or "function" GPR = a*GPR1 + b*GPR2 + c*GPR3 + ....
  )
)
```


- **`@data`**: an array containing p GPR data. Get the $k^\text{th}$ GPR data with `x[[k]]` or `x[ , ,k]` and the samples i, j of the $k^\text{th}$ GPR data with `x[[k]][i, j]` or `x[i, j, k]`
- **`@freq`**: can contain several frequency (e.g., when reading dual frequency files) -> length(@freq) > 0
    
- Function `GPRset::backTransf()`

### `GPRset` slots: default values, empty check

Slot             | Dim    | Default                        | Empty check
-----------------|--------|--------------------------------|-------------------------------------
`@y`             | p      | `1:p`                          |  X
`@yunit`         | 1      | `""`                           |  -
`@ylab`          | 1      | `""`                           |  X
`@formula`       | -      | ????                           |  -


## `GPRcube` class

**can be manipulated like a 3D array**


```r
setClass(
  Class = "GPRcube",
  contains = "GPRvirtual",
  slots = c(
    dx     = "numeric",
    dy     = "numeric",
    dz     = "numeric",
    ylab   = "character",  # y name
    
    center = "numeric"     # coordinates grid corner bottom left (0,0, 0)
    rot    = "numeric"     # grid rotation
  )
)
```

### `GPRcube` slots: default values, empty check

Create a `GPRcube`:

- with interpolation of several GPR data
- without interpolation of a dense array of GPR data


Slot        | Dim    | Default                              | Check
------------|--------|--------------------------------------|-------------------------------------
`@dx`       | 1      | x-resolution                         |  X
`@dy`       | 1      | y-resolution                         |  X
`@dz`       | 1      | z-resolution                         |  X
`@ylab`     | 1      | `""`                                 |  X
`@center`   | 2      | `c(0, 0, 0)`                         | `all(x@center == 0)`
`@rot`      | 1      | `0`                                  |  `all(x@transf == 0)`


## `GPRslice` class

**can be manipulated like a raster class**

```r
setClass(
  Class = "GPRslice",
  contains = "GPRcube"
  slots = c(
    z     = "numeric",
    dlim  = "numeric"  # value range in the GPRcube object
  )
)
```

Slot        | Dim    | Default                              | Check
------------|--------|--------------------------------------|-------------------------------------
`@z`        | 1      |  -                                   |  X
`@dlim`     | 2      |  -                                   |  X



## `GPRsurvey` class

**can be manipulated like a `sf` object**

When to use?

* many GPR data -> `GPRsurvey()`
* GPR array -> `readGPR()` (see airborn GPR survey in souadi arabia)

```r
setClass(
  Class="GPRsurvey",  
  slots=c(
    version       = "character",  # version of the class
    paths         = "character",  # filepath of the GPR data
    names         = "character",  # names of the GPR profiles
    descs         = "character",  # descriptions of the GPR profiles
    modes         = "character",  # survey mode (reflection/CMP)
    
    dates         = "Date",       # dates  of the GPR profiles
    
    freqs         = "list",    # frequencies of the GPR profiles
    antseps       = "numeric",    # antenna separation of the GPR profiles
    
    spunit        = "character",  # position units  !!!length = 1!!!
    crs           = "character",  # coordinates reference system
    #coordref      = "numeric",   # reference position
    coords        = "list",       # (x,y,z) coordinates for each profiles
    
    intersections = "list",       # (x,y) position of the profile intersections
    markers       = "list",       # fiducials of the GPR profiles
    
    nz            = "integer",
    zlengths      = "numeric",    # depth/time window (vertical)
    zunits        = "character",  # time/depth unit  !!!length = 1!!!
    nx            = "integer",    # to control if nrow(@coord) == ncol(x[[i]])
    xlengths      = "numeric"     # depth/time window (vertical)
  )
)

```


### `GPRsurvey` slots: default values, empty check


Slot             | Dim    | Default                        | Empty check
-----------------|--------|--------------------------------|-------------------------------------
`@version`       | 1      | `"0.9.1.2"`                    |  X
`@names`         | k      | `rep("", k)`                   |  X
`@paths`         | k      | `rep("", k)`                   |  X
`@descs`         | k      | `rep("", k)`                   |  X
`@modes`         | k      | modes `GPR`                    |  X
`@dates`         | k      | dates `GPR`                    |  X
`@freqs`         | k      | freq `GPR`                     | `is.na(x@freqs)`
`@antseps`       | k      | antsep `GPR`                   | `is.na(x@antseps)`
`@spunit`        | 1      | vector of `""`                 | `x@spunit == ""`
`@crs`           | 1      | vector of `NA_character_`      | `is.na(x@crs)`
`@coords`        | k      | list of `<0 x 0 matrix>`       |  `sapply(x@coords, length) == 0`
`@intersections` | 0/k    | `list()`                       | `length(x@intersections)`
`@markers`       | k      | list of vectors of `""`        |  X
`@nz`            | k      | nz  `GPR`                      |  X
`@zlengths `     | k      | zlengths `GPR`                 |  X
`@zunits`        | k      | zunits `GPR`                   | X
`@nx`            | k      | nx `GPR`                       | X
`@xlengths  `    | k      | xlengths `GPR`                 | X


- `@antseps` -> if `length(x@antsep) > 1` (CMP or WARR), then:
  - `@antsep[i] <- -1`
  - when printing, show `-` for antseps.
  - when plotting show coordinates Tx and Rx or virtual trace(s) 
    (add an argument for that in `plot.GPRsurvey`)
- `@freqs` -> if `length(x@freq) > 1` (GPRset object with multi-frequency data), then:
  - when printing show `100, 200, ...` (for example)
- `@crs` if all the values are identical up to some empty values (`NA_character_`): 
  `x@crs <- unique(x@crs[!is.na(x@crs)])`
- `@spunit` if all the values are identical up to some empty values (`"`): 
  `x@spunit <- unique(x@spunit[x@spunit != ""])`
- same for  `@zunits` ??? FIXME
- `@coords` -> how do represent/display CMP coordinates?



Raise an error or propose an automatic conversion (??) when:

- `@crs` are differents -> `spProject()`
- `@zunits` are differents -> `convertZunit()`
- `@spunits` are differents -> depend on `@crs` if not use `convertSPunit()`

### Links between slots

Changed slot | Slot to update | Function
-------------|----------------|-----------------------------------------------
`@crs`       | `@spunit`      | `crsUnit()`
`@coords`    | `@intersecs`   | `spIntersect()`
 ~           | `@xlengths`    | `pathLength()` (only for matrix)
 ~           | (`@nx`) if trace number changed          | `nrow(@coords[[i]])`


- `@coords` if set `<0 x 0 matrix>`, what happens to `@xlengths`? -> keep its current value!
- 


**BE CAREFUL**: when the dimension of the data is modified, 
need to save *temporary files* for the following functions:

- `spInterp()`
- ??
