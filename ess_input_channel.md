# OpenESS Input Channel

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

```
* ess_error_t connect(ess_output_channel* channel) ;
***
* virtual unsigned int read(int32_t* buffer, unsigned int offset, unsigned int size) ;
***
```
is the channel connected
return true when the channel connected
```
* bool is_connected();
***
```

```
* std::string to_string();
***

