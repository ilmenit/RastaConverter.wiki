* [What the converter does?][#what_does]
* [Why the converter works so slowly?][#why_slow]

## What the converter does?
<a name="wiki-what_does">
h2(#faq-1). #1) Cufón only works in IE 8, Firefox 3.5 and Safari 3.2+. Why?

The converter tries to solve some complex optimization problem: to write a [Kernel Program](http://www.atariarchives.org/dere/chapt05.php#H5_7) that executed by [6502 CPU] (http://en.wikipedia.org/wiki/MOS_Technology_6502) and [ANTIC] http://en.wikipedia.org/wiki/ANTIC will show the best picture possible on [8bit Atari computer](http://en.wikipedia.org/wiki/Atari_8-bit_family).

(#wiki-why_slow)
## Why the converter works so slowly?

Well... It does not work slowly. It works fast considering problem complexity. Straight brute-force algorithm to find optimal solution would require to test about [805^4080](http://www.atariage.com/forums/topic/156160-quantizator/page__st__575#entry2548993) combinations. 
The code is already quite optimized. The current version works ~1000 times faster than the first version.

## But why the converter works so slow, if it works so fast?

Because the problem is not trivial. All proposed and tested simple ideas (like assign the most common colors to playfield colors and the rest to the sprites) cause very bad results comparing to what can be achieved. Those simple ideas are already implemented in the converter as initialization and optimization heuristics.

To understand the problem complexity you need to understand how the 8Bit Atari works, how it creates the screen, how many cycles are used by 6502, how many color and general purpose registers are available, how the sprites priority works, how the sprites multiplication works, how many color cycles steals ANTIC etc.

The problem is probably as hard as some [NP-complete]( http://en.wikipedia.org/wiki/NP-complete) problems and the size of the problem is big.

## Why the converter generates different output each time?

The algorithm used [Late Acceptance Hill Climbing](http://www.cs.nott.ac.uk/~yxb/LAHC/) is not deterministic and does not guarantee to find the optimal solution. Therefore it is better to run it a few times and to choose the output you like best. Why it is not deterministic? Because the [search space]( http://en.wikipedia.org/wiki/Candidate_solution) is huge and in most of the cases it is not possible to tell in reasonable time what is the best solution. Therefore algorithm is able to search only through some part of the search space and each time you run the algorithm it search different area.

## Why the converter is not able to convert even simple pictures from other 8 bit computers?

All 8 bit platforms had different architectures and different graphics capabilities. What is easy to show on one computer can be not possible to show on the Atari.

## But the picture I have can be converted 1 to 1!

Are you really, really sure that this is possible? Even simple pictures can have color settings in lines that are not possible to be displayed on the Atari.

## But the picture I have is low-color and trivial. The converted should give results in seconds!

Low amount of colors does not mean that it is trivial to set them. The CPU and ANTIC timing is complex and there is only a few registers the can be used. Are you really, really sure that it is possible? If yes, then I have a bad news: RastaConverter works in a non-deterministic way that was explained before. It is not created to [brute-force](http://en.wikipedia.org/wiki/Brute-force_search) simple pictures, because they rarely happen in reality. There is however a special case of pictures with less than 5 colors handled and the output should be given instantly.

## Why don't you use some other algorithm like [genetic algorithm](http://en.wikipedia.org/wiki/Genetic_algorithm)?

I've tested some other optimization techniques (Tabu Search, Genetic Algorithm, Beam Search) and the Late Acceptance Hill Climbing outperformed others.

## Can you write a version that will use multiple threads, CUDA, open-CL, OpenMP, LibGlass, Cloud computing etc.?

Yes, I can, but I have probably more interesting things to do ;-)
The project is open source, so feel free to contribute.

## What are the -src , -dst and output pictures?

* The –src picture is the input picture resized to 160*height pixels using the chosen resize filter (/filter parameter).
* The –dst picture is the picture in Atari palette with dithering applied. This is the goal for the optimization process and this goal in most of the cases can never be reached! If I it would be known what is the best possible output then the whole optimization would not be needed.
* The output picture is the picture telling how the screen will look like when executed on the 8bit Atari.

## If the best solution can’t ever be reached then how long should I wait?

As long as you want :-) I usually stop the convertion when I don’t see any visible improvements for a longer time. Sometimes it takes 2 million iterations, sometimes even 500 million – depending on a picture.

## Why some blue colors get violet during conversion?

This is because of the default [color distance](http://en.wikipedia.org/wiki/Color_difference) metric CIEDE2000. It is chosen to be default, because Atari palette does not have linear spread over color space and with other distance metrics (YUV or Euclidian) too many pictures get converted to gray.
If your picture gets violet instead of blue then use a different color distance for the preprocess f.e. /predistance=yuv

Look how the colors get converted to Atari palette with different color distance metrics:


## Why the knoll dithering is so slow?

It is slow, because the algorithm is slow. It gets much slower with CIEDE2000 distance metric, which is [complex to calculate]( http://en.wikipedia.org/wiki/Color_difference#CIEDE2000).

## Why to use more solutions with /s parameter? How many should I use?

With /s=1 (default) the algorithm used is [Hill Climbing]( http://en.wikipedia.org/wiki/Hill_climbing), which provides result fast, but the result is usually far from optimal. With /s greater than 1 the Late Acceptance Hill Climbing is used which is less prone to stuck in [local maximum]( http://en.wikipedia.org/wiki/Maxima_and_minima). Basically the more solutions you will use, the better possible output you can reach:

Reasonable value for /s is 1000 to 10000.


