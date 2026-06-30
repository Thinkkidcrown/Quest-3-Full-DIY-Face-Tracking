# Quest-3-Full-DIY-Face-Tracking
This is going to be a load of information that will not seem very professional at all, but there is some details that others haven't seemed to share as well.

---

## Requirements

This project requires tools and parts that you may need your own money to buy

| Needed materials |
|---|
| 3D printer |
| Spare wires |
| Soldering Iron |

p.s. add some more to this list, it doesn't cover all of the stuff you need to buy

---

# Part 1 : Mouth Tracking
This is going to be the easiest part of the project, you will need:
- A smaller camera (e.g. a simple [monitor camera](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3682.jpeg))
- A 3D printed mount (found [here](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3687.jpeg))
- Components to connect the camera to the mount (Like [these](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3685.jpeg))

## Setup:
After printing the mount you may need to sand the inside of the capsule-shaped hole to make sure the headset cameras are not damaged when attaching the mount.

Attach the mount to the headset like this:

<img width="230" height="300" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3688.jpeg" />

You may need to purchase some attachment parts shown here but this is what it will look like assembled:

<img width="250" height="300" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3693.jpeg"/>

The way to get the absolute best tracking quality is with even lighting, unless you face a very bright light when playing VR at all times, you need to find a way to get stable lighting onto your mouth so the camera can identify what it's even looking at

I, for instance, use a reading light that hangs from the screw attaching the camera to the mount and is gripped steadily to the side of the headset:

<img width="250" height="350" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/0ffeb8b2be4e622a1d8fc3c36795f1df40ffecee/Images/IMG_3694.jpeg"/>

Though, I think it would be a lot cleaner if you had a camera without an IR pass-filter so you can put IR LEDs and not look like an idiot with a lamp lighting up your mouth

---

After completing the attatchment you can use a long USB cable to connect the camera to your PC - which unfortunately means more cables attached to you - the software you will need is [Baballonia](https://store.steampowered.com/app/4091970/Project_Babble_Baballonia/) and [VRCFT](https://store.steampowered.com/app/3329480/VRCFaceTracking/), which can both be found on [Steam](https://store.steampowered.com/)

VRCFT and Baballonia can be used to get both eye and mouth tracking, with correct set up you can discard VRCFT and end up only using Baballonia.

## Mouth tracking calibration:
The calibration is not an easy process, unlike the eye tracking, there is no "calibrate" button, sadly you must manually adjust the sliders to make sure your mouth is tracked exactly how it should. For me, it seems that spending a bit of time just tweaking and messing around with the sliders is the most optimal way to get an accurate calibration. I really recommend that you take a look through the values every so often make sure that no expressions are missed when you make movements.

<img width="400" height="400" alt="image" src=""/>
