

# Fudan数值模拟课程服务器上run WRF教程

作者的研究并不涉及WRF，只在本科学过WRF，对WRF的了解只有本科的3节课，研究生的2节课，只是本教程只是教大家在课程服务器上run通WRF，而不是run好，可能有诸多错误，也请大家指正。



## 1.前期准备工作

### 1.掌握一定的linux基础

请参考张鹏老师第一个课件的内容，和第二个课件16页以后的内容

### 2.配环境

```
vi ~/.bashrc
```

然后填入

```
# .bashrc



# Source global definitions

if [ -f /etc/bashrc ]; then

  . /etc/bashrc

fi



# Uncomment the following line if you don't like systemctl's auto-paging feature:

module load compiler/intel/2017.5.239

module load compiler/cmake/3.20.1

module load mathlib/lapack/intel/3.9.1

module load mathlib/jasper/intel/1.900.1

module load mathlib/hdf5/intel/1.12.0

module load mathlib/netcdf/intel/4.7.4

module load mpi/intelmpi/2017.4.239

module load apps/python/3.7.9

module load apps/ncl/gnu/6.6.2

# export SYSTEMD_PAGER=



# User specific aliases and functions
```



然后重启或者`source ~/.bashrc`



### 3.编译

已经有编译好的，所以直接copy到自己的目录下即可

`cp -r /public/home/wrf_share/Build_WRF/WPS ~`

`cp -r /public/home/wrf_share/Build_WRF/WRF ~`



## 2.运行WPS

```
cd ~/WPS
```



### 1.写namelist.wps

先清理一下

```
 rm FILE:* geo_em* GRIBFILE.* met_em.*
```

然后

```
vi namelist.wps
```

选区域可以用https://jiririchter.github.io/WRFDomainWizard/

每个变量的具体含义可以看我给的课件（南信大的），写完之后可以丢给AI让它看看有没有问题（但不要用AI写，特别是某些国产AI），写wps和wrf的namelist可以是转模式的核心，所以一定要写好。

```
geog_data_path = '/public/home/wrf_share/Build_WRF/WPS_GEOG/'
```

这一行一定不要改

### 2.geogrid.exe

```
./geogrid.exe
```

成功标志：生成geo_met文件。出现Successful completion of geogrid.

### 3.ungrib.exe

```
ln -s ungrib/Variable_Tables/Vtable.GFS Vtable
```

如果你用FNL的数据就用这个，如果用其他的,请将Vtable.GFS换成对应的文件

```
./link_grib.csh 数据文件
```

数据目录对应着数据文件，如果你用我下载的FNL的话

```
./link_grib.csh /public/home/student67/data/gdas*
```

成功后会生成若干GRIBFILE文件，然后

```
./ungrib.exe
```

成功标志：会生成若干FILE文件,出现Successful completion of ungrib.

### 4.metgrid.exe

```
./metgrid.exe
```

成功标志：会生成若干met_em文件,出现Successful completion of metgrid.

## 3.运行WRF

```
cd ~/WRF/run
```

清理一下

```
 rm met_em.* wrfbdy* wrfinput* wrfout* wrfrst*
```

把WPS生成met_em文件软链接过来

```
ln -sf ~/WPS/met_em.* .
```

### 1.写namelist.input

修改namelist.input 与namelist.wps一致。每个变量的具体含义可以看我给的课件（南信大的），写完之后可以丢给AI让它看看有没有问题。

请注意，原来的namelist.input，我强烈建议要删掉以下代码，不然很容易出bug（原理是run和end二选一即可）

```
 run_days                            = 1,
 run_hours                           = 12,
 run_minutes                         = 0,
 run_seconds                         = 0,
```

这行也建议删掉

```
physics_suite                       = 'CONUS'
```

### 2.real.exe和wrf.exe

后边就是运行real.exe和wrf.exe，与前边不同的是，这两个需要再计算节点运行，所以进行这一步之前，请首先学习张鹏老师第二个课件16页以后的内容。

sbatch 向SLURM提交批处理脚本
squeue 列出当前正在运行或在队列中的所有作业
scancel 取消提交的工作
sinfo 检查所有分区中节点的可用性
sacct 显示所有作业的数据

```
vi run.slurm
```

然后

```
#!/bin/bash -f
###SBATCH --mem=MaxMemPerNode
#SBATCH -e real.err        #File to use for standard error
#SBATCH -o real.out        #File to use for standard out.
#SBATCH -J real_test         # job name
#SBATCH -n 26
#SBATCH -N 1
#SBATCH -p normal          # queue (partition) -- normal, development, etc.
#SBATCH -t 72:00:00

###export I_MPI_PMI_LIBRARY=/opt/gridview/slurm/lib/libpmi.so
cd ~/WRF/run
mpirun -np 26 ./real.exe >real.log 
```

然后

```
sbatch run.slurm
```

成功标志：作业完成后，real.log最后出现real em: SUCCESS COMPLETE REAL EM INIT，生成初始条件wrfinput_d01和侧边界条件wrfbdy_d01

等待real.exe运行成功后运行wrf.exe

```
vi run.slurm
```

```
#!/bin/bash -f
###SBATCH --mem=MaxMemPerNode
#SBATCH -e wrf.err        #File to use for standard error
#SBATCH -o wrf.out        #File to use for standard out.
#SBATCH -J wrf_test         # job name
#SBATCH -n 26
#SBATCH -N 1
#SBATCH -p normal          # queue (partition) -- normal, development, etc.
#SBATCH -t 72:00:00

###export I_MPI_PMI_LIBRARY=/opt/gridview/slurm/lib/libpmi.so
cd ~/WRF/run
mpirun -np 26 ./wrf.exe >wrf.log

```

然后

```
sbatch run.slurm
```

成功标志：作业完成后，wrf.log最后出现wrf: SUCCESS COMPLETE WRF，生成wrfout和 wrfrst文件





## 4.debug

run的过程中不免出现问题，请将err文件中的内容和log文件中出现error的上下几行喂给AI（尽量是像样一些的AI），大概能找到问题和方案。





