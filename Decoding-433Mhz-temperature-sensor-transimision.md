Welcome to the 433temp wiki!

Overall picture of Logic Analyzer with digital signal(top from sensor transmitter data pin) and over the air signal(lower from 433Mhz receiver data pin):
![](logic_analyzer.png)

Long sync signal at the end of transmission!

A short pulse has a lenght of ~2ms and a long pulse ~4ms:
![](pulse_width.png)

It's not Manchester coding, but something along the lines of: a bit consists of a high and a low. The low can be one pulse(2ms) or two pulses(4ms) in length. For simplicity we choose:
* one high + one short = 0b0 
* one high + one long = 0b1

A sequence is about 46bits long and is repeated 3 times before the sync.

Using the analysis.py tool from the repo on the CSV dump from the logic analyzer(temp_23_6.csv) the sequence decodes as follows:

    0010111111000010001001000001111100100111011010
    001011111 1000010 001001000 0011 1110 0100 111011010
    PPPPPPPPP CCCCCCC PPPPPPPPP TTTT TTTT TTTT SSSSSSSSS

After a longer look they seem to mean:
* PPPPPPPPP - some preamble, same code all the time
* CCCCCCC - channel(?) changes every time the sensor is powered off/on
* TTTT TTTT TTTT - temperature encoded in binary in form: LSB...MSB
  * value 0 = -40.0oC
  * value above 0b001001111100 =  636( 636 - 400(from above) = 236 = 23.6oC)
* SSSSSSSSS - a checksum - no idea about it
