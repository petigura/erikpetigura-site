---
title: "Automated Doppler scheduling papers are out"
date: 2024-04-22
image: /assets/img/b572978b5dc9.gif
permalink: /post/automated-doppler-scheduling-papers-out
---

Happy to report that our group's first two papers on the automated scheduling of Doppler observations are out. Over a typical six-month observing semester, a dozen or so research groups (ours included) pool time to execute ~3000 Doppler observations at Keck Observatory. Today, we're mostly using the newly commissioned Keck Planet Finder, although the old workhorse HIRES is still used for some legacy projects. The different programs have a range of timing requirements dictated by the observability of targets, distance to the moon, orbital periods of suspected planets, and so on. This is a challenging problem since there are N! ~ 10^3500 possible orderings of these exposures. This problem is closely related to several well-known problems in computer science such as the ‘[set packing problem](https://en.wikipedia.org/wiki/Set_packing)’ and ‘[traveling salesman problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem).’

Former UCLA undergrad Luke Handley (now an astronomy PhD student at Caltech) led two papers developing the mathematics for automated scheduling. The [first](https://ui.adsabs.harvard.edu/abs/2024AJ....167...33H/abstract) solves the 'traveling telescope problem' and determines the optimal ordering of a set of exposures throughout the night that minimizes slew times. The [second](https://ui.adsabs.harvard.edu/abs/2024AJ....167..122H/abstract) deals with the challenge of sprinkling the right mix of observations from a set of programs into a set of allocated nights. I, Velibor Mišić (UCLA), Jack Lubin (UCLA), and Howard Isaacson (UC Berkeley) assisted Luke with these publications. We've had a lot of fun collaborating with Velibor Mišić at the UCLA Anderson School of Business who studies the optimal allocation of resources for all sorts of business applications. It was fun to see our work featured in the [Anderson Review.](https://anderson-review.ucla.edu/maximizing-capacity-utilization-of-unique-equipment/)

We'll continue to develop these techniques in subsequent works, and Jack Lubin is leading the charge at UCLA. Special thanks to the Heising-Simons Foundations for supporting our work.

![](/assets/img/b572978b5dc9.gif)

###### *View of the sky looking up from Keck Observatory. Straight up (zenith) is a the center, north is at 0 deg, and east is 90 deg. The animation shows the optimal ordering of observations throughout the night as targets (stars) rise in the east and set in the west. The telescope's cables would get tangled up if it spins and spins, so it has a 'cable wrap' limit at 270 deg and can't pass through this barrier. See* [*Handley, Petigura & Misic (2024)*](https://ui.adsabs.harvard.edu/abs/2024AJ....167..122H/abstract) *for further details.*
