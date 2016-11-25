# Downloading, compiling and/or installing required tools

- [Clustering](https://tools.bsc.es/downloads)
- [Folding](https://github.com/bsc-performance-tools/folding) (from the version 1.2.1)

# Downloading, compiling and installing RRI

Requires QT4 development package installed on your machine as well as R

    git clone --recursive https://github.com/bsc-performance-tools/rri

The recursive flag enables to automatically retrieve the [lpaggreg](https://github.com/dosimont/lpaggreg) github repository, which is a dependency. Later, it will be compiled automatically thanks to CMake external project management.

    cd rri
    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/directory ..
    make
    make install

You may need to manually set the QT directory, if it is not installed in a default directory. Use the following CMake variables:

    cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/directory -QT_QMAKE_EXECUTABLE=/path/to/qmake/directory ..

    

You may need to install required R packages. We propose an automatic way for doing that, but it requires the administrator rights:

    sudo make installR

If you prefer a manual installation, the list of required packages is provided by `rri/scripts/rri-install.R`

# Taking in hands RRI

## Applying folding on Nemo trace

First, I advise you to read the [folding guide](https://tools.bsc.es/sites/default/files/documentation/folding-1.0-user-guide.pdf) to understand the principle of this tool. Globally, RRI processes the folding output to generate several aggregated representations of the temporal behavior of each synthetic instances/cluster that have been detected through the clustering and the folding.

You will find an example trace in `rri/samples`

    cd ../samples

This trace is already clustered. Delete `nemo.exe.128tasks.chop1.clustered.folding`:

    rm -fr nemo.exe.128tasks.chop1.clustered.folding

Now, apply the folding on this trace:

    folding nemo.exe.128tasks.chop1.clustered.prv "Cluster ID"

This generates again `nemo.exe.128tasks.chop1.clustered.folding`, which contains the folded trace and many files. Those are the most important:

- gnuplot files `nemo.exe.128tasks.chop1.clustered.codeblocks.fused.any.any.any.[Cluster].Groupe_0.[counter].gnuplot` showing the temporal behavior of the corresponding _cluster_ as well as the performance _counter_ evolution.
- csv files: 
    - `*.dump.csv`: data about the samples (performance counter values, codelines, functions, callstack, etc.)
    - `*.groups.csv`: 
    - `*.interpolate.csv`: the performance counter curves interpolated using _Kriging_
    - `*.slope.csv`: the performance counter slopes from the interpolate curves
- `*.callerdata.regions`: information about the position of generated synthetic instances
- `*.[cluster].callerdata`: for each synthetic instance _cluster_, the data about the samples that have been gathered by the folding. It mainly consists in the MSA aligned callstack.
- `*.stats`: statistics about each synthetic instance _cluster_ (number of instances, duration, etc.)
- `nemo.exe.128tasks.chop1.clustered.codeblocks.fused.folded.prv` + `pcf` + `row`: folded paraver trace

## Applying RRI on folded trace

Before starting this section, I advise you to read the RRI paper.

    rri nemo.exe.128tasks.chop1.clustered.folding

RRI have several interesting options (options are shown using the command `rri -h`).

General options:
- -i <file>: enables to apply the process on a single callerdata file. The usage of this parameter is not recommended. See -r instead.
- -h : print help
- -o <directory>: enables to change the output directory name. RRI won't erase any existing directory having the same name.
- -r: apply rri on a single region. Can be used several times to involve several regions. Usefull to discard regions that are not a point of interest.

Aggregation options:
- -ts [integer]: when performing the aggregation, the time dimension is discretized. More their number increases, more the representation is fine grained, but it also increases the computation time (o2). 100 or 200 are good values.
- -th [float]: rri returns several representations with different aggregation strengths. `th` is comprised between
0 and 1. More it values decreases, more the number of retrieved aggregations increases, but at a higher computation time. 0.001 is a good value. This parameter generally does not need to be tuned.
- -mp [float]: one of RRI's representation is a timeline showing the main routines over time. These routines are the topmost level routines that have an execution time proportion on the corresponding temporal aggregate above `mp`.
Decreasing this value tends to select topmore level routines, while increasing it selects bottom level routines.
I advise a value between 0.6 and 0.9.

RRI generates a new directory (by default `nemo.exe.128tasks.chop1.clustered.folding.rri`).
Let's see what it contains:

    cd nemo.exe.128tasks.chop1.clustered.folding.rri
    ls

we distinguish some copies of the folding csv files. Also, a paraver trace `nemo.exe.128tasks.chop1.clustered.codeblocks.fused.folded.rri.prv` that contains the rri timeline. We'll see later how to analyze with Paraver. Finally, a `*.profiling.csv` which contains flat profile data.

For each synthetic instance, a subdirectory is generated: `Cluster_1`, `Cluster_2` and so on.
Let's move to Cluster 1:

    cd Cluster_1
    ls

There is 5 files containing data about the aggregations that are generated:
- `info.csv`: general information: aggregation score, interesting parameter 1, interesting parameter 2, best parameter, time slice number
- `qualities.csv`: data about the quality curves: parameter, complexity reduction, information loss
- `partitions.csv`: file related to the timeline representation: parameter, aggregate start timestamp, aggregate end timestamp, routine selected
- `routines.csv`: file related to the timeline representation: parameter, timestamp, codeline (position in the file)
- `detailed_partition.csv`: file related to the callstack representation: parameter, aggregate start timestamp, aggregate end timestamp, routine, proportion, callstack level (top is 0, bottom is n)

## Generating visualizations

Visualizations are generated using a R script.
Let's go back to the root directory

    cd ../..

Now apply the visualization rendering

    rri-visualize -t 4 nemo.exe.128tasks.chop1.clustered.folding.rri

Let's go back to CLuster_1 to see what has changed

    cd *rri/Cluster_1
    ls

Many `*.pdf` files have been generated.
We distinguish:

- `parts_[counter].pdf`: shows a timeline with the most relevant routines, the codeline executed, and a curve showing the performance counter behavior
- `parts_[counter]_callstack.pdf`: same principle, but the timeline is replaced by a representation of the callstack over time
- `qualities.pdf`: shows the information loss and complexity reduction curve depending on the value of the parameter p
- `qualities2.pdf`: shows the information loss vs the complexity reduction.

Some relics:
- `parts_best.pdf`: timeline only
- `parts_callstack*.pdf`: different version of the callstack
- some hidden files that correspond to performance counter curves and slopes

The aggregation strength chosen for these representations corresponds to the best parameter present in the `info.csv` file

### Question 1
> Focusing on `parts_[counter].pdf` and `parts_[counter]_callstack.pdf`, describe what happens in Cluster 1 (routines running, their behavior, their performance)

## Profiling

As wee have seen above, data for a flat profile have been generated by the rri tool.

    cd ..
    ls *profiling*

We can apply another rendering script to render a visualization.

    cd ..
    rri-profiling *.rri

Let's see what happens:

    cd *.rri
    ls

A directory `nemo.exe.128tasks.chop1.clustered.folding.rri.profiling` has been generated.
    
    cd *.profiling
    ls

It contains text files `[counter]` as well as pdf files `[counter].pdf`.
Text files are csv: function, counter, average counter value, total exclusive execution time, list of clusters involving this function. The pdf shows a flat profile showing the performance counter average value for each function, sorted by execution time duration. Clusters involving this function are shown to help the user to focus on the most interesting clusters.
    
## Analyze the RRI trace using Paraver

Go back to the RRI directory
   
    cd ..
    wxparaver nemo.exe.128tasks.chop1.clustered.codeblocks.fused.folded.rri.prv

File > Load Configuration > /path/to/install/directory/cfg/win-rri.cfg

You will see a Gantt Chart like, showing, for each synthetic instance, the timeline, similarly to what we generated with the R script. Each synthetic instance can be related to the Cluster ID using the `clusterID_window.cfg` configuration.
    