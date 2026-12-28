# Run a model on the NAO

There are several ways to run a neural network on the NAO. This page describes how to build each of them.

!!! warning "Only for the NAO"
    We don't use TensorFlow on the Booster K1.

| Way | Good to know |
| --- | --- |
| [TensorFlow with Python](#tensorflow-with-python) | The easiest, because it works like in training |
| [TensorFlow Lite, C API](#tensorflow-lite-with-the-c-api-v2150) | Only one library to copy |
| [TensorFlow Lite, C++](#tensorflow-lite-with-c-v2150) | About 20 libraries to copy |
| [TensorFlow Lite Micro](#tensorflow-lite-micro) | The model becomes part of the program |
| [CompiledNN](#compilednn) | A library from B-Human |

!!! gap "Missing content"
    - Which of these we use now, and why
    - Speed of each way on the NAO
    - How to run a model on the K1

## TensorFlow with Python

Run the model with Python, just like in training. TensorFlow has to be compiled for the NAO first.

??? example "Compile TensorFlow for the NAO"
      Since newer tensorflow versions can't run out of the box on the Nao you have to compile it yourself. The guide is adapted from 
      [the official docs](https://www.tensorflow.org/install/source). For faster compilation you can compile it on 
      another machine with the same architecture and extension set. It's important that the machine does not have AVX enabled.

         export PATH="$HOME/bin:$PATH"
         wget https://github.com/bazelbuild/bazelisk/releases/download/v1.11.0/bazelisk-linux-amd64
         mv bazelisk-linux-amd64 $HOME/bin/bazel
         chmod +x $HOME/bin/bazel
         
         git clone https://github.com/tensorflow/tensorflow.git tensorflow_src
         cd tensorflow_src
         git checkout v2.6.3
         ./configure 
         
         bazel build --local_ram_resources=512 --local_cpu_resources=*.05 --config=opt //tensorflow/tools/pip_package:build_pip_package
         ./bazel-bin/tensorflow/tools/pip_package/build_pip_package ~/

      Install pip package with:

         TMPDIR=/home/nao/projects/cachedir pip install --cache-dir=/home/nao/projects/cachedir --build /home/nao/projects/cachedir tensorflow-2.8.0-cp36-cp36m-linux_x86_64.whl

      Set these folders as shown. Otherwise `/tmp` can run out of space.

      If the build fails for no clear reason, run `bazel clean --expunge` and start again with `./configure`.

!!! gap "Missing content"
    Link to example code and to the compiled package

## TensorFlow Lite with C++, up to v2.6.3

You need a NAO V6 with [our Ubuntu image](../setup/robot_setup.md#nao-v6).

**1. Build the library on the robot:**

```bash
git clone https://github.com/tensorflow/tensorflow.git tensorflow_src
cd tensorflow_src
git checkout 2.6.3
./tensorflow/lite/tools/make/download.sh
./tensorflow/lite/tools/make/build_lib.sh
```

!!! note
    We chose version 2.6.3 because it can be built with simple makefiles. Newer versions also build on the NAO, but using them led to
    compiler and linker errors unless we used CMake and the folder structure of the examples.

**2. Write a `main.cpp` that runs the model.** This one is based on the [label image example](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/lite/examples/label_image/label_image.cc)
from TensorFlow.

??? example "main.cpp without quantization"

        #include <cstdio>
        #include <iostream>
        
        #include "tensorflow/lite/interpreter.h"
        #include "tensorflow/lite/kernels/register.h"
        #include "tensorflow/lite/model.h"

        int main(int argc, char* argv[]) {
        
          // Load model
          std::unique_ptr<tflite::FlatBufferModel> model =
              tflite::FlatBufferModel::BuildFromFile("dummy_model2.tflite");

          tflite::ops::builtin::BuiltinOpResolver resolver;
          tflite::InterpreterBuilder builder(*model, resolver);
          std::unique_ptr<tflite::Interpreter> interpreter;
          builder(&interpreter);

          // Allocate tensor buffers.
          interpreter->AllocateTensors()

          // get the input dimensions we need for the loaded model
          TfLiteIntArray* dims = interpreter->tensor(interpreter->inputs()[0])->dims;
          int image_height =  dims->data[1];
          int image_width = dims->data[2];
          int image_channels = dims->data[3];
          std::cout << "wanted_height: " << image_height << std::endl;
          std::cout << "wanted_width: " << image_width << std::endl;
          std::cout << "wanted_channels: " << image_channels << std::endl;
          
          // set all the pixel values of the input tensor to 1.0
          int number_of_pixels = image_height * image_width * image_channels;
          // TODO maybe use typed_input_tensor instead of typed_tensor
          float* input = interpreter->typed_tensor<float>(0);
          for (int i = 0; i < number_of_pixels; i++) {
            input[i] = float(1.0);
          }
          
          // resize the input tensor to the required shape
          std::vector<int> sizes = {1, 16, 16, 1};
          interpreter->ResizeInputTensor(interpreter->inputs()[0], sizes);
        
          // Run inference
          interpreter->Invoke()
        
          float* output = interpreter->typed_output_tensor<float>(0);
          std::cout << output[0] << std::endl;
          std::cout << output[1] << std::endl;
          std::cout << output[2] << std::endl;
          std::cout << output[3] << std::endl
 
          return 0;
        }

## TensorFlow Lite with C++, v2.15.0

Build it on the robot:

```bash
wget https://github.com/tensorflow/tensorflow/archive/refs/tags/v2.15.0.zip
unzip v2.15.0.zip
mkdir tf_build && cd tf_build

sudo apt update
sudo apt install cmake git

cmake -DCMAKE_BUILD_TYPE=RELEASE -DTFLITE_ENABLE_MMAP=ON -DTFLITE_ENABLE_XNNPACK=OFF -DSYSTEM_FARMHASH=OFF -DTFLITE_ENABLE_GPU=OFF -DTFLITE_ENABLE_NNAPI=OFF -DTFLITE_ENABLE_RUY=OFF -DBUILD_SHARED_LIBS=ON -DCMAKE_C_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_CXX_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_BUILD_RPATH="/home/nao/lib;." ../tensorflow-2.15.0/tensorflow/lite
cmake --build . -j3
``` 


Copy these files to `toolchain_nao_ubuntu/extern/lib` in the toolchain repositories:

```txt
libabsl_strings.so               libabsl_strings_internal.so         libabsl_base.so                  libabsl_symbolize.so            libpthreadpool.so
libabsl_city.so                  libabsl_synchronization.so          libabsl_debugging_internal.so    libabsl_time.so                 libabsl_demangle_internal.so
libabsl_time_zone.so             libabsl_hash.so                     libabsl_int128.so                libtensorflow-lite.so         libabsl_low_level_hash.so        
libabsl_malloc_internal.so       libcpuinfo.so                       libabsl_raw_hash_set.so          libabsl_raw_logging_internal.so  libfarmhash.so                       
libabsl_spinlock_wait.so         libfft2d_fftsg.so                   libabsl_stacktrace.so            libfft2d_fftsg2d.so          
```

Collect the header files:

```bash
rsync -am --include='*.h' -f 'hide,! */' ../tensorflow-2.15.0/tensorflow/lite/ <my output path>/tensorflow/lite/
```
Commit them to the toolchain repositories in `toolchain_nao_ubuntu/extern/include`.

## TensorFlow Lite with the C API, v2.15.0

Build it on the robot:

```bash
wget https://github.com/tensorflow/tensorflow/archive/refs/tags/v2.15.0.zip
unzip v2.15.0.zip
mkdir tf_build && cd tf_build

sudo apt update
sudo apt install cmake git

cmake -DCMAKE_BUILD_TYPE=RELEASE -DTFLITE_ENABLE_MMAP=ON -DTFLITE_ENABLE_XNNPACK=OFF -DSYSTEM_FARMHASH=OFF -DTFLITE_ENABLE_GPU=OFF -DTFLITE_ENABLE_NNAPI=OFF -DTFLITE_ENABLE_RUY=OFF -DBUILD_SHARED_LIBS=ON -DCMAKE_C_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_CXX_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_BUILD_RPATH="/home/nao/lib;." ../tensorflow-2.15.0/tensorflow/lite/c
cmake --build . -j 2
```

Copy these files to `toolchain_nao_ubuntu/extern/lib` in the toolchain repositories:

```txt
libtensorflowlite_c.so
```
It already contains everything else it needs, so you don't have to copy other libraries.

??? example "Compile it like HTWK"
      HTWK keeps the optional parts and uses XNNPACK. To do the same, use this command:

      ```bash
      cmake -DCMAKE_C_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_CXX_FLAGS="-ffast-math -funsafe-math-optimizations -march=silvermont -mtune=silvermont" -DCMAKE_BUILD_RPATH="/home/nao/lib;." ../tensorflow-2.15.0/tensorflow/lite/c
      ```

      Source: [README of HTWK](https://github.com/NaoHTWK/HTWKVision/blob/master/tflite/README). We haven't compared the speed yet.


## TensorFlow Lite Micro

Last tested with TensorFlow v2.6.3.

Install Python and Pillow on the NAO:

```bash
# this is needed during tflm compilation
apt install python3 python3-pip python-is-python3
python -m pip install pillow
```
Compile the library:

```bash
git clone https://github.com/tensorflow/tflite-micro.git tflm_src
cd tflm_src
make -f tensorflow/lite/micro/tools/make/Makefile microlite
```
The result is `tflm_src/tensorflow/lite/micro/tools/make/gen/linux_x86_64_default/lib/libtensorflow-microlite.a`.

### Create a tflite file

!!! gap "Missing content"
    How to export a model, and which options to use

### Turn the model into code

```bash
xxd -i cool_model.tflite > my_model.cc
```
The option `-i` writes the model as a C array:

```cpp
unsigned char cool_model_tflite[] = {
  0x18, 0x00, 0x00, 0x00, 0x54, 0x46, 0x4c, 0x33, 0x00, 0x00, 0x0e, 0x00,
  // <Lines omitted>
};
unsigned int cool_model_tflite_len = 18200;
```
### Run the model

The [hello world example](https://github.com/tensorflow/tflite-micro/blob/main/tensorflow/lite/micro/examples/hello_world/hello_world_test.cc) of TensorFlow Lite Micro is a good start.

??? example "main.cpp without quantization"

            #include <math.h>
            #include <iostream>
            #include "tensorflow/lite/micro/all_ops_resolver.h"
            #include "my_model.cc"
            #include "tensorflow/lite/micro/micro_error_reporter.h"
            #include "tensorflow/lite/micro/micro_interpreter.h"
            #include "tensorflow/lite/micro/testing/micro_test.h"
            #include "tensorflow/lite/schema/schema_generated.h"

            int main(){
                   // Set up logging
                   tflite::MicroErrorReporter micro_error_reporter;
                   const tflite::Model* model = ::tflite::GetModel(cool_model_tflite);
            
                   // This pulls in all the operation implementations we need
                   tflite::AllOpsResolver resolver;
                   constexpr int kTensorArenaSize = 7 * 1024;
                   uint8_t tensor_arena[kTensorArenaSize];
                   
                   // Build an interpreter to run the model with
                   tflite::MicroInterpreter interpreter(model, resolver, tensor_arena,
                                              kTensorArenaSize, &micro_error_reporter);
                                              
                   // Allocate memory from the tensor_arena for the model's tensors
                   interpreter.AllocateTensors();
                   // Obtain a pointer to the model's input tensor
                   TfLiteTensor* input = interpreter.input(0);
                   input->data.f[0] = float(2);
            
                   // Run the model and check that it succeeds
                   TfLiteStatus invoke_status = interpreter.Invoke();
                   
                   // Obtain a pointer to the output tensor and make sure it has the
                   // properties we expect. It should be the same as the input tensor.
                   TfLiteTensor* output = interpreter.output(0);
            
                   float output = output->data.f[0];
                   std::cout << output << std::endl;
            
                   return 0;
            }

!!! gap "Missing content"
    An example with quantization

Compile the example:

```bash
g++ main.cpp -std=c++11 \
-L<path to folder where libtensorflow-microlite.lib is> \
-I<path to tflm repo> \
-I<path to flatbuffers include folder> \
-ltensorflow-microlite \
-DTF_LITE_STATIC_MEMORY
```
Don't leave out `-DTF_LITE_STATIC_MEMORY`. Without it, the program behaves unpredictably.

## CompiledNN
CompiledNN is a library from B-Human. Compile it on the NAO:

```bash
git clone https://github.com/bhuman/CompiledNN.git
cd CompiledNN
mkdir build && cd build
cmake ..
make
make install
```
??? example "main.cpp"

            #include <CompiledNN/Model.h>
            #include <CompiledNN/CompiledNN.h>
            #include <iostream>
            #include <chrono>
            #include <random>
            using namespace NeuralNetwork;
            
            int main()
            {
              Model model;
              model.load("dummy_model2.h5");
              // Optionally, indicate which input tensors should be converted from unsigned chars to floats in the beginning.
              // model.setInputUInt8(0);
              CompiledNN nn;
              nn.compile(model);
              // ... fill nn.input(i) with data
            
              std::vector<NeuralNetwork::TensorXf> testInputs(model.getInputs().size());
            
              float minInput = -1.f, maxInput = 1.f;
              std::mt19937 generator;
              std::uniform_real_distribution<float> inputDistribution(minInput, maxInput);
            
              const std::vector<NeuralNetwork::TensorLocation>& inputs = model.getInputs();
              for(std::size_t i = 0; i < testInputs.size(); ++i)
              {
                testInputs[i].reshape(inputs[i].layer->nodes[inputs[i].nodeIndex].outputDimensions[inputs[i].tensorIndex]);
                float* p = testInputs[i].data();
            
                for(std::size_t n = testInputs[i].size(); n; --n)
                  *(p++) = inputDistribution(generator);
              }
              for(std::size_t i = 0; i < testInputs.size(); ++i)
                nn.input(i).copyFrom(testInputs[i]);
            
              auto invoke_start = std::chrono::high_resolution_clock::now();
              for (int i = 0; i < 1000; i += 1) {
                nn.apply();
              }
              auto invoke_end = std::chrono::high_resolution_clock::now();
              // ... obtain the results from nn.output(i)
            
              std::chrono::duration<double> invoke_latency = invoke_end - invoke_start;
              std::cout << "Duration: " << std::chrono::duration_cast<std::chrono::milliseconds>(invoke_latency).count() << "ms" << std::endl;
            
              std::cout << model.getInputs()[0].tensorIndex << std::endl;
            
              std::cout << nn.numOfInputs() << std::endl;
              std::cout << nn.numOfOutputs() << std::endl;
              std::cout << nn.output(0).size() << std::endl;
              std::cout << nn.output(0)[0] << std::endl;
              return 0;
            }

??? example "Compile it"

            g++ main.cpp -std=c++14 \
            -L/usr/lib/x86_64-linux-gnu/hdf5/serial \
            -lCompiledNN -lprotobuf -lhdf5 -lrt -O3
