# Simulation Experiment Description

This document specifies a declarative description for experiments represented by groups of simulations.

The current version is `0.1.4`.

## 1. Purpose and scope

This document describes an XML-based format that states *what*, *where* and *how* to (co-)simulate model(s) under *parametrization* and *uncertainty*. In particular, it contains information on which parameters are uncertain and how they are distributed, the sampling design, and which signals to record. It contains no results.

The format is the contract between programs.

1. A tool is used to configure the experiment writing the file;
2. A tool is used to run the preconfigured experiment;
3. A tool is used to analyze the results.

The terms used in this document are defined below.

- An **environment** is one model with its format and its runner.
- A **parameter** is a model input that the experiment sets.
- A **signal** is a time series that the experiment records.
- A **run** is one simulation with one set of parameter values.
- A **target** is the address of a model variable.

## 2. Structure

The structure of the file is presented below as a tree, where `?` means optional, `*` means zero or more, and `+` means one or more.

```none
experiment                  name, schemaVersion
├─ provenance?
│  ├─ author?               author of the experiment
│  ├─ date?                 creation date of the file
│  ├─ tool*                 name, version?
│  └─ comment?              free text
├─ simulation
│  └─ environment+          name?
│     ├─ format             name, version?
│     ├─ model              path
│     │  └─ name?           model name
│     ├─ resource*          type, path
│     └─ runner             name
│        └─ setting*        name, value
├─ design                   method, framework?
│  ├─ samples?              number of runs (option "samples")
│  ├─ parameterSamples?     levels per parameter (required when method = grid)
│  ├─ boundary?             boundary included? (yes/no)
│  ├─ seed?                 seed number
│  ├─ start?                first run of the sequence (sequences only); earlier runs are discarded (burn-in)
│  ├─ path?                 design file (method = file)
│  └─ option*               name, value?, or child option*
├─ recording?
│  ├─ start?                first recorded time
│  ├─ interval?             recording interval
│  └─ interpolation?        recording interpolation
├─ execution?
│  ├─ timeout?              maximum duration of one run, in seconds
│  └─ parallel?             number of parallel simulations
├─ syntax?
│  ├─ scopeSeparator        character to access hierarchical levels
│  └─ methodSeparator?      character separating framework and method
├─ parameters
│  ├─ constant*             name
│  │  ├─ value              constant value
│  │  └─ target+            environment?, scope
│  ├─ marginal*             name
│  │  ├─ distribution       type
│  │  │  ├─ truncation?     lower, upper, probability, or sigma
│  │  │  └─ option*         name, value?, or child option*
│  │  ├─ design?            per-parameter overrides: parameterSamples, boundary
│  │  └─ target+            environment?, scope
│  ├─ copula*               grouping of marginal parameters
│  │  ├─ marginals          marginal entries
│  │  └─ distribution       type, correlation parameters
│  └─ derived*              name
│     ├─ expression         equation
│     └─ target+            environment?, scope
└─ signals
   └─ signal*               name
      └─ target             environment?, scope or method (only one target)
```

## 3. Elements reference

### 3.1 `<experiment>`

`<experiment>` is the root element. `name` labels the experiment. `schemaVersion` is the version of the specification the file conforms to.

### 3.2 `<provenance>` - optional

`<provenance>` is an optional element collecting metadata about the file itself. When present, it is the first child of `<experiment>`. It documents who configured the experiment, when, and with which tools. It has no effect on how the experiment is executed.

In the following table, we describe the child elements.

| Child element | Description                                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| `author`      | Optional. Free text. Author of the experiment.                                                                    |
| `date`        | Optional. Creation date of the file, in ISO 8601 format (`YYYY-MM-DD`).                                           |
| `tool`        | Optional and repeatable. Tool used to configure or write the file, with attributes `name` and optional `version`. |
| `comment`     | Optional. Free text.                                                                                              |

To conclude this Section, we present the following example of a `<provenance>` element.

```xml
<provenance>
    <author>giampa95</author>
    <date>2026-12-08</date>
    <tool name="file-configurator" version="0.3.0"/>
    <comment>Baseline experiment for the sensitivity study.</comment>
</provenance>
```

### 3.3 `<simulation>`

`<simulation>` describes the simulation settings under which each simulation runs. It contains one or more `<environment>` elements, each declaring its model and its runner. The assumption is that the co-simulation settings are already present within the communicating models. When several `<environment>` elements are declared, the simulation settings of each `<runner>` should agree with each other, e.g., the same stop time, so that the co-simulation runs consistently.

#### 3.3.1 `<environment>`

`<environment>` describes one model environment in which (part of) the experiment runs. It appears once for a single-model experiment, or several times for a co-simulation.

`<environment>` has the `name` attribute to identify itself. This attribute is optional when `<simulation>` contains a single `<environment>`, but it is required and unique when several are declared. `name` is used to reference an environment, e.g., by `<target>`.

In the following table, we describe the child elements.

| Child element | Description |
| ----- | ---- |
| `<format>` | Describes the format of the model through the `name` and `version` attributes. Examples of `name` are `modelica`, `fmi`, `ssp`, `spice`. |
| `<model>` | Describes the model through the `path` attribute. The optional child element `name` is needed by formats such as `modelica`, where the model is selected by name. |
| `<resource>` | Optional and repeatable. Format-specific resource of the environment, with attributes `type` and `path`. |
| `<runner>` | Runner that executes the model of this environment |

Model formats may need further resources, which are specific to each environment. They are declared with generic `<resource>` elements: the `type` attribute selects the resource kind from the format-specific vocabulary, and the `path` attribute gives its location. The following table lists some examples.

| Model format | Resource `type` | Description                                      |
| ------------ | --------------- | ------------------------------------------------ |
| `modelica`   | `package`       | Path for a *Modelica* package.                   |
| `ssp`        | `ssv`           | Path for a `.ssv` file, used as baseline values. |

To conclude this Section, we present the following examples of an `<environment>` element.

```xml
<environment name="plant">
  <format name="modelica" version="3.6"/>
  <model path="./models/SpringMass.mo">
    <name>SpringMass</name>
  </model>
  <resource type="package" path="./packages/mechanics/package.mo"/>
  <runner name="OMPython">
    <setting name="startTime" value="0"/>
    <setting name="stopTime" value="5"/>
    <setting name="solver" value="dassl"/>
  </runner>
</environment>
```

```xml
<environment name="controller">
  <format name="fmi" version="2.0"/>
  <model path="./fmus/DriveController.fmu"/>
  <runner name="FMPy">
    <setting name="start_time" value="0"/>
    <setting name="stop_time" value="5"/>
  </runner>
</environment>
```

##### 3.3.1.1 `<runner>`

Every `<environment>` declares exactly one `<runner>`.

The `name` attribute selects the runner that executes the model of its `<environment>`. The children `<setting>` entries, specified with `name` and `value`, set simulation settings from the runner's own vocabulary and are nested inside `<runner>`. In a co-simulation, settings that express the same concept across runners, such as the stop time, should agree.

Examples of runners are presented in the table below.

| Runner name   | Model format | Settings                                                                    |
| ------------- | ------------ | --------------------------------------------------------------------------- |
| `OMPython`    | `modelica`   | `startTime`, `stopTime`, `stepSize`, `tolerance`, `solver`, ...             |
| `Rumoca`      | `modelica`   | `t_end`, `dt`, ...                                                          |
| `FMPy`        | `fmi`        | `start_time`, `stop_time`, `step_size`, `relative_tolerance`, `solver`, ... |
| `OMSimulator` | `ssp`, `fmi` | `startTime`, `stopTime`, `tolerance`, ...                                   |
| `LTspice`     | `spice`      | `tstart`, `tstop`, `tstep`, ...                                             |
| `python`      | any          | user-defined                                                                |
| `c` / `c++`   | any          | user-defined                                                                |
| `rust`        | any          | user-defined                                                                |

To conclude this Section, we present the following example of a `<runner>` element.

```xml
<runner name="OMPython">
  <setting name="startTime" value="0"/>
  <setting name="stopTime" value="10"/>
  <setting name="solver" value="dassl"/>
</runner>
```

### 3.4 `<design>`

`<design>` describes how the samples of the marginal parameters are generated. It has one attribute, `method` - a generic method identifier, or eventually another one called `framework` - a generic Uncertainty Quantification (UQ) framework identifier.

In the following table, we describe the child elements. Each native element is equivalent to an `option` with the same name; a key may use only one spelling. When `method` is namespaced with a custom framework, all children are preferably declared as `option` elements, including those that have a native spelling such as `samples`.

| Child element | Description |
| ------------------ | ----- |
| `samples` | Number of runs. Not specified when `method` = `grid`. |
| `parameterSamples` | Number of levels of each marginal parameter. Required when `method` = `grid`, not used otherwise. |
| `boundary` | `yes` or `no`. Whether the boundary points are included in the design. |
| `seed` | Optional. Seed number. |
| `start` | Optional. Non-negative integer indicating the first run of the sequence; earlier runs are discarded (burn-in). Only for extendable sequences. |
| `path` | Path of the design file. Required when `method` = `file`, not used otherwise. |
| `option` | Zero or more, recursive: `name` with `value`. |

With `method` = `nominal`, one single simulation is run with the nominal values of the parameters, specified as `<nominal>...</nominal>` within `distribution`. With `method` = `corners`, each marginal parameter takes the lower and upper bounds of its truncation interval (or of its support, for distributions with bounded support). With `method` = `grid`, `<samples>` is not specified and `<parameterSamples>` gives the number of levels of each marginal parameter; a parameter-level `<design>` override can change the number of levels and the boundary inclusion of a single parameter. The design is the full factorial of those levels. With `method` = `file`, `samples` must equal the number of data rows and the columns must match the marginal parameter names exactly, in any order. With sequence methods, `seed` fixes the sequence and `start` with `samples` selects the first run of the sequence to use, discarding the earlier ones (burn-in); with `lhs`, `grid` or `random`, `start` does not make sense.

To conclude this Section, we present the following examples of a `<design>` element.

```xml
<design method="sobol">
    <samples>1024</samples>
    <seed>42</seed>
</design>
```

```xml
<design framework="uqlab" method="akmcs">
    <option name="samples" value="200"/>
    <option name="max_iterations" value="50"/>
    <option name="surrogate">
        <option name="type" value="kriging"/>
    </option>
</design>
```

```xml
<design method="file">
    <samples>8</samples>
    <path>./designs/unit8.csv</path>
</design>
```

Note that the `<design>` inside `<marginal>` accepts only the per-parameter settings `parameterSamples` and `boundary`, in native or `option` spelling. It inherits `method` from the experiment-level `<design>` and overrides values per key for that parameter only. The remaining children of `<design>` (`samples`, `seed`, `start`, `path`) describe the experiment as a whole and cannot be overridden per parameter.

### 3.5 `<recording>` - optional

`<recording>` is an optional element providing details on recording.

In the following table, we describe the child elements.

| Child element   | Description                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------- |
| `start`         | First recorded time.                                                                                              |
| `interval`      | Recording interval.                                                                                               |
| `interpolation` | Recording interpolation, used when `interval` differs from the runner's interval. Examples are `linear` or `zoh`. |

Note that these elements are useful when the user needs to reduce output volume and storage.

To conclude this Section, we present the following example of a `<recording>` element.

```xml
<recording>
    <start>2</start>
    <interval>0.02</interval>
    <interpolation>linear</interpolation>
</recording>
```

### 3.6 `<execution>` - optional

`<execution>` is an optional element providing details on experiment execution.

In the following table, we describe the child elements.

| Child element | Description                                                                                                                                   |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `timeout`     | Optional. Maximum duration of one run, in seconds.                                                                                            |
| `parallel`    | Optional. Positive integer indicating the number of parallel simulations. When it is not declared, the simulations are executed sequentially. |

To conclude this Section, we present the following example of an `<execution>` element.

```xml
<execution>
    <timeout>600</timeout>
    <parallel>8</parallel>
</execution>
```

### 3.7 `<syntax>` - optional

`<syntax>` is an optional element specifying details regarding syntax.

An example of syntax is the following one.

```xml
<syntax>
    <scopeSeparator>:</scopeSeparator>
    <methodSeparator>.</methodSeparator>
</syntax>
```

#### 3.7.1 `<scopeSeparator>` - optional

A **scope** is the full address of a variable inside the model. It is specified in the `<target>` of each parameter and of each signal. When several `<environment>` elements are declared, the scope is resolved within the environment referenced by the `environment` attribute of the target.

How the model hierarchy is addressed depends on the model format.

- In the *Modelica* model format, the scope is fully specified by the format's own syntax. Hierarchical internal models and variables are accessed using the `.` character, at any depth of the hierarchy. Examples are `testbench.plant.motor.mass` and `testbench.plant.k[2]`.
- In other model formats, access to the hierarchy is not guaranteed by the format's own syntax. For this reason, a character to access a deeper hierarchical level must be defined. This is done with `scopeSeparator`.

In particular, `scopeSeparator` specifies the character used to access the hierarchical levels of the model in the `scope` attributes of the targets defined in `<parameters>` and `<signals>`, for the model formats that do not provide their own hierarchical syntax. For *Modelica* targets, the scope keeps using the format's own `.` character and `scopeSeparator` does not apply.

As a side note, the `.` character is not the right choice for every model format. For example, the *SSP* model format may contain variable names with dots. For this reason, the user needs to choose an alternative `scopeSeparator`, like `:`. Using the latter, a variable `myVariable` of a component `myComponent` can be accessed as `myComponent:myVariable`. No default `scopeSeparator` is defined; it is suggested to choose a character that cannot appear in the format's variable names, like `:`. In particular, when *Modelica* environments are declared, `.` must not be chosen as `scopeSeparator`, since it conflicts with the *Modelica* scope syntax described above and would make scopes ambiguous.

#### 3.7.2 `<methodSeparator>` - optional

The `methodSeparator` declares the character used to separate framework and method in `method` and `type` values. No default is defined; a suggested choice is `.`. An example is `uqlab.uq_createModel`.

### 3.8 `<parameters>`

`<parameters>` is an element which lists all parameters to be tuned.

There are three kinds of parameters overriding the model's default values.

- **`<constant name>`** is a fixed parameter.
- **`<marginal name>`** is a random parameter associated with a distribution.
- **`<derived name>`** is a parameter computed from other parameters through its `expression`.

In addition, **`<copula>`** blocks may appear inside `<parameters>`. They group instructions that declare the dependence among marginal parameters.

Every parameter has a unique `name` and one or more `<target scope="..."/>`.

- `name` is the identity of the input for every consumer. It becomes the column or dataset name in results and the variable name in analysis libraries, so it must be unique across all parameters and signals. No two parameters may share a target.
- `<target environment="..." scope="..."/>` elements define the locations of the values to override. The syntax of `scope` is described in the related Section.
  - A parameter with several targets applies the same value to several places.
  - Every target must exist in the model and be settable.
  - The `environment` attribute names the environment the target refers to, and precedes `scope`. When `<simulation>` declares a single `<environment>`, it is optional and defaults to it; when several environments are declared, every target must specify one.

#### 3.8.1 `<constant>`

`<constant name="...">` is a fixed parameter overriding the model's default value(s) with the one given by its `<value>` child element.

An example of a `<constant>` parameter is presented below.

```xml
<constant name="w_fixed">
  <value>250</value>
  <target scope="SpringMass.w"/>
</constant>
```

#### 3.8.2 `<marginal>`

`<marginal name="...">` is a random variable parameter with a `<distribution>`, sampled at each run, that overrides the model's default value/values.

A `<marginal>` parameter may additionally contain a `<design>` element with per-parameter overrides of the experiment-level `<design>` settings. Only the per-parameter settings `parameterSamples` and `boundary` can be overridden, as reported in the example below.

```xml
<marginal name="damping">
  <distribution type="normal">
    <mean>0.5</mean>
    <sigma>0.05</sigma>
    <truncation>
      <sigma>3</sigma>
    </truncation>
  </distribution>
  <design>
    <parameterSamples>3</parameterSamples>
    <boundary>yes</boundary>
  </design>
  <target scope="SpringMass.d"/>
</marginal>
```

##### 3.8.2.1 `<distribution>`

`<distribution>` is an element which defines a distribution with its own parameters. The distribution family is selected by the `type` attribute.

`type` is either a generic name from the tables below, or namespaced `framework<sep>type` with the `methodSeparator` character declared in `<syntax>`. Each parameter element (`mean`, `sigma`, `min`, ...) from the vocabulary is equivalent to an `option` with the same name, and `<distribution>` also accepts recursive `option*` children under the rules given for `<design>`. The `categorical` distribution is parameterized by the two options `outcomes` and `probabilities`, two comma-separated arrays paired by position; the `<moments>` element is equivalent to an `option` named `moments` whose `value` is the comma-separated array of moments. An example is reported here.

```xml
<distribution type="Custom"> 
  <!-- Inherit "uqlab.Custom", since uqlab was chosen as frameworks -->
  <option name="data">
      <option name="x" value="0, 1, 2"/>
      <option name="F" value="0, 0.5, 1"/>
  </option>
</distribution>
```

The tables in the following Sections report examples of the generic vocabulary.

###### 3.8.2.1.1 Continuous `<distribution>`

The following table lists the supported continuous distributions with their parameters.

| `type`        | Parameters                    | Moments |
| ------------- | ----------------------------- | ------- |
| `uniform`     | `min`, `max`                  | 2       |
| `normal`      | `mean`, `sigma`               | 2       |
| `lognormal`   | `mu`, `sigma`                 | 2       |
| `exponential` | `lambda`                      | 1       |
| `gamma`       | `a`, `b`                      | 2       |
| `weibull`     | `lambda`, `k`                 | 2       |
| `gumbel`      | `mu`, `sigma`                 | 2       |
| `gumbel_min`  | `mu`, `sigma`                 | 2       |
| `frechet`     | `alpha`, `s`, `m`             | 3       |
| `triangular`  | `min`, `mode`, `max`          | 3       |
| `beta`        | `min`, `max`, `alpha`, `beta` | 4       |

An example using a named continuous `<distribution>` is presented below.

```xml
<marginal name="cost">
    <distribution type="uniform">
        <min>1</min>
        <max>5</max>
    </distribution>
    <target scope="component.cost"/>
</marginal>
```

Instead of the default parameters, a distribution can also be specified by its moments, given by the `<moments>` element. Its content is an array of moment values in increasing order: the first value is the mean (first moment), the second is the variance (second central moment), and any further values are higher-order central moments. The default parameters are then derived from them. For example, `<moments>1, 0.1</moments>` specifies a mean of 1 and a variance of 0.1, while `<moments>1, 0.1, 0.02</moments>` also fixes the third central moment.

The `Moments` column of the tables reports the number of moments used to derive the default parameters of each distribution. Specifying more moments than reported, or moments that are mutually inconsistent (for example, a `bernoulli` whose variance differs from `p(1-p)`), over-determines the distribution: in this case the tool should warn the user. For `categorical`, `<moments>` is not supported.

```xml
<marginal name="damping">
    <distribution type="normal">
        <moments>0.5, 0.05</moments>
    </distribution>
    <target scope="SpringMass.d"/>
</marginal>
```

###### 3.8.2.1.2 Discrete `<distribution>`

The following table lists the supported discrete distributions with their parameters.

| `type` | Parameters | Moments |
| ------ | ----------- | ------- |
| `bernoulli` | `p` | 1 |
| `binomial` | `n`, `p` | 2 |
| `poisson` | `lambda` | 1 |
| `geometric` | `p` | 1 |
| `categorical` | `outcomes`, `probabilities` | not supported |

An example using a named discrete `<distribution>` is presented below.

```xml
<marginal name="defects">
  <distribution type="poisson">
    <lambda>2.5</lambda>
  </distribution>
  <target scope="qc.ndefects"/>
</marginal>
```

As for continuous distributions, a discrete distribution can also be specified by its moments, using the same `<moments>` array element. The default parameters are then derived from the number of moments reported in the table. Specifying more moments than needed, or moments that are mutually inconsistent, over-determines the distribution: the tool should warn the user. For `categorical`, `<moments>` is not supported and the outcomes must be declared explicitly.

A discrete distribution can also be defined as `categorical`. The outcomes and their probabilities are declared through the options `outcomes` and `probabilities`, two comma-separated arrays paired by position: the first entry of `probabilities` is the probability of the first entry of `outcomes`, and so on. The two arrays must have the same number of entries; if they do not, the tool should warn the user. Two equivalent examples are reported below.

```xml
<marginal name="gear">
  <distribution type="categorical">
    <outcomes>1, 2, 3</outcomes>
    <probabilities>0.2, 0.5, 0.3</probabilities>
  </distribution>
  <target scope="gearbox.ratio"/>
</marginal>
```

```xml
<marginal name="gear">
  <distribution type="categorical">
    <option name="outcomes" value="1, 2, 3"/>
    <option name="probabilities" value="0.2, 0.5, 0.3"/>
  </distribution>
  <target scope="gearbox.ratio"/>
</marginal>
```

##### 3.8.2.2 `<copula>`

`<copula>` is a grouping instruction that expresses the dependence (correlation) between marginal parameters. It does not apply only with designs whose samples are random draws from the joint distribution, such as `random`, `lhs` or `sobol`. With deterministic designs such as `grid`, `corners` or `file`, the samples are not random draws and the declared dependence cannot be realized. A tool should warn the user when a `<copula>` block appears together with such a design. One `<copula>` element has the following fixed two-part structure.

- `<marginals>` that lists all the parameters to be coupled by the copula.
- `<distribution>` that collects all the information regarding the correlation.

An example of `<copula>` element definition is presented below.

```xml
<copula>
  <marginals>
    <marginal name="R1"/>
    <marginal name="R2"/>
  </marginals>
  <distribution type="normal">
    <rho name1="R1" name2="R2" value="0.7"/>
  </distribution>
</copula>
```

###### 3.8.2.2.1 `<marginals>`

Each entry inside `<marginals>` is a `<marginal>` element that can be defined in one of the following ways.

- As a reference, with an empty `<marginal>` element that refers to a top-level declaration made earlier in `<parameters>`.
- As a definition, with a fully specified `<marginal>` element containing its `<distribution>` and `<target>`, exactly as it would appear at top level.

Examples of these two alternative definitions are reported below.

```xml
<marginal name="R1">
    <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
    </distribution>
    <target scope="motor.R"/>
</marginal>
<marginal name="R2">
    <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
    </distribution>
    <target scope="generator.R"/>
</marginal>
<copula>
  <marginals>
    <marginal name="R1"/>
    <marginal name="R2"/>
  </marginals>
  <distribution type="normal">
    <rho name1="R1" name2="R2" value="0.7"/>
  </distribution>
</copula>
```

```xml
<copula>
  <marginals>
    <marginal name="R1">
        <distribution type="normal">
            <mean>10</mean>
            <sigma>1</sigma>
        </distribution>
        <target scope="motor.R"/>
    </marginal>
    <marginal name="R2">
        <distribution type="normal">
            <mean>20</mean>
            <sigma>2</sigma>
        </distribution>
        <target scope="generator.R"/>
    </marginal>
  </marginals>
  <distribution type="normal">
    <rho name1="R1" name2="R2" value="0.7"/>
  </distribution>
</copula>
```

###### 3.8.2.2.2 The correlation `<distribution>`

The table below reports the vocabulary of correlation distributions with their parameters, also declared within the vocabulary.

| `type`    | Parameters                                               |
| --------- | -------------------------------------------------------- |
| `normal`  | `rho` (with attributes `name1`, `name2`, `value`)        |
| `t`       | `rho` (with attributes `name1`, `name2`, `value`), `dof` |
| `clayton` | `theta`                                                  |
| `frank`   | `theta`                                                  |
| `gumbel`  | `theta`                                                  |

The correlation parameters from vocabulary are each equivalent to an `option` child with the same `name` as attribute.

Examples of correlation `<distribution>` declarations are presented below.

```xml
<distribution type="normal">
  <rho name1="R1" name2="R2" value="0.7"/>
  <rho name1="R1" name2="R3" value="0.4"/>
</distribution>

<!-- Equivalent to ... -->

<distribution type="normal">
  <option name="rho">
    <option name1="R1" name2="R2" value="0.7"/>
    <option name1="R1" name2="R3" value="0.4"/>
  </option>
</distribution>

<!-- Equivalent to ... -->

<distribution type="normal">
  <option name="rho">
    <option name1="R1" name2="R2" value="0.7"/>
  </option>
  <option name="rho">
    <option name1="R1" name2="R3" value="0.4"/>
  </option>
</distribution>
```

```xml
<distribution type="t">
  <rho name1="R1" name2="R2" value="0.7"/>
  <dof>5</dof>
</distribution>
```

```xml
<distribution type="clayton">
  <theta>2</theta>
</distribution>
```

Custom copulas can also be defined e.g., the ones not present in the vocabulary of this specification or in the vocabulary of the Uncertainty Quantification (UQ) framework. An useful case is the one of vine copulas such as *C-Vine*, *D-Vine* and *R-Vine*. An example is reported below.

```xml
<copula>
  <marginals>
    <marginal name="R1"/>
    <marginal name="R2"/>
    <marginal name="R3"/>
  </marginals>
  <distribution type="cvine">
    <tree>
      <pair>
        <marginal name="R1"/>
        <marginal name="R2"/>
        <distribution type="clayton">
          <theta>0.8</theta>
        </distribution>
      </pair>
      <pair>
        <marginal name="R1"/>
        <marginal name="R3"/>
        <distribution type="gumbel">
          <theta>1.2</theta>
          <rotation>90</rotation>
        </distribution>
      </pair>
    </tree>
    <tree>
      <pair>
        <marginal name="R2"/>
        <marginal name="R3"/>
        <distribution type="normal">
          <rho name1="R2" name2="R3" value="0.3"/>
        </distribution>
      </pair>
    </tree>
  </distribution>
</copula>
```

#### 3.8.3 `<derived>`

`<derived name="...">` is a derived parameter with an `<expression>` referencing, in braces, the name of any `<constant>`, `<marginal>` or `<derived>` parameter.

An example of a `<derived>` definition is presented below.

```xml
<marginal name="T_c">
  <distribution type="normal">
    <mean>200</mean>
    <sigma>5</sigma>
  </distribution>
  <target scope="controller.Tref"/>
</marginal>

<derived name="T_k">
  <expression>{T_c} + 273.15</expression>
  <target scope="plant.TrefK"/>
</derived>
```

### 3.9 `<signals>`

`<signals>` is an element which lists all quantities to be recorded. Each quantity becomes a column, or a dataset, in the results, under the `name` of its `<signal>`.

Every signal has a unique `name` and exactly one `<target>`. `name` is the identity of the quantity for every consumer: it becomes the column or dataset name in the results and the variable name in analysis libraries, so it must be unique across all parameters and signals.

The `environment` attribute of the target names the environment the target refers to, and precedes the remaining attributes of the target. When `<simulation>` declares a single `<environment>`, it is optional and defaults to it; when several environments are declared, every target must specify one.

A target takes one of two mutually exclusive forms, and exactly one of them must be present: a `scope` target, which addresses a named variable of the model, or a `method` target, which names an operation of the runner that produces the quantity.

The `<recording>` element applies to all the cases.

A parameter recorded as a signal is legal but constant.

#### 3.9.1 `scope` targets

In a `scope` target, `scope` is the full address of the variable inside the model, with the syntax described in Section 3.7.1. This is the natural choice for signal-based simulators, such as *Modelica* or *FMI* models, where every quantity of interest carries a name that the runner can read at each step.

To conclude this Section, we present the following example of `<signals>` with `scope` targets.

```xml
<signals>
  <signal name="position">
    <target scope="SpringMass.x"/>
  </signal>
  <signal name="velocity">
    <target scope="SpringMass.v"/>
  </signal>
</signals>
```

#### 3.9.2 `method` targets

In a `method` target, the quantity of interest is not addressable by a name. This is the normal situation for field solvers, such as FEM or FVM environments, where results live on a mesh. Recording the temperature over a line, the mass flow across a section, or the von Mises stress over a body requires stating the field, the geometry on which the field is sampled, the discretization of that geometry, and possibly a reduction to a single value. These operations belong to the runner's interface, so a scope alone cannot express them.

`method` selects an operation exposed by the `<runner>` of the referenced `<environment>`. A tool should warn the user when the referenced environment declares no runner able to serve the requested method.

The arguments of the invocation are declared as recursive with `<option name="...">` and `<option name="..." value="...">` children of `<target>`. No native spelling is defined for them.

To conclude this Section, we present the following examples of `method` targets.

```xml
<signal name="T_centerline">
  <target environment="thermal" method="sampleLine">
    <option name="field" value="temperature"/>
    <option name="from" value="0,0.5,0"/>
    <option name="to" value="1,0.5,0"/>
    <option name="points" value="20"/>
    <option name="interpolation" value="linear"/>
  </target>
</signal>
```

```xml
<signal name="sigma_vm_max">
  <target environment="structural" method="reduce">
    <option name="field" value="vonMises"/>
    <option name="region" value="body"/>
    <option name="operator" value="max"/>
  </target>
</signal>
```

### 3.10 Additional features

#### 3.10.1 `<truncation>` of `<distribution>`

A special child element of `<distribution>` is `<truncation>`. It limits the selected distribution to a closed interval, which may be bounded on one side only. `<truncation>` is allowed on any distribution, bounded or not.

- For **continuous** distributions, `lower`/`upper` define the truncation interval \([x_{min}, x_{max}]\). As an alternative, `probability` and `sigma` can be used for symmetric distributions to indicate a truncation symmetric around the distribution mean \(\mu\).
  - `probability` is the probability mass retained by the truncation, a value between 0 and 1. For example, `0.997` retains the central 99.7% of a `normal` distribution, which is approximately the interval \(\mu \pm 3\sigma\).
  - `sigma` is a positive value \(n\) giving the half-width of the interval in units of the standard deviation \(\sigma\) of the distribution, so that the interval is \([\mu - n\sigma, \mu + n\sigma]\).
- For **discrete** distributions, `lower`/`upper` select the allowed outcomes. Outcomes outside the bounds are dropped and the remaining probabilities are renormalized.

For a truncated continuous distribution with cumulative function \(F\) and truncation interval \([x_{min}, x_{max}]\), a value \(u\) drawn from the uniform distribution on \([0,1]\) is mapped as

$$
x = {F}^{-1}\left[ {F}(x_{min}) + u \cdot \left( {F}(x_{max}) - {F}(x_{min}) \right) \right].
$$

This is also valid for distributions with closed and bounded support, where \([x_{min}, x_{max}]\) is the support itself.

We list several examples of how `<truncation>` is declared.

```xml
<truncation>
    <lower>85</lower>
    <upper>120</upper>
</truncation>
```

```xml
<truncation>
    <lower>85</lower>
</truncation>
```

```xml
<truncation>
    <sigma>3</sigma>
</truncation>
```

```xml
<truncation>
    <probability>0.997</probability>
</truncation>
```

Note that this can be declared by using `option`, as already explained.

## 4. Examples

In this Section, we present some examples of files written with the specified standard.

### 4.1 Minimal example with *FMI 2.0* format and *FMPy* runner

```xml
<experiment schemaVersion="0.1.4" name="VanDerPol">
  <simulation>
    <environment>
      <format name="fmi" version="2.0"/>
      <model path="./models/VanDerPol.fmu"/>
      <runner name="FMPy">
        <setting name="start_time" value="0"/>
        <setting name="stop_time" value="20"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol">
    <samples>1024</samples>
  </design>
  <parameters>
    <marginal name="mu">
      <distribution type="normal">
        <mean>1</mean>
        <sigma>0.1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="mu"/>
    </marginal>
  </parameters>
  <signals>
    <signal name="x0">
      <target scope="x0"/>
    </signal>
  </signals>
</experiment>
```

### 4.2 Example with *Modelica* format and *OMPython* runner

```xml
<experiment schemaVersion="0.1.4" name="SpringMass">
  <simulation>
    <environment>
      <format name="modelica"/>
      <model path="./models/SpringMass.mo">
        <name>SpringMass</name>
      </model>
      <resource type="package" path="./packages/mechanics/package.mo"/>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="10"/>
        <setting name="tolerance" value="1e-06"/>
        <setting name="stepSize" value="0.02"/>
        <setting name="solver" value="dassl"/>
      </runner>
    </environment>
  </simulation>
  <design method="halton">
    <samples>50</samples>
  </design>
  <recording>
    <start>2</start>
    <interval>0.02</interval>
  </recording>
  <execution>
    <timeout>600</timeout>
  </execution>
  <parameters>
    <marginal name="mass">
      <distribution type="uniform">
        <min>8</min>
        <max>12</max>
      </distribution>
      <target scope="SpringMass.m"/>
    </marginal>
    <marginal name="damping">
      <distribution type="normal">
        <mean>0.5</mean>
        <sigma>0.05</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="SpringMass.d"/>
    </marginal>
    <marginal name="stiff">
      <distribution type="normal">
        <mean>100</mean>
        <sigma>5</sigma>
        <truncation>
          <lower>85</lower>
          <upper>120</upper>
        </truncation>
      </distribution>
      <target scope="SpringMass.k"/>
    </marginal>
    <constant name="w_fixed">
      <value>250</value>
      <target scope="SpringMass.w"/>
    </constant>
  </parameters>
  <signals>
    <signal name="position">
      <target scope="SpringMass.x"/>
    </signal>
    <signal name="velocity">
      <target scope="SpringMass.v"/>
    </signal>
  </signals>
</experiment>
```

### 4.3 Example with *SSP* format and *OMSimulator* runner

```xml
<experiment schemaVersion="0.1.4" name="engine">
  <simulation>
    <environment>
      <format name="ssp" version="2.0"/>
      <model path="./models/engine.ssp"/>
      <resource type="ssv" path="./nominalParameters.ssv"/>
      <runner name="OMSimulator">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="10"/>
        <setting name="stepSize" value="0.001"/>
      </runner>
    </environment>
  </simulation>
  <design method="file">
    <samples>8</samples>
    <path>./designs/unit8.csv</path>
  </design>
  <recording>
    <interval>0.02</interval>
  </recording>
  <syntax>
    <scopeSeparator>:</scopeSeparator>
  </syntax>
  <parameters>
    <marginal name="mu">
      <distribution type="normal">
        <mean>1.2</mean>
        <sigma>0.1</sigma>
        <truncation>
          <probability>0.997</probability>
        </truncation>
      </distribution>
      <target scope="oscillator:mu"/>
      <target scope="sub.osc2:mu"/>
    </marginal>
    <marginal name="restitution">
      <distribution type="normal">
        <mean>0.8</mean>
        <sigma>0.05</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="ball:e"/>
    </marginal>
    <marginal name="gravity">
      <distribution type="uniform">
        <min>-10.3005</min>
        <max>-9.3195</max>
      </distribution>
      <target scope="ball:g"/>
    </marginal>
  </parameters>
  <signals>
    <signal name="height">
      <target scope="ball:h"/>
    </signal>
    <signal name="oscillator_x0">
      <target scope="oscillator:x0"/>
    </signal>
  </signals>
</experiment>
```

### 4.4 Example with copula parameters and a derived parameter

```xml
<experiment schemaVersion="0.1.4" name="Drive">
  <simulation>
    <environment>
      <format name="modelica"/>
      <model path="./models/Drive.mo">
        <name>Drive</name>
      </model>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="5"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol">
    <samples>512</samples>
    <seed>42</seed>
  </design>
  <parameters>
    <marginal name="R1">
      <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="Drive.motor.R"/>
    </marginal>
    <marginal name="R2">
      <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="Drive.generator.R"/>
    </marginal>
    <copula>
      <marginals>
        <marginal name="R1"/>
        <marginal name="R2"/>
      </marginals>
      <distribution type="normal">
        <rho name1="R1" name2="R2" value="0.7"/>
      </distribution>
    </copula>
    <derived name="R_total">
      <expression>{R1} + {R2}</expression>
      <target scope="Drive.Rtot"/>
    </derived>
  </parameters>
  <signals>
    <signal name="speed">
      <target scope="Drive.w"/>
    </signal>
  </signals>
</experiment>
```

### 4.5 Example with a co-simulation and provenance metadata

```xml
<experiment schemaVersion="0.1.4" name="DriveCS">
  <provenance>
    <author>giampa95</author>
    <date>2026-12-08</date>
    <tool name="file-configurator" version="0.3.0"/>
    <comment>Co-simulation of the drive with its controller.</comment>
  </provenance>
  <simulation>
    <environment name="plant">
      <format name="modelica"/>
      <model path="./models/Drive.mo">
        <name>Drive</name>
      </model>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="5"/>
      </runner>
    </environment>
    <environment name="controller">
      <format name="fmi" version="2.0"/>
      <model path="./fmus/DriveController.fmu"/>
      <runner name="FMPy">
        <setting name="start_time" value="0"/>
        <setting name="stop_time" value="5"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol">
    <samples>512</samples>
    <seed>42</seed>
  </design>
  <parameters>
    <marginal name="R1">
      <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target environment="plant" scope="Drive.motor.R"/>
    </marginal>
    <marginal name="R2">
      <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target environment="plant" scope="Drive.generator.R"/>
    </marginal>
    <constant name="Kp">
      <value>2.5</value>
      <target environment="controller" scope="kp"/>
    </constant>
    <derived name="R_total">
      <expression>{R1} + {R2}</expression>
      <target environment="plant" scope="Drive.Rtot"/>
    </derived>
  </parameters>
  <signals>
    <signal name="speed">
      <target environment="plant" scope="Drive.w"/>
    </signal>
  </signals>
</experiment>
```

## 5. Limitations and further development

- The use of `option` and `setting` is already clear, but it must be better defined.
- Future versions need to be better aligned with leading general-purpose Uncertainty Quantification (UQ) frameworks. Main frameworks to support are UQLab, OpenTURNS, UQpy, Sandia Dakota, PyTUQ, SALib, Chaospy, PyMC.
- Future versions need to be better aligned with leading general-purpose co-simulation frameworks. Main frameworks to support are preCICE, OpenPALM.
- Array elements are not yet specified for general model formats. Note that in *Modelica* arrays are addressed as scalars with their own syntax, e.g., as `k[2]`.
- Generic runners, such as `python`, `c` / `c++` and `rust`, are not yet specified. They may need to specify names of at least three (3) methods: *initialize*, *step*, *terminate*.
- Vocabulary of distributions, their parameters and their use need to be better specified.
- Adoption of datatypes declarations adoption needs to be discussed.

- Discuss the adoption of "nominal" `design` i.e., a single simulation with nominal values. A good name can be `nominal`. The nominal values can be specified via `nominal` children of `distribution`, or by taking the mean of the specified `distribution`.

- Discuss the adoption of `design` for optimization. In this case, the user needs to declare
  - `parameters` to optimize with their `support`,
  - eventually `constraint` on `parameters`,
  - values to minimize.

- Adoption of generic results recording and processing needs to be better discussed.
  - This would be well described in a Section containing general processed results, but also the contents of the current `signals` Section. This new Section can be named `processing` or `recording` - if the other Section `recording` is renamed.
  - The user may need to extract values for each run. To make an example, for a given signal, the user may need to compute its average, peak-to-peak value, maximum and minimum values, value at given abscissa, values at given ordinate, settling (time) for a given band, rise (time) from value to value. For these values, the user may need to specify abscissa band - commonly time, but can be extended. Other processing values may need to be added. Generic processing values may need to be added via external methods e.g., *python* calls.
  - The user may need to extract values that involes computation of results of all the runs.
  - Note that processing can involve several nested computations.

- Adoption of external data import for internal processing needs to be discussed. Import of external data can be usefull when doing *HiL to SiL* tests.
- Discuss if `method` and `scope` attributes should be distinct for `signal`. Discuss also how `method` should be used if the Section for generic results recording and processing is implemented.
- Some of the current recorded values are fields, not signals. Need to discuss a more appropriate name instead of `signal`.

- Review SED-ML format to include additional features. Note that our format is more focused on simulations and sampling methods of Uncertainty Quantification (UQ).
- Clarify whether the specification should provide alternatives with other mark-up languages e.g., YAML, JSON.
