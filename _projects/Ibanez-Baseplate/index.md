---
layout: post
title: Ibanez TS9 Guitar Pedal Bottom Plate
description: • Designed and prototyped a 3D-printed guitar pedal baseplate in SolidWorks, integrating reinforced screw tab contacts, a retaining hook, and alignment features to address 3 identified failure modes • Conducted root-cause failure analysis (RCFA) of competitor baseplate designs using customer photos and reviews to identify failure modes and stress concentrations in design features • Performed static structural finite element analysis (FEA) in ANSYS, demonstrating an 87.3% reduction in predicted peak tensile stress relative to reconstructed competitor design under equivalent loading conditions

skills: 
  - FDM 3D Printing
  - SolidWorks
  - ANSYS
  - Bambu Slicer
  - SpaceClaim
  - R&D

main-image: /images/Ibanez-Cover-IMG.jpg
---

---
## Background
{% include image-gallery.html images="Etsy-Ibanez-(1).jpg, Etsy-Review.jpg" height="450" %}
A guitar pedal bottom plate is a guitar pedal accessory that covers the pedal's original bottom surface (which is non-uniform and has rubber backing) and creates a smooth plastic surface that Velcro can strongly adhere to. This project was inspired by several pre-existing versions of this product on listed across Etsy. I read customer reviews reporting product failure in common locations and began by conducting root-cause failure analysis (RCFA) of these designs. The immediate cause was pulling the pedal, with the attached bottom plate, off of the pedalboard, the root cause was the screw tabs failing from the pulling forces, and the contributing causes were the thickness of the screw tabs and lack of lower plate restraint. My mission was to address these causes through design so it could be taken on and off the pedalboard repeatedly without failing or plastically deforming. My biggest challenge was that this guitar pedal only had 2 backplate screws located on the top corners.
<br>
## Feature 1 - Screw Tabs
{% include image-gallery.html images="Ibanez-Sketch.jpg, Ibanez-2.5.jpg" height="450" %}
After measuring the pedal chassis and creating the base geometry, I began by improving the screw contact tabs first. My goal was to improve tab strength without compromising the thread engagement. My first attempt simply increased the thickness of the feature, however, in testing, the tabs plastically deformed around the screw head after pulling the pedal off. My best next move was to determine the thickest tab spacing that maintained a strong thread engagement. To test values, I printed O-ring spacers of heights ranging from 0.8 mm - 2 mm in 0.2 mm increments to match my layer height. I determined 1.6 mm was the thickest spacer that allowed for solid thread engagement. In this iteration, I was able to create a tab that did not deform to the screw head after several removals. 
{% include image-gallery.html images="Ibanez-3.jpg, Ibanez-Feature-3.jpg" height="400" %}
Afterwards, I noticed that the floating tabs would behave as cantilevers. I needed supporting material to wrap around the tab so I added wall supports that connected the hovering areas to the flat back. A modeling mistake that only appeared after printing was making the screw tab sketch too thin at the sections nearest to the screw hole. This meant the wall thickness at those points were thinner than the 0.4 mm nozzle preventing the printer from extruding which left gaps. The solution is to extend the 8 mm dimensions, however, the remaining wall was strong enough in practice. This created tabs that were no longer deforming during use, but still required me to restrain the loose bottom side.  
<br>
## Feature 2 - Retaining Hook
{% include image-gallery.html images="Ibanez-Pedal-Constaints.jpg" height="450" %}
My next feature needed to address the lower segment of the baseplate. Without any other tapped holes, I could not reutilize the north end tab feature and the 2 screws alone were not enough to secure the backplate. By removing the 9V battery cover, it gave me access to a cavity with chassis features I could utilize. I noticed a lip on the bottom side and began designing a complementary retaining hook. 
{% include image-gallery.html images="Ibanez-2.6.jpg" height="450" %}
I created 3 separate sketches to behave as parameters I can change to tune the fit. The *Hook Base* defined the inward clearance from the chassis perimeter, the *Hook Latch* defined the depth the latch would engage at, and the *Hook Spacer* defined the clearance between the hook and the chassis lip. Through a couple iterations, I tuned the fit of hook to pivot and then catch, making it so the plate can only insert or withdraw when at a 45° angle relative to the lip. This added an extra layer of security so the plate could not accidentally come off under normal use. The result was a load bearing feature that lessened the strain on the screw tabs fully securing the baseplate to the pedal chassis. 
{% include image-gallery.html images="Ibanez-2.jpg, Ibanez-Fitting-(1).jpg" height="400" %}
<br>
## Feature 3 - Alignment Features
To ensure the lower section resisted all forces, I had to create a feature that opposed forces in the lateral direction. I added a symmetrical alignment feature that fit to the inner chassis wall which aided in alignment when inserting and prevented yaw. This finalized my first revision of the design.
{% include image-gallery.html images="Ibanez-Fitting-(2).jpg" height="450" %}
<br>
## ANSYS Static Structural Finite Element Analysis (FEA)
My goal 
## Completed Baseplate
{% include image-gallery.html images="Ibanez-1.jpg" height="600" %}
{% include image-gallery.html images="Ibanez-Installed.jpg, Finished-Pedalboard.jpg" height="400" %}
<br>
<iframe width="560" height="315" src="https://www.youtube.com/embed/80hIAUydWEk" title="Ibanez TS9 Bottom Plate" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen style="display: block; margin: 0 auto; border-radius: 12px; max-width: 100%;"> </iframe>




