# main
* creates a conf object
  * Requires all configuration options to be given on the command line
* calls paracrypt::exec(conf)

# Paracrypt.cpp
* exec 
  * Sets encryption key
  * Set IV
  * Selects cipher: we are only using aes_gcm_256
  * Sets key_bits
  * Set constantkey
  * Set OutofOrder
  * Set begin
  * Set end
* Call LAUNCH_SHARED_IO_CUDA_AES(paracrypt::CudaAES16B);

## See Launcher.cpp, does all of the work.