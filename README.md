# Quest-3-Full-DIY-Face-Tracking
This is going to be a load of information that will not seem very professional at all, but there is some details that others haven't seemed to share.

I will try to make this a copyable as possible so others can benefit from it

---

## Requirements

This project requires tools and parts that you may need your own money to buy

| Needed parts |
|---|
| 3D printer |
| Spare wires |
| Soldering Iron |
| IR LEDs x6 |
| XIAO ESP32 x2 |
| OV2640 160* camera x2 |
| USB C to USB cables |
| USB Hub |

I need to add some more to this list, it doesn't cover all of the stuff you need to buy

---

# Part 1 : Mouth Tracking
This is going to be the easiest part of the project, you will need:
- A small camera with 100 or more FOV (e.g. a simple [monitor camera](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3682.jpeg))
- A 3D printed mount (found [here](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3687.jpeg))
- Components to connect the camera to the mount (Like [these](https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3685.jpeg))

## Setup:
After printing the mount you may need to sand the inside of the capsule-shaped hole to make sure the headset cameras are not damaged when attaching the mount.

Attach the mount to the headset like this:

<img width="230" height="300" alt="image of Quest 3 Mouth tracking mount" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3688.jpeg" />

You may need to purchase some attachment parts shown here but this is what it will look like assembled:

<img width="250" height="300" alt="image of fully assembled mouth tracking setup" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/b992565ae699784c7e6356d16f035843c315bad0/Images/IMG_3693.jpeg"/>

The way to get the absolute best tracking quality is with even lighting, unless you face a very bright light when playing VR at all times, you need to find a way to get stable lighting onto your mouth so the camera can identify what it's even looking at

Side note: if you have a facial interface that leaves a lot of room in the nose hole, you may have problems with light leaking into the headset lenses which may disrupt your experience, try to get a facial interface that covers the nose like [this one](https://www.amazon.com/AMVR-Compatible-Accessories-Adjustable-Breathable/dp/B0DGGM3GM1/ref=sr_1_1?crid=1RYPFUBPHJBK8&dib=eyJ2IjoiMSJ9.hW2MlPJEolUUYPMRfOHxYbdkm00lOE2zeKS1aAL3eh-Z5p0yc_rGIyWQ2-v9yMaqMivoZMOtvu56Jk4c5KvYl_EkWi8k_BfEaSOklHeL9l3dHPHCoUVeNSpUJGTXNPxX9FK8zdrHUc3US6F6xoO5ajDwW_ojj_-M2ldbX6tsawuJWbeX0RZzABA9Yj2gfPDi9E7RArOCec_iLV0B5_iHML7_C4Bh-A2Fg9IVrttOhl0.JaYG8UCIlrhPl-Kc-g3g1_6F04TAQ3XbIb7or2u40qE&dib_tag=se&keywords=quest%2B3%2Bamvr%2Bfacial%2Binterface&qid=1782839998&sprefix=quest%2B3%2Bamvr%2B%2Caps%2C191&sr=8-1&th=1)

I, for instance, use a reading light that hangs from the screw attaching the camera to the mount and is gripped steadily to the side of the headset:

<img width="250" height="350" alt="reading light attachment example image" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/0ffeb8b2be4e622a1d8fc3c36795f1df40ffecee/Images/IMG_3694.jpeg"/>

Though, I think it would be a lot cleaner if you had a camera without an IR pass-filter so you can put IR LEDs and not look like an idiot with a lamp lighting up your mouth

Pro tip: when aiming the camera, make sure it's as high up as possible in position, the best tracking comes from looking down, or directly at, your mouth. My camera is pointed directly at my mouth and so I've noticed that the nose doesn't really need to be visible just make sure that it can see your whole mouth even when you have it open wide :O

---

After completing the attatchment you can use a long USB cable to connect the camera to your PC - which unfortunately means more cables attached to you - the software you will need is [Baballonia](https://store.steampowered.com/app/4091970/Project_Babble_Baballonia/) and [VRCFT](https://store.steampowered.com/app/3329480/VRCFaceTracking/), which can both be found on [Steam](https://store.steampowered.com/)

VRCFT and Baballonia can be used to get both eye and mouth tracking, with correct set up you can discard VRCFT and end up only using Baballonia.

## Baballonia:
The calibration in Baballonia is not an easy process, unlike the eye tracking, there is no "calibrate" button, sadly you must manually adjust the sliders to make sure your mouth is tracked exactly how it should. For me, it seems that spending a bit of time just tweaking and messing around with the sliders is the most optimal way to get an accurate calibration. I really recommend that you take a look through the values every so often make sure that no expressions are missed when you make movements.

<img width="400" height="400" alt="babble screenshot" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/fbc597dbb1881f99b7f4e8dd7a7a44841ee7aed5/Images/Screenshot%202026-06-30%20095134.png"/>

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
- A bunch of electrical components
- Ability to solder things

## Wiring:
The entire build will look like this:

(You will need two sets of this for both eyes)

<img width="300" height="350" alt="diagram of eye tracking wiring" src=""/>

To start, place the IR LEDs in the sockets, you can glue them if you have trouble keeping them still, then manipulate the wires of the LEDs around the back of the eye tracking mount to so they don't protrude into where the headset would be, it sould look similar to this:

<img width="200" height="250" alt="back of eye tracking mount ring" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/5c245be17ba7700a24eac7f4d2973f8cec591bda/Images/IMG_3742.jpeg"/>

<img width="200" height="250" alt="side view of eye tracking mount ring" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/5c245be17ba7700a24eac7f4d2973f8cec591bda/Images/IMG_3785.jpeg"/> <img width="200" height="250" alt="side view of eye tracking mount ring" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/5c245be17ba7700a24eac7f4d2973f8cec591bda/Images/IMG_3787.jpeg"/>

---------^ Front ^ ---------------------- ^ Back ^-----------------------------------

p.s. it might be a good idea to test that the IR LEDs actually are emmiting before permanently putting them on

---

Group up all of the wires (e.g. with tape) and then run them through under the facial interface. Make sure to [wrap up the camera ribbon](https://docs.eyetrackvr.dev/how_to_build/preparing_cameras) with something like electrical tape to insure no damamge will occur when bending the ribbon.

You must remove the camera already on the ESP32 and replace it with the longer one, you can refer back to the [EyeTrackVR](https://docs.eyetrackvr.dev/how_to_build/preparing_xiao) docs for instructions on how to do that

## Firmware
Use the EyeTrackVR firmware flasher that can be found [here](https://docs.eyetrackvr.dev/firmware_guide/firmware)

I'm not writing another essay on firmware flashing just look at the website

---

But I will say that it is very important to have a cable that actually transfers data. If you have the exact same model of ESP32 that I give, you should be able to plug in the camera and flash the firmware without pressing any buttons.

## Setup
Once you have confirmed that all the wires can exit through under the facial interface safely you can remove the rings and solder the wires to ESP32 and attach the new camera like so:

<img width="200" height="250" alt="image of wires soldered to the ESP32" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/10aaaa6c0bf654240fe33df7471d8cad4200e038/Images/IMG_3820.jpeg"/>

Use the 3D printed side mount for holding the ESP32:

<img width="200" height="250" alt="image of a secured ESP32 in the mount" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/359e55f03d04791d1b2d4702b33cf48ca04f024b/Images/IMG_3790.jpeg"/>

Once the wiring is done and the whole setup is secured it will look something like this:

<img width="200" height="250" alt="image of full eye tracking and mouth tracking attachment" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/bf409a12c2013cf1899d72392b650e8b0d70f566/Images/IMG_3789.jpeg"/>

## USB Wiring
There is two USB cables from each of the eyes (3 cables if doing mouth tracking) you will need the USB hub attached to the headset somewhere to connect multiple USBs to your PC, for example my setup looks like this:

<img width="200" height="250" alt="image of usb hub on back of headset with cables going downward" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/359e55f03d04791d1b2d4702b33cf48ca04f024b/Images/IMG_3807.jpeg"/>

## Baballonia Guide
Once the cameras are set up with the proper firmware, you can send the feed to Baballonia

<img width="200" height="250" alt="image of baballonia with both eyes and mouth cam active" src="https://github.com/Thinkkidcrown/Quest-3-Full-DIY-Face-Tracking/blob/e167e5ea1d85e5df1671738fc47dd8d7c18539af/Images/Screenshot%202026-07-11%20115112.png"/>

as shown [here](https://docs.eyetrackvr.dev/software_guide/eyetrackvr_app_guide) it is a good idea to make sure the camera has the best view possible to insure quality tracking

Now hit the calibrate button and follow the steps, sadly we have to adjust some more sliders in the calibration tab (this is only for those on the new test branch to get eye expressions)

## ETVR App Guide
Yea no, I'm not writing a guide for this, their app is really bad
just look [here](https://docs.eyetrackvr.dev/software_guide/eyetrackvr_app_guide) if you really need to use ETVR, otherwise I *strongly* suggest Baballonia

# Conclusion
There has been changes to some of the mounts compared to the images so don't worry if yours doesn't match it exactly

This should be everything you need for full face tracking! If you have any questions or suggestions to add to this readme, then DM me on Discord: Thinkkidcrown
