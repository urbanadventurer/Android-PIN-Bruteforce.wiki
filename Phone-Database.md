Welcome to the Android-PIN-Bruteforce wiki!


## List of supported phones


| Make          | Model       | Release year  | Android Version   | Tested by    | Config options          | Max Incorrect PINs tested |
| --------------|-------------|---------------|-------------------|--------------|-------------------------|-------------------------- |
| Samsung       | S5          | 2014          | 6.0.1             | @urbanadventurer         | config.samsung          | 1500                      |
| Samsung       | J7          | 2015          | 6.01              | @v1adf       |                         |                           |
| Samsung       | A5          | 2014          | 7.0               | @v1adf       |                         |                           |
| LG            | Nexus 5     | 2013          | 6.0.1             | @v1adf       |                         |                           |
| Motorola      | G4 Plus     | 2016          | 7.0               | @urbanadventurer        | config.motorola-moto-g4 | 1001                       |


## List of unsupported phones

| Make         | Model       | Release year  | Android Version   | Tested by      | Config options          |
|--------------|-------------|---------------|-------------------|----------------|-------------------------|
| HTC          | One M8      | 2014          | 5.01              | @v1adf         |                         |
| LG           | K20         | 2019          | 9.0               | @v1adf         |                         |
| LG           | Q6          | 2017          | 8.01              | @v1adf         |                         |
| Motorola     | E6          | 2019          | 9.0               | @v1adf         |                         |
| Motorola     | G5 Plus     | 2017          | 7.0               | @odorisiogallo |                         |
| Samsung      | A50         | 2019          | 10.0              | @v1adf         |                         |
| Samsung      | S7          | 2016          | 8.01              | @v1adf         |                         |
| Samsung      | S7 Edge     | 2016          | 6.0.1             | @v1adf         |                         |
| Samsung      | S8          | 2017          | 9.0               | @v1adf         |                         |

## Comments about specific phones

Motorola E6

1 second cooldown, 1 attack every 60 after 40 incorrect



## Motorola Sequence

I do not have a Motorola G5 Plus to test with, so I cannot confirm that this is correct.

@odorisiogallo shared a number sequence of the cooldown timing in issue #9. The lockscreen delays appear to follow the exponential pattern, 15 x 2<sup>n</sup>, where n denotes the nth term in the series. 

The following Ruby script generates the series of delays up to 25 terms.
```
irb(main):001:0> (1..25).map { |n|  15*2**n  }
=> [30, 60, 120, 240, 480, 960, 1920, 3840, 7680, 15360, 30720, 61440, 122880, 245760, 491520, 983040, 1966080, 3932160, 7864320, 15728640, 31457280, 62914560, 125829120, 251658240, 503316480]
irb(main):002:0>
```

The following script translates these delay times from seconds into days, hours, minutes, and seconds.

```
# from https://gist.github.com/shunchu/3175001
def formatted_duration(total_seconds)
    days = total_seconds / (60 * 60 * 24)
    hours = total_seconds / (60 * 60)
    hours -= (24 * days) if days >= 1
    minutes = (total_seconds / 60) % 60
    seconds = total_seconds % 60

    "#{days}d #{hours}h #{minutes}min #{seconds}s"
end

irb(main):014:0> (1..25).each { |x|  seconds = 15*2**x + 5;  puts "#{x}\t#{seconds}\t\t#{formatted_duration(seconds)}" }
1	35		0d 0h 0min 35s
2	65		0d 0h 1min 5s
3	125		0d 0h 2min 5s
4	245		0d 0h 4min 5s
5	485		0d 0h 8min 5s
6	965		0d 0h 16min 5s
7	1925		0d 0h 32min 5s
8	3845		0d 1h 4min 5s
9	7685		0d 2h 8min 5s
10	15365		0d 4h 16min 5s
11	30725		0d 8h 32min 5s
12	61445		0d 17h 4min 5s
13	122885		1d 10h 8min 5s
14	245765		2d 20h 16min 5s
15	491525		5d 16h 32min 5s
16	983045		11d 9h 4min 5s
17	1966085		22d 18h 8min 5s
18	3932165		45d 12h 16min 5s
19	7864325		91d 0h 32min 5s
20	15728645		182d 1h 4min 5s
21	31457285		364d 2h 8min 5s
22	62914565		728d 4h 16min 5s
23	125829125		1456d 8h 32min 5s
24	251658245		2912d 17h 4min 5s
25	503316485		5825d 10h 8min 5s
```
