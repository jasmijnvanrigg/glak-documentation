---
kernelspec:
  name: python3
  display_name: 'Python 3'
---
(quickstart)=
# Quickstart (wip)

(wip)
In the folder you'll find examples
copy your compiled glak into the example folder

Glak is paralellized on checking what element should break, you can indicate the number of threads by putting `OMP_NUM_THREADS=` in front of the command.

Navigate to the folder in the commandline and run
```
OMP_NUM_THREADS=1 ./glak
```

might need to run `sudo chmod ./glak` first, otherwise it won't run.