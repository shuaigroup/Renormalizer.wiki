# Table of contents
- [Overview](#overview)
- [CPU-only version installation](#cpu-only-version-installation)
  * [Python environment](#python-environment)
    + [Install Anaconda](#install-anaconda)
      - [Download](#download)
      - [Installation](#installation)
      - [Verification](#verification)
      - [Why would I need Anaconda? I already have Python](#why-would-i-need-anaconda--i-already-have-python)
    + [Create an environment](#create-an-environment)
  * [Download ephMPS and run tests](#download-ephmps-and-run-tests)
    + [Download ephMPS](#download-ephmps)
    + [Install Python packages](#install-python-packages)
    + [Run tests](#run-tests)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Overview
ephMPS runs on both CPU and GPU. It is recommended to install CPU-only version first, then GPU support. The CPU-only version runs on Windows/MacOS/Linux, whereas the GPU support is only tested on Linux. As operations on MacOS are similar to those on Linux, from now on we'll only talk about Windows and Linux.

# CPU-only version installation

## Python environment
There are various ways to prepare a Python environment for ephMPS. Here we recommend using Anaconda (both 2 or 3 are ok) as a package and environment manager.
### Install Anaconda
You can skip this step if you already have access to Anaconda. For Linux users, don't worry if you don't have the root privilege -- installing Anaconda doesn't require root.
#### Download
For students in Tsinghua, Anaconda can be downloaded from *[tuna](https://tuna.tsinghua.edu.cn/)* free of network charge. You can simply think of *tuna* as a cloud disk inside Tsinghua. **[Download](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/)**.
There are lots of links in the download page, just choose a correct version for your system and use a relative newer version (at the bottom).

#### Installation
For Linux users, use `bash` to run the installation script.

For students outside Tsinghua, download Anaconda [here](https://www.anaconda.com/
#### Verification
After you have installed Anaconda, test your installation using `conda` command (For windows users, please use a command line interface).
#### Why would I need Anaconda? I already have Python
Anaconda manages *environments*. If you use Python frequently enough, one day you'll face problems similar to this: project A runs on Python 3.5 but not Python 3.6, project B runs only on Python3.6, how could I develop project A and project B on the same machine? Anaconda can help you solve these problems with ease.

If you find the installation of Anaconda annoying and you already have a Python3.6, in theory, you can skip the installation and use your Python directly.

Anaconda has also lots of other cool features, you'll learn more while you're using it.
### Create an environment
For students inside Tsinghua, *tuna* can be used to speed up preparing the environment by providing maximum download speed (and again saves network charge). See [this page](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/) for the official document. In short, use the following command:
```
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --set show_channel_urls yes
```
Then create a Python environment. Two things must be taken into consideration while creating a Python environment:
* Python version. **Python version higher than Python 3.5 is required for ephMPS**. We recommend using Python 3.6 as it is more stable than Python 3.7.
* Name of the environment. Choose anything you like. We recommend using `ephMPS` as it as the name of the project.
With Python version and name of the environment determined, create the environment using the following command
```
conda create -n ephMPS python=3.6 -y
```
This might take 1 to 20 minutes depending on network situations. After the process finished, you'll have a Python environment named `ephMPS` managed by Anaconda.

To use this environment:
* For Linux users, use `source activate ephMPS`
* For Windows users, use `activate ephMPS`

You may notice that the name of your environment is added to you command line interface. 

To verify the environment is activated, use `Python --version` to ensure that you're using Python 3.6. For Linux users, you can also use `which python` to see where your Python program locates. It should locates under a directory like `~/anaconda/envs/ephMPS/bin/` (Note the environment name `ephMPS` in the path).

## Download ephMPS and run tests
### Download ephMPS
* If you wish to develop ephMPS, `Git` is a necessary tool. Learning `Git` is beyond the scope of this guide. We assume you already know basic knowledge of `Git` and how to download ephMPS using `Git`. After cloned the project, please switch to `wtli-develop` branch which is the currently active brach:
    ```
    git checkout wtli-develop
    ```
* If you simply wish to try out ephMPS, you can [download](https://github.com/jjren/ephMPS/archive/wtli-develop.zip) the source files directly.
### Install Python packages
ephMPS relies on lots of other Python packages to run. We recommend using `pip` to install these packages. Again, for students in Tsinghua, *tuna* makes life easier. According to the [official document](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/), we only need to do:
```
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```
To install the required packages:
1. Enter the `ephMPS` directory. You should be able to find a `requirements.txt` file.
2. Double check again you're using the correct Python environment
3. install dependencies with:
    ```
    pip install -r requirements.txt
    ```
### Run tests
To run tests, simply use the `pytest` command (which is installed in the previous step):
```
pytest
```
The tests should run for 10-20 minutes depending on the performance of your platform. Have a break. If the session starts, though not over yet, usually there's no problem.

If the test passes, congrats! You now have ephMPS running.