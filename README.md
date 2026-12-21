# GPUAlert Enterprise

GPUAlert monitors NVIDIA and AMD GPUs on Linux x86_64, including hosts with both vendors. It tracks GPU utilization, VRAM, temperature, power and hardware health. Process information helps identify which workloads are using the GPU.

[Download the Linux trial](https://github.com/mattlin1-code/GPUAlert/releases/download/v2.2.0/GPUAlert_Enterprise_2.2.0_Linux_x86_64.zip) · [Product guide](https://www.smartbooth.com/gpualert.htm) · [Licensing](https://www.smartbooth.com/gpualert_lic_purchase.htm)

## Quick start

Install curl and unzip. NVIDIA monitoring requires the NVIDIA driver and nvidia-smi. AMD monitoring uses the amdgpu driver and sysfs.

~~~sh
unzip GPUAlert_Enterprise_2.2.0_Linux_x86_64.zip -d gpualert-2.2.0
cd gpualert-2.2.0
chmod +x gpualert
~~~

Open GPUAlert_ReadMe.htm for configuration details. Set thresholds in gpualert_setup.txt and configure your alert channels in gpualert_notify.txt. Keep your credentials private.

~~~sh
./gpualert -check
~~~

After the check reports **Result: OK**, run ./gpualert in the foreground to observe a monitoring cycle. Use ./gpualert -start for background monitoring, ./gpualert -status to check its state and ./gpualert -stop to stop it.

## Trial and licensing

The trial sends the first notification for each incident. Recovery re-arms the alert. Test notifications have a separate daily allowance. This repository distributes the proprietary Smartbooth binary package.

## SHA256 for v2.2.0

~~~text
784D6CC775599668FF536F88A861A13F6BA5F3664161D827BB35D990C9E5A847  GPUAlert_Enterprise_2.2.0_Linux_x86_64.zip
~~~