# OpenESS Output Channel
_source file: [ess_output_channel.h](https://github.com/RoseLeBlood/openess/blob/master/include/ess_output_channel.h)_

### class ess_output_channel : public [ess_channel](ess_channel)

The basic channel type for the input module

## public constructor
```
no parameter constructor

set ess_object name to "ess_output_channel"
set ess_channel type to ESS_CHANNEL_OUTPUT
```
* ess_output_channel();

***

```
name param [in] human readelble name for the channel

set ess_object name to name
set ess_channel type to ESS_CHANNEL_OUTPUT
```
* ess_output_channel(std::string name);

***

```
name param [in] human readelble name for the channel
channel param [in] which channel 

set ess_channel name to name
set ess_channel type to ESS_CHANNEL_OUTPUT
```
* ess_output_channel(std::string name, [ess_audio_channel](ess_audio_channel_t) channel );

## public functions
```
read from this channel

buffer param [out] the pointer to write the data to
offset param [in] the readed offset
size param [in] length of the buffer

return the readed size - error <0
```
* virtual unsigned int read(int32_t* buffer, unsigned int offset, unsigned int size)

***

```
get the buffer size 
```
* virtual unsigned int get_size()

***

```
get the buffer
```
* virtual int32_t* get_buffer() { return nullptr; }