Welcome to the 433temp wiki!

Overall picture of Logic Analyzer with digital signal(top from sensor transmitter data pin) and over the air signal(lower from 433Mhz receiver data pin):
![](logic_analyzer.png)

Long sync signal at the end of transmission!

A short pulse has a lenght of ~2ms and a long pulse ~4ms:
![](pulse_width.png)

It's not Manchester coding, but something along the lines of: a bit consists of a high and a low. The low can be one pulse(2ms) or two pulses(4ms) in length. For simplicity we choose:
* one high + one short = 0b0 
* one high + one long = 0b1

A sequence is about 46bits long and is repeated 3 times before the sync