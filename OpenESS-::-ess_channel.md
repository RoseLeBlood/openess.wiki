# OpenESS Channel 

### class ess_channel : ess_object

all openess modules have n inputs channels or / and n outputs channels
You can connect a input channel with a output channel. 

## constructor

```
basic constructor with no parameters
```
* ess_channel();

***
```
name param [in] human readelble name for the channel
type param [in] type of the channel - input or output
```
* ess_channel(std::string name, ess_channel_t type);

***
```
 name param [in] human readelble name for the channel
 type param [in] type of the channel
 channel param [in] which channel 
```
* ess_channel(std::string name, ess_channel_t type, ess_audio_channel channel);

***
## public functions

```
get the using channel (id)
return the using channel
```
* ess_audio_channel get_channel();

***

```
get the type of the channel
return the type of the channel
```
* ess_channel_t get_type() { return m_eType; }

***






