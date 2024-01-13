The project is composed by two main pieces:
- Folder init
- Code Generator

# Folder init
Creates new folder from template

## build executable
```shell
make
```

## initialize new folder
```shell
./pbtools_lkm init new_folder_name
```



# Code Generator
Generates `.c` and `.h` file from `.proto` specification

## Requirements
- python3
- pip3

## Setup environment
```shell
python3 -m venv ../..
env PYTHONPATH=../.. \
   pip3 install textparser
```

## Usage
```shell
env PYTHONPATH=../../.. \
   python3 -m pbtools generate_c_source path/to/file.proto
```