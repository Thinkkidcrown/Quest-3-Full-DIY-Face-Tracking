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
- A small camera with 100 or more FOV (e.g. a simple [monitor camera](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3682.jpeg))
- A 3D printed mount (found [here](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3687.jpeg))
- Components to connect the camera to the mount (Like [these](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3685.jpeg))

## Setup:
After printing the mount you may need to sand the inside of the capsule-shaped hole to make sure the headset cameras are not damaged when attaching the mount.

Attach the mount to the headset like this:

<img width="230" height="300" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3688.jpeg" />

You may need to purchase some attachment parts shown here but this is what it will look like assembled:

<img width="250" height="300" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3693.jpeg"/>

The way to get the absolute best tracking quality is with even lighting, unless you face a very bright light when playing VR at all times, you need to find a way to get stable lighting onto your mouth so the camera can identify what it's even looking at

Side note: if you have a facial interface that leaves a lot of room in the nose hole, you may have problems with light leaking into the headset lenses which may disrupt your experience, try to get a facial interface that covers the nose like [this one](https://www.amazon.com/AMVR-Compatible-Accessories-Adjustable-Breathable/dp/B0DGGM3GM1/ref=sr_1_1?crid=1RYPFUBPHJBK8&dib=eyJ2IjoiMSJ9.hW2MlPJEolUUYPMRfOHxYbdkm00lOE2zeKS1aAL3eh-Z5p0yc_rGIyWQ2-v9yMaqMivoZMOtvu56Jk4c5KvYl_EkWi8k_BfEaSOklHeL9l3dHPHCoUVeNSpUJGTXNPxX9FK8zdrHUc3US6F6xoO5ajDwW_ojj_-M2ldbX6tsawuJWbeX0RZzABA9Yj2gfPDi9E7RArOCec_iLV0B5_iHML7_C4Bh-A2Fg9IVrttOhl0.JaYG8UCIlrhPl-Kc-g3g1_6F04TAQ3XbIb7or2u40qE&dib_tag=se&keywords=quest%2B3%2Bamvr%2Bfacial%2Binterface&qid=1782839998&sprefix=quest%2B3%2Bamvr%2B%2Caps%2C191&sr=8-1&th=1)

I, for instance, use a reading light that hangs from the screw attaching the camera to the mount and is gripped steadily to the side of the headset:

<img width="250" height="350" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/0ffeb8b2be4e622a1d8fc3c36795f1df40ffecee/Images/IMG_3694.jpeg"/>

Though, I think it would be a lot cleaner if you had a camera without an IR pass-filter so you can put IR LEDs and not look like an idiot with a lamp lighting up your mouth

Pro tip: when aiming the camera, make sure it's as high up as possible in position, the best tracking comes from looking down, or directly at, your mouth. My camera is pointed directly at my mouth and so I've noticed that the nose doesn't really need to be visible just make sure that it can see your whole mouth even when you have it open wide :O

---

After completing the attatchment you can use a long USB cable to connect the camera to your PC - which unfortunately means more cables attached to you - the software you will need is [Baballonia](https://store.steampowered.com/app/4091970/Project_Babble_Baballonia/) and [VRCFT](https://store.steampowered.com/app/3329480/VRCFaceTracking/), which can both be found on [Steam](https://store.steampowered.com/)

VRCFT and Baballonia can be used to get both eye and mouth tracking, with correct set up you can discard VRCFT and end up only using Baballonia.

## Baballonia:
The calibration in Baballonia is not an easy process, unlike the eye tracking, there is no "calibrate" button, sadly you must manually adjust the sliders to make sure your mouth is tracked exactly how it should. For me, it seems that spending a bit of time just tweaking and messing around with the sliders is the most optimal way to get an accurate calibration. I really recommend that you take a look through the values every so often make sure that no expressions are missed when you make movements.

<img width="400" height="400" alt="image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/fbc597dbb1881f99b7f4e8dd7a7a44841ee7aed5/Images/Screenshot%202026-06-30%20095134.png"/>

This is my personal settings that most definitely do not correlate with what other's settings will be

## VRCFT:

In VRCFT you will need to download the latest module and import it for the Baballonia application to actually put the data somewhere

You can grab the module from right in VRCFT from the "Module registry" section, or if that doesn't work:

The latest module can be found [here](https://github.com/Project-Babble/Baballonia/releases/)

Just hit the "+" button in the modules tab and select the VRCFaceTracking.Baballonia.zip file to import the module manually

---

Now there should be data flowing to and from ports 9000 and 9001,

if you have:
- a stable camera attachment
- good lighting
- the skills to not hit the cable and [break the mount](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/04168f56ad63004f3543b5fa77abfa74d0c4dd4f/Images/IMG_3696.jpeg)

you should be okay to play with mouth tracking in VRChat or other games! Good luck finding avatars and such with face tracking support!

# Part 2 : Eye tracking
This is where the difficulty comes in, the Quest 3 is proabably the worst headset to add eye tracking to because of the inside of the headset

You will need:
- 3D printed mounts
- A bunch of [electrical components]("put the link here")
- Ability to solder things

## Wiring:
The entire build will look like this:

(You will need two sets of this for both eyes)

<img width="300" height="350" alt="image" src=""/>

To start, glue the IR LEDs in the sockets, then manipulate the anode and cathode of the LEDs around the back of the eye tracking mount to so they don't protrude into where the headset would be, it sould look similar to this:

<img width="200" height="250" alt="image" src=""/>
