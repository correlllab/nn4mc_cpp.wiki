*Good online tutorial found here:* https://expobrain.net/2011/01/23/swig-tutorial-for-mac-os-x/


##### Do I need to have figured out `nn4mc`'s full installation before this? 
Not necessarily

### Installing SWIG:

##### Ubuntu:
```$ sudo apt-get install -y swig```

##### Mac OSX:
```$ brew install swig```

Also make sure you have hdf5 installed in your Mac, you can get it through:

```
$ conda install -c anaconda hdf5 
```

## Step 1: Acquire the testing branch called `testing_templates`:

You can use your favorite method, but if you have to Google it just do this:

```
$ git fetch origin
```
Then set a local branch to track the remote testing branch.
```
$ git branch --track [testing_templates] origin/testing_templates
$ git checkout testing_templates
```

Now you are in the testing branch. Within this branch go to the `testing_output_files/src` folder. Whenever a new code is generated (I set out the generated codes to do to the `testing_output_files/` folder), you can import the headers that you want to read into Python this way:

activations.i:
```
%module activations
%{
#include "../code_test/activations.h"
%}
```
Go to `testing_output_files/src` and run:

#### For Ubuntu:
```
$ swig -python activations.i
$ g++ -fPIC -c activations_wrap.c -I/usr/include/python3.5
$ ld -shared *.o activations_wrap.o  -o _activations.so 
```

#### For Apple computers:
```
$ swig -c++ -python activations.i
$ g++ -O2 -fPIC -c activations.cxx
$ g++ -O2 -fPIC -c activations_wrap.cxx -I/usr/include/python3.7
$ g++ -lpython -dynamiclib activations.o -o _activations.so
```

If you get an error that says that `Python.h` wasn't found, that means that the include path in the second command is wrong or doesn't lead to the right folders. To find where python is installed in you Mac type:

```
$ find / -name 'Python.h'
```

Then substitute the path after the `-I` part of the command for the path that you found using `find`.

If you get an error saying `ld: symbol(s) not found for architecture x86_64`, then substitute the last command for:

```
clang $(python3-config --ldflags) -dynamiclib activations_wrap.o activations.o -o _activations.so
```
