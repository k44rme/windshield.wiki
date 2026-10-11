# Getting started

## Download

### Compile from source

First of all, clone repository:

```bash
git clone https://github.com/k44rme/windshield
```

Then, go the project path:

```bash
cd windshield
```
> [!warning]
> Before run next command, make sure, that you have C/C++ compilers in your computer. And install cmake in your computer

Now, compile it:

```bash
cmake -S . -B build
```

And build:

```bash
cmake --build build
```

And check, that windshield have built successfully:

```bash
./build/windshield version
```

## Initializing

For the correct work, windshield needed to be initialed. So, initialize it using:

```bash
windshield init
```
This command will create a windshield.txt file in your current directory.
