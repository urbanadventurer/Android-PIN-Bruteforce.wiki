Welcome to the Android-PIN-Bruteforce wiki!


## List of supported phones


| Make          | Model       | Release year  | Android Version   | Tested with  | Config options          | Max Incorrect PINs tested |
| --------------|-------------|---------------|-------------------|--------------|-------------------------|-------------------------- |
| Samsung       | S5          | 2014          | 6.0.1             | v0.1         | config.samsung          | 1500                      |
|               |             |               |                   |              |                         |                           |
| Samsung       | S7 Edge     | 2016          | 6.0.1             | v0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |
| Samsung       | S8          | 2017          | 9.0               | V0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |
| Samsung       | S7          | 2016          | 8.01              | V0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |
| Samsung       | J7          | 2015          | 6.01              | V0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |
| Samsung       | A5          | 2014          | 7.0               | V0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |
| LG            | Nexus 5     | 2013          | 6.0.1             | v0.1         |                         |                           |
|               |             |               |                   |              |                         |                           |



## List of unsupported phones

| Make         | Model       | Release year  | Android Version   | Tested with  | Config options          |
|--------------|-------------|---------------|-------------------|--------------|-------------------------|
|              |             |               |                   |              |                         |
| HTC          | One M8      | 2014          | 5.01              | v0.1         |                         |
|              |             |               |                   |              |                         |
| LG           | K20         | 2019          | 9.0               | v0.1         |                         |
|              |             |               |                   |              |                         |
| LG           | Q6          | 2017          | 8.01              | V0.1         |                         |
|              |             |               |                   |              |                         |
| Motorola     | E6          | 2019          | 9.0               | v0.1         |                         |
|              |             |               |                   |              |                         |
| Motorola     | G5 Plus     | 2017          | 7.0               | v0.1         |                         |
|              |             |               |                   |              |                         |
| Samsung      | A50         | 2019          | 10.0              | V0.1         |                         |
|              |             |               |                   |              |                         | 


## Comments about specific phones

Motorola E6

1 sec CD, 1 att. every 60 after 40 incorrect



## Motorola Sequence

I've had a look at the numbers `35,65,125,245` and there appears to be a pattern of `15*2**n + 5` where n is the position in the series.

I can use ruby to output the next numbers in the series.
```
(1..25).map { |n|  15*2**n + 5 }
=> [35, 65, 125, 245, 485, 965, 1925, 3845, 7685, 15365, 30725, 61445, 122885, 245765, 491525, 983045, 1966085, 3932165, 7864325, 15728645, 31457285, 62914565, 125829125, 251658245, 503316485]
```

To see how long that is I used this script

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

(1..25).each { |x|  seconds = 15*2**x + 5;  puts "#{x}\t#{seconds}\t\t#{formatted_duration(seconds)}" }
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
