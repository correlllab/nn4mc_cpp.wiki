##### Do I need to have figured out `nn4mc`'s full installation before this? 
Not necessarily

### Installing SWIG:

##### Ubuntu:
```sudo apt-get install -y swig```

##### Mac OSX:
```brew install swig```

## Step 1: Acquire the testing branch called `testing_templates`:

You can use your favorite method, but if you have to Google it just do this:

```
git fetch origin
```
Then set a local branch to track the remote testing branch.
```
git branch --track [testing_templates] origin/testing_templates
git checkout testing_templates
```

Now you are in the testing branch. Within this branch go to the `testing_output_files/src` folder. Whenever a new code is generated (I set out the generated codes to do to the `testing_output_files/` folder), you can import the headers that you want to read into Python this way:

Go to `testing_output_files/src` and run:

```
```


