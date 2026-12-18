# A History of the SAO

[← Home](../README.md) · Next: [SAO Versions →](versions.md)

> [!NOTE]
> **Who this is for:** anyone curious where SAOs came from and why they're called "shitty" (or "simple").

## In a nutshell

SAOs are small, artistic add-ons that use a standard interface to get power and mounting. 

## Pre-history

DEF CON might have been the first conference to make electronic conference badges a thing.  Other prior cons flirted with the idea, but DEF CON really brought the idea to the 'hackerverse'.

At DEF CON 14 (2006), the first version of these electronic badges were presented and worn by roughly 6000 people.<sup>[[1]](#ref-1)</sup>  Hackers, being hackers, started experimenting on making their own badges.

<p align="center">
  <img src="images/dc14_bdg_img1.webp" alt="DEF CON 14 badge" width="500"><br>
  <em>The DEF CON 14 (2006) badge by Joe Grand: a tiny PIC microcontroller driving two blue LEDs.<sup><a href="#ref-1">[1]</a></sup></em>
</p>

Just a few years later at DEF CON 17 (2009), Ninja Networks brought in what was probably the first third-party badges, used as tokens for entrance to their party.<sup>[[2]](#ref-2)</sup>  Ninja Networks would go on to make fancier and fancier badges for the next couple of years, going so far as to set up their own cell network and use customized cell phones as the badge.<sup>[[3]](#ref-3)</sup>

Queercon, always a leader in style, picked up the baton around 2012 and started building yearly badges.<sup>[[4]](#ref-4)</sup>  DEF CON DarkNet added a basic 'badge' in 2013.<sup>[[5]](#ref-5)</sup>  By 2014, Whiskey Pirates and other small groups brought out small runs of badges.<sup>[[6]](#ref-6)</sup>

DEF CON 23 (2015) was the start of what would become the #badgelife boom, with many groups presenting badges for the first time.<sup>[[6]](#ref-6)</sup>  

## First steps for add-ons

In 2016, Queercon's badge added 'hat' expansion ports, which is likely the first instance of having a badge that had some manner of add-ons present.<sup>[[7]](#ref-7)[[8]](#ref-8)</sup>  The spec was 'leaked' before con and a handful of different designs popped up at DEF CON 24 (2016).<sup>[[7]](#ref-7)</sup>

<p align="center">
  <img src="images/queercon-2016.jpg" alt="Queercon 13 badges wearing hats" width="600"><br>
  <em>Queercon 13 badges at DEF CON 24 (2016) wearing their hats: the Human propeller beanie, the Uber top hat and the Handler cap.<sup><a href="#ref-7">[7]</a></sup> Photo: Eric Quaintance.</em>
</p>

Also in 2016 Whitney Merrill stood up a private Slack group for badge makers called 'pcbadges'.<sup>[[9]](#ref-9)</sup>  Based on a recurring joke that badge making was all consuming, the Slack was soon renamed BadgeLife.  Queercon badge designer George Louthan is credited with coining the term, describing the endless parade of late nights, shipping delays, and wrong parts as 'badgelife'.<sup>[[9]](#ref-9)</sup>  Badge makers quickly started feeding off each other for design ideas.  Later in 2017, ReanimationXP would start a Discord server named BadgeMakers, but the conversation stayed on Slack.<sup>[[10]](#ref-10)</sup>

In 2017, the Utah-based SAINTCON conference introduced a badge that supported 'minibadges', which have a defined size and pinout.  The official badge could socket 4 of these badges, and they quickly became a trading trinket amongst con goers.<sup>[[11]](#ref-11)</sup>

<p align="center">
  <img src="images/SaintconBadge2017.svg" alt="SAINTCON 2017 badge" width="500"><br>
  <em>The SAINTCON 2017 badge, built around a Raspberry Pi Zero W.<sup><a href="#ref-11">[11]</a></sup></em>
</p>

Also in 2017, AND!XOR's team introduced a follow-up to their 2016 Bender-themed badge with a port on it that supported add-ons, with a team-official 'Brain Slug' add-on.<sup>[[8]](#ref-8)[[12]](#ref-12)</sup>

<p align="center">
  <img src="images/brainslug.webp" alt="AND!XOR DEF CON 25 badge with Brain Slug add-on" width="450"><br>
  <em>AND!XOR's DEF CON 25 (2017) "Bender on a Bender" badge, with the Brain Slug add-on at top left.<sup><a href="#ref-8">[8]</a><a href="#ref-12">[12]</a></sup></em>
</p>

## China steps in

Underneath all of this was a quieter shift.  Starting around 2011, Chinese fabs began selling small prototype runs to hobbyists, and by 2015 they had become the default for the hacking community.<sup>[[13]](#ref-13)[[14]](#ref-14)</sup>  These fabs offered quick turnarounds and super cheap boards.  The difference in price vs the US competition can't be overstated: in lots of instances it was literally 10x the cost, especially in small runs, to use a US-based board house.<sup>[[14]](#ref-14)</sup>  Hackers started submitting orders, and China quickly started offering discounts and partnerships to maker groups, further driving down the cost to make boards.<sup>[[15]](#ref-15)</sup>  Cheap boards made it practical to make a batch of tiny boards just to trade, which is exactly what an add-on is.

## Depression to collaboration

After DEF CON 25 (2017), as the usual post-con depression set in, the BadgeLife Slack conversation increased to fever pitch with makers salivating over things they wished to do for 2018.  The idea of a standard for add-ons started to take shape.  Brian Benchoff, a writer with Hackaday at the time, hopped into Photoshop and slapped together the first spec document that he originally titled the Shitty Addon Connector, and presented it in the BadgeLife Slack on February 13th, 2018.<sup>[[8]](#ref-8)[[15]](#ref-15)</sup>  It featured a 2x2 pin header set at a 45 degree angle, with power, ground and I2C.  The spec itself was designed for as much engineer annoyance as possible, with the Comic Sans font, the lack of engineering details, and the name itself.  Badge makers immediately started rubbing their hands together in glee and firing up KiCad (and Fritzing).

<p align="center">
  <img src="images/SAOv1.jpg" alt="Original Shitty Addon Connector mock-up" width="350"><br>
  <em>Brian Benchoff's original "DC26 Shitty Addon Connector" mock-up, as posted to the BadgeLife Slack on February 13, 2018: VCC, GND, SDA and SCL on a 2×2 header turned 45°.<sup><a href="#ref-15">[15]</a></sup></em>
</p>

As a last-minute addition, the DEF CON 26 (2018) badge sported one SAO port.<sup>[[16]](#ref-16)</sup>  This badge utilized the very original v1 spec with the 45 degree angle that almost no one else implemented, leading to some amusement.<sup>[[15]](#ref-15)</sup>

2018 also saw a good number of SAOs arrive on scene.  Badge makers quickly realized that 'it's a shitty add-on' was a little thin for a spec, as there were several different takes on how the spec was implemented.  Beyond that, the key problem was the mounting stability of v1 SAOs; they tended to be knocked off very easily.

## A path to v1.69bis

Following the overwhelming success of the SAO introduction, the next rev was published in March of 2019, billed as v1.69bis, again with Benchoff at the helm of the technical writeup.<sup>[[17]](#ref-17)[[18]](#ref-18)</sup>  The naming was a throwback to the often-times strange numbering of dial-up modem versions.  v1.69bis was also referred to as v2.

This new version used 2x3 shrouded connectors which grip much tighter.  It also added two more pins that were just kinda left for whatever.  Most SAOs just needed power anyway, with few that also implemented I2C.

Later, SAO was amended to also mean 'Simple Add-On'.<sup>[[19]](#ref-19)[[20]](#ref-20)</sup>

## Moving forward

As excited as badge makers were about the BadgeLife Slack, technical limitations of the free instance began to show.  Lots of historical conversation began to silently drop. Sometime around 2022, seemingly in one afternoon, badge makers made the switch and the conversation continues on the BadgeMakers Discord.<sup>[[15]](#ref-15)</sup>

The next spec, v3, is an ongoing topic.  But it's safe to say that whatever it ends up being, being backwards compatible is going to be a priority.


## Sources

1. <a name="ref-1"></a>Grand Idea Studio. [DEFCON 14 Badge](https://grandideastudio.com/portfolio/other/defcon-14-badge/). Over 6,000 badges manufactured.
2. <a name="ref-2"></a>Phillips, Eliot. [Ninja Networks Party Badge](https://hackaday.com/2009/08/10/ninja-networks-party-badge). Hackaday, August 10, 2009.
3. <a name="ref-3"></a>Wikipedia. [NinjaTel Van](https://en.wikipedia.org/wiki/NinjaTel_Van). NinjaTel network and NinjaPhone badges, DEF CON 20 (2012).
4. <a name="ref-4"></a>Evenchick, Eric. [What We Learned From The 2016 Queercon Badge](https://hackaday.com/2016/08/10/what-we-learned-from-the-2016-queercon-badge). Hackaday, August 10, 2016.
5. <a name="ref-5"></a>Hackaday. [DEF CON: Hacking Hardware And Cars](https://hackaday.com/2013/08/02/def-con-hacking-hardware-and-cars/). August 2, 2013. DarkNet badge debut at DEF CON 21 (2013).
6. <a name="ref-6"></a>Szczys, Mike. [All The Unofficial Electronic Badges Of DEF CON](https://hackaday.com/2015/08/10/all-the-unofficial-electronic-badges-of-def-con/). Hackaday, August 10, 2015.
7. <a name="ref-7"></a>Queercon. [Queercon 13 – DEF CON 24 (2016) badge write-up](https://github.com/ohhaiakio/ElectronicBadges/tree/main/2016%20Queercon%2013%20-%20DEF%20CON%2024). GitHub, ohhaiakio/ElectronicBadges. The hat port spec "was 'leaked' a few weeks before the con."
8. <a name="ref-8"></a>Benchoff, Brian. [This Is The Year Conference Badges Get Their Own Badges](https://hackaday.com/2018/06/21/this-is-the-year-conference-badges-get-their-own-badges/). Hackaday, June 21, 2018.
9. <a name="ref-9"></a>Oberhaus, Daniel. [A History of Badgelife, Def Con's Unlikely Obsession with Artistic Circuit Boards](https://www.vice.com/en/article/a-history-of-badgelife-def-cons-unlikely-obsession-with-artistic-circuit-boards/). Vice, September 18, 2018.
10. <a name="ref-10"></a>Badgelife Village. [DEF CON 34 (2026) Prospectus](https://badge.life/assets/files/Badgelife-Village-DEFCON-34.pdf). The BadgeMakers server's creation date (August 2, 2017) is also encoded in its Discord server ID.
11. <a name="ref-11"></a>SAINTCON. [SAINTCON 2017 Badge](https://saintcon.zip/SAINTCON_2017/badge/). UtahSAINT Organization, 2017.
12. <a name="ref-12"></a>AND!XOR. [AND!XOR DC25 Badge](https://hackaday.io/project/19121-andxor-dc25-badge). hackaday.io.
13. <a name="ref-13"></a>Tan, Darell. [iteadstudio PCBs](https://irq5.io/2011/03/04/iteadstudio-pcbs/). irq5.io, March 4, 2011. Ten 5×5 cm boards for US$12.
14. <a name="ref-14"></a>Evenchick, Eric. [Dirt Cheap Dirty Boards Offers Dirt Cheap PCB Fab](https://hackaday.com/2014/04/08/dirt-cheap-dirty-boards-offers-dirt-cheap-pcb-fab/). Hackaday, April 8, 2014. Reader comments compare prices with US fabs.
15. <a name="ref-15"></a>Author's recollection as a participant in the BadgeLife Slack and BadgeMakers Discord.
16. <a name="ref-16"></a>DEF CON. [DEF CON Singapore 2 SAO Guide](https://media.defcon.org/DEF%20CON%20SG%202/DEF%20CON%20SG%202%20SAO%20Guide.pdf).
17. <a name="ref-17"></a>Benchoff, Brian. [Introducing the Shitty Add-On V1.69bis Standard](https://hackaday.com/2019/03/20/introducing-the-shitty-add-on-v1-69bis-standard). Hackaday, March 20, 2019.
18. <a name="ref-18"></a>Benchoff, Brian. [Introducing the Shitty Add-On V1.69bis Standard](https://hackaday.io/project/52950-shitty-add-ons/log/159806-introducing-the-shitty-addon-v169bis-standard). hackaday.io project log.
19. <a name="ref-19"></a>[Simple Add-ons (SAO)](https://hackaday.io/project/175182-simple-add-ons-sao). hackaday.io.
20. <a name="ref-20"></a>Hackaday. [An Ode to the SAO](https://hackaday.com/2024/09/26/an-ode-to-the-sao). September 26, 2024.

---

[← Home](../README.md) · Next: [SAO Versions →](versions.md)
