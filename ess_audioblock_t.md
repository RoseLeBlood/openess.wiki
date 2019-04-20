# OpenESS Audio block type
_source file: [ess.cpp](https://github.com/RoseLeBlood/openess/blob/master/include/ess.h)_

### typedef struct ess_audioblock { .... } ess_audioblock_t;

## member

```
internal using 
```
* uint8_t ref_count()

***

```
which block in the audio memory pool list
```
* uint16_t memory_pool_index;

***

```
the floated pcm audio data in this block
for ESS_DEFAULT_AUDIO_PACKET_SIZE see [config.h][config_h.md]
```
* float    data[ESS_DEFAULT_AUDIO_PACKET_SIZE];

***

```
the using audio format for this block
```
* ess_format_t format;
