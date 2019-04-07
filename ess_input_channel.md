# OpenESS Input Channel
_source file: [ess_input_channel.cpp](https://github.com/RoseLeBlood/openess/blob/master/include/ess_input_channel.h)_

### class ess_input_channel : public [ess_channel](ess_channel)

The basic channel type for the output module 
The input channel read from connected [ess_output_channel](ess_output_channel)

## public constructor

```
basic constructor 

set ess_channel type to ESS_CHANNEL_INPUT
```
* ess_input_channel();

***

```
name param [in] human readelble name for the channel

set ess_object name to name
set ess_channel type to ESS_CHANNEL_INPUT
```
* ess_input_channel(std::string name);

***
```
name param [in] human readelble name for the channel
channel param [in] which channel 

set ess_channel name to name
set ess_channel type to ESS_CHANNEL_INPUT
```
* ess_input_channel(std::string name, [ess_audio_channel_t](ess_audio_channel_t) channel );

***

## public functions
```
connect a output channel with this input channel

channel the channel to connect
return ESS_OK on no errors
return !ESS_OK a error
```
* [ess_error_t](ess_error_t) connect([ess_output_channel*](ess_output_channel) channel) ;
***
```
read from the the output channel

buffer param [out] the pointer to write the data to
offset param [in] the readed offset
size param [in] length of the buffer

return the readed size - error <0
```
* virtual unsigned int read(int32_t* buffer, unsigned int offset, unsigned int size) ;
***
```
is the channel connected
return true when the channel connected
```
* bool is_connected();
***
```
channel name and other informations to string
return the channel string
```
* std::string to_string();
***

## proctected member
```
the connected output channel 
when NULL the channel is not conected 
```
* [ess_output_channel*](ess_output_channel) m_pConChannel;
