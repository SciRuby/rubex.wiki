# Rubex mini proposal v0.2

This is a feature list for Rubex v0.2. Priority of the task is marked next to it.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Rubex mini proposal v0.2](#rubex-mini-proposal-v02)
    - [-](#-)
    - [GPU interfacing](#gpu-interfacing)
    - [Support :: operator for separating constants](#support--operator-for-separating-constants)
    - [Support require statements for Ruby code](#support-require-statements-for-ruby-code)
    - [Support writing as a ruby script and not enclosed inside methods only](#support-writing-as-a-ruby-script-and-not-enclosed-inside-methods-only)

<!-- markdown-toc end -->

### Ability to release the GIL

The GIL inhibits true multi-threading in Ruby. Rubex can be used as a medium for easily releasing the GIL and creating native threads.

The GIL releasing interface of Rubex will have two ways of interaction:
* Have a block named `no_gil` that will contain code that should be executed without the GIL.
* Have C functions that will be tagged with `no_gil` and will run like that when invoked.

The second approach is very simple since it mainly involves making some modifications to the C function 

### GPU interfacing

Allow rubex programs to interface with GPUs using native CUDA APIs. This is the first priority for release v0.2. All functionality required
for this should be implemented before this part is implemented.

Similar to native CUDA kernel support in Julia, we should have support in Ruby.

Since it is tough to augment the Ruby VM to support this, it can be done in an easier way using Rubex and RbCUDA. For example, a sample Rubex method that would compile to a native CUDA kernel can be defined
with cudadef and written like this:
``` ruby
require 'rbcuda_native'
require 'rbcuda'

include RbCUDA::Driver

cdef kernel_vadd(a, b, c)
    i = threadIdx().x
    c[i] = a[i] + b[i]
    return
end

# generate some data
len = 512
a = rand(len).to_i
b = rand(len).to_i

# allocate & upload to the GPU
d_a = GPU_Array.new(a)
d_b = GPU_Array.new(b)
d_c = GPU_Array.new(d_a)

# execute and fetch results. compile error is driver is not present.
kernel_vadd<<<cuda(1,len)>>>(d_a, d_b, d_c)
c = d_c.to_cpu_array
```

The v0.2 release will have things that are necessary for making GPU interfacing as streamlined as possible. Following are the language features that are required for this purpose:
* Support for require
* Support for constant scoping with ::
* Support for method calling-like syntax for Ruby constants.
* Ability to require other rubex files and 'loading' those functions into this file.
* Ability to call any function just like a simple script and not necessarily enclose inside functions.

### Support :: operator for separating constants

### Support require statements for Ruby code

Sample code:
``` ruby
require 'nokogiri'

def use_nokogiri
  n = Nokogiri::HTML(open("index.html"))
  puts(page.class)
end
```

### Support writing as a ruby script and not enclosed inside methods only


