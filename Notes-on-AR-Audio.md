## Introduction

Very rarely does the quality of a piece of technology guarantee its creator’s commercial
success. Steve Blank, a Silicon Valley Entrepreneur and famed evangelist of the Lean Startup
movement has said that “the greatest risk—and hence the greatest cause of failure—in startups is
not in the development of the new product but in the development of customers and markets
(Blank, 2013).” For the time being, the highest quality and profile audio tour application is
Detour. A quick Google or Twitter search of the app yields numerous positive reviews from both
users and critics alike. In the author’s experience, representatives at NYC business featured as
destinations on Detour’s tours report tens of visitors a week. Yet, the application has been
ranking between the 400’s and 700’s in the App Store’s “Travel” category over the last few
months and is slated to be removed from the app store this year (Perez, 2018).
It would seem that Detour and the seemingly endless supply of similar applications have
yet to reach mainstream consciousness. Following Steve Blank’s logic, the reason for the field’s
failure to launch has been its inability to find paying customers. Any devoted proponent of the
Lean Startup methodology will tell you that the process of finding customers begins with getting
out of the office and directly asking future customers what they want, a process typically called
“customer discovery.” While there is no replacement for customer discovery when creating a
consumer product, it is certainly possible to for a product to fail for reasons due the technological
landscape it arrives into. In the case of Detour, one might ask whether or not Detour was hurt by
arriving before culture was interested or even aware of the possibilities afforded by augmented
reality audio. This essay will overview augmented reality audio and then will focus on two
problem areas with augmented reality audio tours from an acoustics-based standpoint: problems
of letting sound in and problems of superimposing sound onto the outside world.

## Overview of Augmented Reality Audio

While working at Boeing in 1990, Tom Caudell designed a head-mounted digital display
to help workers by displaying a plane’s schematics on the factory floor and coined the term
augmented reality (Vaughan-Nichols, 2009). Mentions of audio augmented reality in scholarly
writing emerged shortly after. In 1995, Benjamin Bederson of Bell Communications Research
published an article detailing a proposed system to replace analog audio tape tour systems with a
random access digital audio-based system that he refers to as augmented reality audio. A 1997
paper from Xerox Palo Alto Research Center describes plans for an audio augmented reality
system called Audio Aura that was being designed to improve employee productivity with
features like “a greeting at the entranceway of an employee who is out for the day,” and “a
summary of newly arrived email messages while pouring coffee in the break room (Mynatt,
1997).” Definitions of augmented reality audio would become more nuanced. (Harma et al,
2003) recognize not only that augmented reality audio allows for “the possibility to hear the
natural acoustic environment around a user” but that it superimposes sound onto the real world in
such a way that “virtual sounds are perceived as an extension to the natural ones.” Founded in
2013, the startup Doppler Labs that sported the slogan "we want to put a computer, speaker, and
mic in everyone's ear," created the product Hear One Wireless Smart Earbuds. Although
well-reviewed in terms of functionality, the Hear One was a flop due to an engineering oversight
that resulted in a drastically lower than predicted battery life. In 2017 Doppler Labs founders
helped pass a bill allowing hearing aids to be sold without a prescription. After raising 50 million
dollars in funding, Doppler Labs shut its doors at the start of December, 2017 citing low sales
and the unpredictability of running a hardware startup (Pierce, 2017). Since Doppler Lab’s
shuttering, in-ear computing has become mainstream with products like Apple’s Airpods and
Google’s Pixel Buds. In March of 2018, Bose unveiled Bose AR, a platform that allows for
adding an audible layer of information and experiences to the real world and can be built into
various types of headwear including earbuds, glasses, helmets, and more. To demonstrate the
platform, Bose has been touting a pair of sunglasses with a very thin mini-speaker that "projects"
audio into your ears. Headtracking is made possible with a nine-axis IMU sensor that, in
combination with your phone's GPS, knows where you are and exactly what direction you're
looking in (Trew, 2018).
Problems of Letting Sound In
In a 2017 blog post, former CEO and founder of Detour, Andrew Mason, makes the case
for “immersion” as one of the apps key value propositions:
“We want to travel like locals — “tourist” is a dirty word. This form of travel is
typically called “experiential,” but I think “immersive” is a better term. We seek to be
imbibed with an intuitive sense of what makes the people of a place different from all the
other people in all the other places. By the time we depart, our trip is a success if the
strangers we pass on the street no longer feel like a total mystery… Historically, Detour
would be categorized as an audio tour, but today there’s a new term for it: augmented
reality (Mason, 2017).”
Testing Detour, one may be struck by the paradox in Mason’s assertion that Detour is
immersive. Although a user is likely to visit new places and meet new people on a given tour,
communication is often stifled by the use of headphones. This is partially caused by the
anti-social cues that headphones visually display to other people. It is also caused by the acoustic
shadowing typical headphones create on external sounds; socially isolating a user from
communication as well as the environmental sounds of a given space. This section will
investigate the acoustics of this problem and present research on solutions.
By placing Apple earbuds in the ears of Bruel and Kjaer Head and Torso Simulator
(HATS) 4128C and recording broadband white noise, (Taylor et al, 2016) were able to roughly
estimate the effect earbud shadowing has on a listener’s perception of external sound. The
authors created a filter that demonstrates the effect of the shadowing illustrated in Figure 1.
Unsurprisingly, the earbud’s blocking of the quarter-wavelength ear canal caused 6 dB dip
around 3.8 kHz and a resonance between 5 - 10 kHz, a result of the ear canal becoming an
approximation of a half-wavelength resonator. Ear canal resonance in adults can increase the
intensity of sound in between 2.5 kHz and 3.5 kHz by as much as 10–20 dB (Maltby, 2012).
Attenuating this frequency band with an earbud has consequences for the perception of speech
given that it falls within the range of certain consonants (Hearing Loss, 2015).
Figure 1.
(Tikander, 2009) investigated the usability of “mic-through” headphone use solely for
listening to environmental sounds. In order to make the customized Philips SHN2500 used in the
test acoustically transparent, what (Harma et al, 2003) call a “pseudo-acoustic environment,”
equalization was required to recreate the quarter wavelength resonance of the ear canal while
dampening the half-wavelength resonance caused by the earbuds blocking of the canals opening.
Equalization was also required to counteract coloration caused by the earbuds and the low
frequency leakage that bypasses the earbud and is summed in the ear canal with the low
frequency audio of the earbud. Tikander utilized an analog mixer for equalization to avoid
latency that could be caused by a digital mixer. This is important because the leaked audio would
have created a comb filter when it was summed with the delayed audio in the ear canal. Tikander
found that an earbud generically equalized for acoustic transparency was tolerable for users but
did not bring any advantages, as only environmentally sound was passed through and no sound
was added or augmented. The largest annoyances for uses were were distortions caused by the
system itself, especially low-frequency sounds within the head that occur when the ear is
blocked. This phenomenon, known as the occlusion effect is exacerbated in by common
activities like eating, drinking, and running.
(Martin et al, 2009) improve upon Tinkanders design by using non-modified
commercially available earbuds and earpieces that deliver high-quality augmented reality audio
without occluding the ear canal (Etymotic Research ER4P MicroPro earphone drivers with
supplied ear tips replaced by acoustically transparent Surefire CommEarTM Comfort EP1
earpieces). Interference with localization of environmental sounds was statistically significant
but very small. The most significant issue with this system is that the earpieces used result in a
poor low-frequency response, rendering them useful in only some augmented reality audio
applications. The solution presented by Martin et al. is encouraging as it suggests that augmented
reality audio can be effectively delivered with earbuds that are simply designed to not occlude
the ear canal as long as filters are used to compensate for the coloration of the earbuds
themselves. Unfortunately, this lack of occlusion may generally have negative implications for
low-frequency response. It is also worth mentioning that head tracking was not used in this test,
rather, participants were required to keep their head still.
Problems of Superimposing Sound onto the Outside World
A truly immersive augmented reality audio experience not only allows sounds from the
outside world to reach a user, it artificially superimposes audio onto the outside world. One
important element of this task is matching audio output to the acoustic space of the listener.
Creating this illusion requires either the selection and application of an artificial reverberation
algorithm or the superimposition of audio recorded in a given space to a listener’s experience in
the same location. For tours hosted on Detour created by the Soundwalks collective, the latter
process was taken (The Making of Soundwalk, 2015). However, for the vast majority of the tours
on the platform, the audio recorded does not match the acoustic space. This section will begin by
overviewing options for modeling the acoustics of physical spaces for augmented reality audio
tours and will progress into a discussion on localization of superimposed audio.
I. Modeling the Acoustics of Physical Spaces
(Abel et al, 2014) have developed a novel, real-time, time-domain-based algorithm they
call Modal Reverberation. This algorithm allows for artificial reverberation and iterative
convolution (such as that of Alvin Lucier's “I am Sitting in a Room”) by utilizing a parallel set of
resonant filters. These resonant filters are chosen by determining the roughly 1000 most
prominent modal frequencies and decay times of a given space. This algorithm is intriguing due
to the fact that it is somewhat less computationally intensive than convolution, requires far less
memory than both convolution and delay network-based reverberation algorithms, and can
recreate nearly any acoustic environment in high quality. This means that, theoretically speaking,
narration in an audio tour could be imposed onto any environment a user finds themself in. The
limitation of this possibility is that it requires real or artificial impulse responses to exist for
every location the listener may enter during a given experience.
Although this requirement would seem to make the possibility of Modal Reverberation
use at best impractical and at worst impossible, there are some options that could be used to
make it possible. One possibility would be to use OpenAirLib, a Javascript library that allows
access to first order ambisonic RIR’s (room impulse responses) from the OpenAIR website for
convolution with other sounds to create realistic 3D audio tailored to a given space (Brown,
2017). The primary advantage of utilizing OpenAirLib is that convolution-based reverberation
algorithms can provide an exact match with an acoustic environment and are therefore preferable
when recreating a specific environment (Valimaki et al, 2012). However, accessing OpenAIR’s
API for impulse responses and convolving them with audio in real time is likely too time
intensive and impractical for real-time use. Perhaps accessing a set of RIR’s and utilizing Modal
Reverberation based on modal frequencies of the impulse responses could be effectively used in
real-time in an AR experience that is non-linear but has boundaries.
Another possibility that could allow real-time modeling of an acoustic space in
conjunction with modal reverberation is a technique that allows deep neural networks to estimate
the late-reverberation characteristics of a given room through images alone (Kon et al, 2018).
This process is less computationally demanding than techniques involving simulations of sound
propagation with 3D reconstruction techniques, meaning it could potential be scalably utilized
for augmented reality audio experiences in unrestricted locations. This technique has advantages
over the possibilities suggested by OpenAirLib considering that gathering impulse responses
from real world environments poses a number of practical problems.
(Jot et al, 2016) present a strategy that directly addresses the need for rendering
superimposed environments for headphone-based augmented reality audio applications. The
authors present a scalable method for utilizing 3D audio algorithms to match the environmental
acoustics of a listener in an augmented reality audio experience. This involved adapting binaural
room impulse responses to match a listeners local environment so as to avoid having to capture
multiple impulse responses. (Reardon et al, 2018) builds on the foundation of (Jot et al, 2016)
demonstrating the theoretical underpinnings for a process that would potentially improve the
quality of the technique outlined in the earlier paper. The authors presents the theoretical
foundation for remapping early reflections, part of a three-part rendering of synthetic room
impulse responses. This improves the cohesiveness between the early reflections and reverb
components of a synthetic room impulse response and has implications for augmented reality
audio because it may allow artificially reverberated audio to more closely reflect a a listener’s
location. Despite this, Reardon et al. question the urgency of this process stating that
psychoacoustic tests need to be performed to determine if there are perceptual changes in a RIR
resulting from this technique.
II. Localizing Superimposed Audio
Beyond mimicking the acoustic space of a listener, augmented reality audio applications
require users to be able to localize virtual sound sources outside of their head, a process known
as externalization. (Harma et al, 2003) describe five major factors that effect the success of
externalization of virtual sound sources which can be summarized as follows:
1. Spectrum differences in either ear signal due to head-related transfer functions
2. Acoustic cues such as reverberation
3. Dynamic cues such as head motion and other movements of a user or source
4. Connection of virtual sound sources to visible real-world objects
5. User’s expectations of a system’s performance
(Harma et al, 2003) conducted a listening test that mixed real-world environmental
sounds and virtual sound through a set of mic-through headphones. Resembling a type of Turing
test, the researchers found that users were not able to differentiate between real and virtual sound
sources. (Martin et al, 2009) found that their relatively acoustically transparent ER4P - EP1
system allowed for localization on par with ER1 earphones, standard earphones used to present
virtual auditory space stimuli. Despite its strengths at localization, the ER4P - EP1 system does
not pass the “Turing test” described by (Harma et al, 2003) because its lack of low-frequency
information clearly differentiates its sound from real sound sources.
Bone conduction headphones offer advantages over traditional headphones for
augmented reality audio tours due to the fact that they allow for almost entirely unaltered sound
from the outside world to reach a listener’s ears. Unfortunately, they present problems for sound
localization. (Lindeman et al, 2007) tested how well people can perceive spatialized audio
utilizing three different methods of producing augmented reality audio content: bone conduction
headphones, "Microphone-Hear-Through" headphones, and speakers in a real location. The
authors found that bone conduction headphones performed more poorly than
"microphone-hear-through" headphones and stationary speakers for perceiving spatialized audio.
Despite these findings, the authors tested spatialized audio using synthesized tones that did not
utilize the localization cues of complex sounds in a natural environment. As a result, it is unclear
whether or not the bone conduction process itself is leading to localization issues or whether the
headphone technology at the time of this test was to be blamed. Contemporary bone conduction
headphones headphones such as AfterShokz’ “Trekz Air” model, that is claimed to have a
20Hz~20KHz range (AfterShokz), have a far greater frequency than those used at the time of the
test; an AudioBone model with a frequency range of 50Hz-4kHz. The higher frequency range of
contemporary bone conduction headphones may enhance the possibility of sound localization by
allowing for interaural intensity difference directional cues (DeLiang, 2016).

## Conclusion
The research surveyed in this paper has implications for the success of future augmented
reality audio tour applications. An ability to hear sounds from the outside world while one is on a
tour allows for open communication and immersion in a physical space that is not possible with
normal headphones or earbuds that block external sounds. Effective superimposition of virtual
sound sources on an audio tour could also result in a better sense of immersion in a tour
experience. This requires placing sound both within a virtual acoustic environment and providing
clues for the user to be able to interpret the intended location of the virtual sound source.
Ultimately, the success of an augmented reality audio platform is likely to be determined not by
high-quality technology or content alone, but a pairing of each that is just now becoming
possible.
11
Tyler Bisson
August 12, 2018
Acoustics
Ernesto Valenzuela
Works Cited
Abel, J. S., Coffin, S., & Spratt, K. (2014, October). A modal architecture for artificial
reverberation with application to room acoustics modeling. In Audio Engineering Society
Convention 137. Audio Engineering Society
AfterShokz. (n.d.). Trekz Air. Retrieved from
https://aftershokz.com/collections/wireless/products/trekz-air
Bederson, B. B. (1995, May). Audio augmented reality: a prototype automated tour guide. In
Conference companion on Human factors in computing systems (pp. 210-211). ACM.
Chicago
Blank, S. (2013). The four steps to the epiphany successful strategies for products that win.
California: S. Blank.
Brown, K., Paradis, M., & Murphy, D. (2017, May). OpenAirLib: A JavaScript Library for the
Acoustics of Spaces. In Audio Engineering Society Convention 142. Audio Engineering
Society. Chicago
DeLiang, W., & Brown, G. J. (2006). Computational auditory scene analysis: Principles,
algorithms, and applications. Hoboken (New Jersey): John Wiley & Sons.
Hearing Loss. (2015, July 24). Retrieved from
https://www.cdc.gov/ncbddd/hearingloss/sound.html
Jot, J. M., & Lee, K. S. (2016, September). Augmented Reality Headphone Environment
Rendering. In Audio Engineering Society Conference: 2016 AES International
Conference on Audio for Virtual and Augmented Reality. Audio Engineering Society.
Kon, H., & Koike, H. (2018, May). Deep Neural Networks for Cross-Modal Estimations of
Acoustic Reverberation Characteristics from Two-Dimensional Images. In Audio
Engineering Society Convention 144. Audio Engineering Society.
Lindeman, R. W., Noma, H., & de Barros, P. G. (2007, November). Hear-through and
mic-through augmented reality: Using conduction to display spatialized audio. In
Proceedings of the 2007 6th IEEE and ACM International Symposium on Mixed and
Augmented Reality (pp. 1-4). IEEE Computer Society.
Maltby, M. (2012). A supplementary dictionary of audiology. Oxford: Oxford University Press.
Mason, A. (2017, June 14). Spontaneous Immersion – Detour Blog – Medium. Retrieved from
https://medium.com/detour-dot-com/spontaneous-immersion-18e14699f946
12
Tyler Bisson
August 12, 2018
Acoustics
Ernesto Valenzuela
Martin, A., Jin, C., & Schaik, A. V. (2009). Psychoacoustic evaluation of systems for delivering
spatialized augmented-reality audio. Journal of the Audio Engineering Society, 57(12),
1016-1027.
Mynatt, E. D., Back, M., Want, R., & Frederick, R. (1997, October). Audio Aura: Light-weight
audio augmented reality. In Proceedings of the 10th annual ACM symposium on User
interface software and technology (pp. 211-212). ACM.
Pierce, D. (2017, November 02). Inside the Downfall of a Wildly Ambitious Hardware Startup.
Retrieved from https://www.wired.com/story/inside-the-downfall-of-doppler-labs/
Perez, S. (2018, April 24). Bose acquires Andrew Mason's walking tour startup, Detour.
Retrieved from
https://techcrunch.com/2018/04/24/bose-acquires-andrew-masons-walking-tour-startup-detour
/
Reardon, G. (2017, October). Early Reflection Remapping in Synthetic Room Impulse
Responses: Theoretical Foundation. In Audio Engineering Society Convention 143. Audio
Engineering Society.
Taylor, R. W., & Miranda, L. (2016, September). Hyper-Compression, Environmental Noise and
Preferences for the Ear Bud Listening Experience. In Audio Engineering Society Convention
141. Audio Engineering Society.
The Making of Soundwalk: Tenderloin. (2015, February 12). Retrieved from
https://www.youtube.com/watch?v=6GypZCF9RgU
Tikander, M. (2009). Usability issues in listening to natural sounds with an augmented reality
audio headset. Journal of the Audio Engineering Society, 57(6), 430-441.
Trew, J. (2018, March 12). Bose sunglasses hands-on: Audio AR makes more sense than you
think. Retrieved from
https://www.engadget.com/2018/03/10/bose-sunglasses-hands-on-audio-ar-makes-more-sense
-than-you-thi/
Valimaki, V., Parker, J. D., Savioja, L., Smith, J. O., & Abel, J. S. (2012). Fifty years of artificial
reverberation. IEEE Transactions on Audio, Speech, and Language Processing, 20(5),
1421-1448
Vaughan-Nichols, S. J. (2009). Augmented reality: No longer a novelty?. Computer, 42(12).
13