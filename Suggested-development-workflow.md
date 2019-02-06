## 1. Fork your own copy of [MIVisionX](http://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX) to your account

Public can access your repository from `http://github.com/USER/MIVisionX` where `USER` is your GitHub username.

See [GitHub help](https://help.github.com/articles/fork-a-repo/) for more details.

## 2. Setup your development environment

### 2.1 Install dependencies
Use Install instructions from the [MIVisionX](https://gpuopen-professionalcompute-libraries.github.io/MIVisionX/#prerequisites)

### 2.2 Setup local copy of your personal repository

    % cd ~/work
    % git clone --recursive http://github.com/USER/MIVisionX
    % cd MIVisionX
    % git branch -m master-personal
    % git remote add amd http://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX
    % git fetch --all
    % git checkout -b master --track amd/master
    % git checkout -b develop --track amd/develop
    % git pull
    % git submodule init
    % git submodule update

### 2.3 Make sure you can build

    % cd ~/work
    % mkdir build
    % cd build
    % cmake -DCMAKE_BUILD_TYPE=Release ../MIVisionX
    % make
    % ls -l bin
    ... all the binaries will be in ~/work/build/bin folder ...

## 3. Start the development work

### 3.1 Sync personal repository and create a new branch before making any local changes

    % cd ~/work/MIVisionX
    % git checkout develop
    % git pull
    % git submodule update
    % git checkout -b your-name-initials/new-branch-name

Pick a meaningful name for the new branch, for example, _user/test_examples_

### 3.2 Make source code changes, build, and unit test

    % cd ~/work/MIVisionX
    % ... edit source files ...

Now, just build and unit test

    % cd ~/work/build
    % make
    % ... unit test using binaries in ~/work/build/bin folder ...

### 3.3 Review your source code changes before commit

    % cd ~/work/MIVisionX
    % git status
    ... review changes and make sure that only files that you intended to change are listed ...
    % git diff
    ... review every change to source code files ...
    % git add list-of-file(s)
    % git status
    ... review changes again and make sure that only files that you intended to change are listed ...
    % git commit -m "describe your changes"
    % git push
    ... this will push local commits into your personal repository on github ...

### 3.4 Create a pull request to [GPUOpen-ProfessionalCompute-Libraries/MIVisionX](http://github.com/GPUOpen-ProfessionalCompute-Libraries/MIVisionX)
 * select _base fork_ as **GPUOpen-ProfessionalCompute-Libraries/MIVisionX**
 * select _base branch_ as **develop**
 * select _head fork_ as **USER/MIVisionX**
 * select _compare branch_ as **your-name-initials/new-branch-name**
 * type in the title and comment
 * scroll down and review all code change once more
 * scroll up and click _Create pull request_ button to submit the pull request

See [GitHub help](https://help.github.com/articles/about-pull-requests/) for more details.