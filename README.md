<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo-light.png" alt="BeamVec" width="330">
  </picture>
</h1>

I do steel takeoffs in Bluebeam Revu. Most of the time goes into tracing. Click one end of the beam, click the other end, type W16X26, type the connections, go to the next one. A few hundred beams later you start on the next floor.

I'm writing a program that does the tracing. You give it the PDF and it looks for the framing plans, draws the beams and columns as Revu length measurements and fills in size, length and end connections, in the columns you already use. After that you go through it in Revu and fix what it got wrong.

It relies on home-brewed rules and some machine learning to find the steel.

![A made-up roof plan. The blue lines and red squares are what BeamVec drew.](takeoff.svg)

It isn't perfect, and how well it does depends on the project. On clean CAD plans it finds about 9 beams out of 10. On scans and crowded renovation plans it finds fewer, and you'll have more to check. It also draws some lines that aren't beams. It doesn't do joists yet.

If a floor is split over several sheets it can put them together first, so a beam on the match line isn't counted twice.

It runs on your own PC and your plans stay there. I wouldn't upload mine to somebody's server either. One thing you should know, though: the free version will send me small crops of the spots it had trouble with, about an inch of paper each, because that's how I make it better. The paid version lets you turn that off.

## Where it is now

There's nothing to download yet. I'm testing it on Windows with Revu. It will also run on Linux.

There will be a free version with a weekly limit, and a paid one without the limit.

If you want to hear when it's out, leave your email on [beamvec.com](https://beamvec.com). If you do takeoffs and something about this sounds wrong to you, open an issue. I'd like to know before I build the wrong thing.

The code is not open source. If you make estimating or detailing software and want to build this into it, write to me: contact@beamvec.com
