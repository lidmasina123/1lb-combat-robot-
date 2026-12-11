---
title: "zagitis 1lb"
github: "https://github.com/lidmasina123/1lb-combat-robot-"
description: "A 1lb combat robot with an extremely powerful drive system and a spinning disk mounted on the end of an articulating arm, designed to attack opponents from above and target their top armor, which is often the weakest area of a combat robot."
created_at: "2026-11-09"
total_time: "38h 24m"
---

### Repository cleanup and wiring diagram

This session, I cleaned up my repository by adding the source files and making a wiring diagram.

I probably made the wiring diagram the hard way I created it in CAD using sketches and extrusions instead of a dedicated wiring tool

<img width="642" height="445" alt="Screenshot 2026-11-09 232810" src="https://fabricate.hackclub-assets.com/c7fcf9c130a1b14b263826d88e80e2ec780478995e8de7a00f2a60495aa76453/image-png/9b8ebae9-d1bf-415c-9e13-091b13b409a3.png" />

# November 9, 2026: all brushles
<!-- fabricate:entry 2531 -->

I decided to make the robot fully brushless. This meant that the arm motor also had to be brushless.

For the arm, I used a 1204 brushless motor coupled to a 16 mm planetary gearbox. I have used this motor in some of my previous robots, so I know it is reliable and should provide enough power for the arm.

![](https://fabricate.hackclub-assets.com/ad5b395262127db6504617c5d7ef749ebca6b42d82280cdaecfb234134aaeb2c/image-png/Screenshot%202026-11-09%20232451.png)

**Total time spent: 1h**

# November 9, 2026 (entry 2): ading the deteils
<!-- fabricate:entry 2530 -->

This session, I created dedicated space for the wiring, added bearings to the arm's gear mechanism to improve support and reduce friction, and integrated the power switch into the overall design.

![](https://fabricate.hackclub-assets.com/374b28ff2fd51ee704ccd0bfe0ba8f1907ca85df90e083a84e55d193ea4372d3/image-png/Screenshot%202026-11-09%20232016.png)

**Total time spent: 54m**

# November 9, 2026 (entry 3): ground game
<!-- fabricate:entry 2529 -->

Now I made the front configuration for horizontal spinners. This is known as a beiline.

The purpose of this design is to absorb hits from horizontal weapons

![](https://fabricate.hackclub-assets.com/a0d3abc08a6d0c74631565874e26ce2d1653cfbf826767505377ae269dbdef2c/image-png/Screenshot%202026-11-09%20231900.png)

**Total time spent: 1h**

# ground game

**Time spent:** 0.8h

Now I made the front configuration for horizontal spinners. This is known as a beiline.

The purpose of this design is to absorb hits from horizontal weapons

# November 9, 2026 (entry 4): topplates and electronics
<!-- fabricate:entry 2527 -->

This session, I designed the top plates and installed the electronics. The top plates will be manufactured from carbon fibre, but are shown as transparent in the CAD model to make the internal components easier to see.

![](https://fabricate.hackclub-assets.com/5a6c6be22f3cac1562452b213ea700a748414b62f0f3da1d9deaed8eb5156252/image-png/Screenshot%202026-11-09%20231641.png)

**Total time spent: 42m**

# November 9, 2026 (entry 5): chasis
<!-- fabricate:entry 2526 -->

I decided to make the robot wider and shorter. This should make it easier to control opponents and reduce the number of angles where I do not have the advantage. The robot is now mainly made from TPU for the front and armor sections, while the drive pods are made from PA12-CF.

I chose PA12-CF for the drive pods because they need to be stiff and rigid. A softer material could flex and cause the drivetrain to bind or lose efficiency.

![](https://fabricate.hackclub-assets.com/a6c86f73907e9dfc44c94a88b482fa7cb877f90ce7b3601f104b9ebb99c5b5cc/image-png/Screenshot%202026-11-09%20231308.png)
![](https://fabricate.hackclub-assets.com/09e512122ea4ba30c28fb2d1be874089cf47763c028644051eefb315198dce0a/image-png/Screenshot%202026-11-09%20231317.png)

**Total time spent: 2h 18m**

# November 9, 2026 (entry 6): more driwe
<!-- fabricate:entry 2525 -->

This session, I focused on designing the drive pods to be removable and interchangeable, allowing for easier maintenance, quicker repairs, and simpler replacements when needed.

![](https://fabricate.hackclub-assets.com/64d437d0ede568dffc67b03d8dce9e9b7bd50d595191517169f9f08dda33f058/image-png/image.png)

**Total time spent: 1h**

# the driwe

**Time spent:** 2.5h

With as much power as the Blitz Lite motors provide, the biggest limitation would likely be traction. Many hammersaw robots use four-wheel drive to improve traction and control. The Blitz Lites also have far more power than a typical 1 lb robot needs, and they are a bit expensive for my budget.

Because of this, I started looking for other solutions that would provide strong drive power while remaining lightweight and making a 4WD setup easy to implement.

After a lot of research, I found the Repeat Robotics Tangent Drive Motor, which fit all of my requirements. It has around 15% more stator volume than the Blitz Lite while weighing less than one-third as much. Since it does not use a gearbox and instead relies on the wheel diameter for reduction, it is both lighter and mechanically simpler. After selecting the motors, I started implementing them into the design. This is my first version of integrating the motors

I also changed the battery to a Tattu 450mAh 4S 75C 14.8V pack since I already have one available.

In addition, I switched back to a larger weapon motor and changed the weapon to a grinding disk. This should be more effective against metal armor, and since I already have a 70 mm grinding disk, there is no need to order a custom weapon

<img width="647" height="446" alt="Screenshot 2026-11-09 224319" src="https://fabricate.hackclub-assets.com/4ba4ce959272ee35d322a3cbd888fd998b413463610d3250daef03bcfbec1d24/image-png/cb4cd428-99aa-4993-afb8-ff321b2ff40e.png" />

<img width="640" height="353" alt="Screenshot 2026-11-09 224324" src="https://fabricate.hackclub-assets.com/a359c6a13244dab4b26eb04507a2d1205e5b2b95e4750966028146ddb9aac781/image-png/02023f1d-b90f-463e-8ddd-4ef500968a5e.png" />

# November 9, 2026 (entry 7): ADDISHONS TO THE ARM
<!-- fabricate:entry 2522 -->

I reinforced the arm by adding a connecting spacer, which should improve its strength and rigidity.

I also improved the arm limiter by attaching it directly to the arm. This design looks cleaner and should function more reliably.

![](https://fabricate.hackclub-assets.com/7d01b83265f7420d8def51557db3d8eaba8a646cb7a9d7a99cb0e83039809026/image-png/Screenshot%202026-11-09%20224115.png)
![](https://fabricate.hackclub-assets.com/de6d5bbdf44a0ba992edbd1d7f12a8ad1813f5c18ef401158bbd70d377052fe8/image-png/image.png)

**Total time spent: 30m**

# November 9, 2026 (entry 8): screw swich
<!-- fabricate:entry 2521 -->

Instead of buying a screw switch, I designed my own. It uses two M3 heat-set inserts that are 3 mm long and an M3 screw. When the screw is tightened, it makes electrical contact and turns the robot on.

I chose to use a screw switch because it is better suited for combat robots than a traditional rocker switch. Screw switches can handle higher currents and are generally more resistant to impacts, making them more reliable in a combat environment.

![](https://fabricate.hackclub-assets.com/bcccd23b46758ffd372dfc266aa7822b2475ee1cbd24db404481cbe55839efe8/image-png/Screenshot%202026-11-09%20224031.png)
![](https://fabricate.hackclub-assets.com/39e41b7c5469c486ed2c782735df99974af5d5fd26437ec200bfed37e9007e60/image-png/Screenshot%202026-11-09%20224037.png)

**Total time spent: 1h**

# November 9, 2026 (entry 9): changing the driwe
<!-- fabricate:entry 2519 -->

I did some research for my other robot and found that the Just Cuz Robotics Blitz Lite motors were better suited for the drive system. They have better support, a larger output shaft, and more torque due to their larger gear reduction. Since they weigh about the same and cost roughly the same as my previous choice, I decided to use the Blitz Lite motors instead

I also made some changes to the robots armor. I decided to make the main body from nylon because of its rigidity and durability. In addition, I added TPU side armor to help absorb impacts from the sides

![](https://fabricate.hackclub-assets.com/451b4ebb25061367372ec50bd2aae5c58b4fcd9ad9eda572caf3d138903de454/image-png/Screenshot%202026-11-09%20223809.png)
![](https://fabricate.hackclub-assets.com/830ec006dedba2586cb7234a0f65a8b283b6f71f7367fce45511346d83e20031/image-png/Screenshot%202026-11-09%20223815.png)

**Total time spent: 1h 30m**

# November 9, 2026 (entry 10): REENFORCING THE ARM
<!-- fabricate:entry 2518 -->

I was looking at some other hammersaw robots and noticed that many of them use double-sided support for their weapon assembly. I thought that mounting the weapon motor on both sides would make the design more durable, so I redesigned the weapon mount the other side is supported by a 2by9bu5 flanged bearing

This change also allowed me to create a more symmetrical robot and use thicker gears, which should improve the strength and reliability of the weapon system.

![](https://fabricate.hackclub-assets.com/4a78cab95eddee754015bb67f1190a8641258e90fd2a3be6e5348da81b90f06b/image-png/Screenshot%202026-11-09%20223721.png)

**Total time spent: 1h 30m**

# November 9, 2026 (entry 11): final tuches
<!-- fabricate:entry 2517 -->

I added the top plates, screw holes, and chamfers where needed Then I consider the robot finished. Here are some final renders of the completed design.

![](https://fabricate.hackclub-assets.com/d4268e17d0e0ac22386aa89c7dc20e96a2697eb161005d07d810352e2f8d29bc/image-png/Screenshot%202026-11-09%20223617.png)
![](https://fabricate.hackclub-assets.com/088fafd060b2b377ae4e66e49a4d33e262a396f3490f22d796c39d69739da7f5/image-png/Screenshot%202026-11-09%20223622.png)

**Total time spent: 48m**

# November 9, 2026 (entry 12): the arm mecanism
<!-- fabricate:entry 2513 -->

Learned how to design gears and calculate gear reductions, then incorporated a 2.2:1 reduction into the arm mechanism. Completed the full arm assembly and its mechanical design.

![](https://fabricate.hackclub-assets.com/83650fcf4947185a064bde8468842f8de7cf900947712a685e4353be8da62d98/image-png/Screenshot%202026-11-09%20222625.png)
![](https://fabricate.hackclub-assets.com/1616ca87671f52b8c056f9969ea3e45bb1321c41975646563132b32d61a4119e/image-png/Screenshot%202026-11-09%20222630.png)
![](https://fabricate.hackclub-assets.com/7ed5868b0dba5fdbaf58b539785c684adb16f69c31b3bbdfc5c746f70b1547fe/image-png/Screenshot%202026-11-09%20222636.png)

**Total time spent: 1h 30m**

# November 9, 2026 (entry 13): starting to cad the robot
<!-- fabricate:entry 2512 -->

Continued with the initial CAD design, laying out the frame, adding the forks, positioning the drive motors, and designing the first version of the bottom plate.

![](https://fabricate.hackclub-assets.com/e6710e21e92135de8513942653468c4adb0839ee90f9e2a22c08373d40802a02/image-png/image.png)

**Total time spent: 1h 36m**

# November 9, 2026 (entry 14): resharching the electronics and puting them in cad
<!-- fabricate:entry 2511 -->

I found that the best drive motors for my robot would be the Repeat Robotics Compact 1806 22mm Brushless Planetary Motors because I need a lot of drive power to push opponents around the arena.

https://palmbeachbots.com/products/repeat-robotics-compact-1806-22mm-brushless-planetary-motor-beetle-drive

For the battery, I am going to use a GAONENG GNB LiHV 4S 15.2V 380mAh 90C XT30 LiPo battery.

https://www.gaoneng.shop/products/gaoneng-gnb-lihv-4s-15-2v-380mah-90c-xt30-lipo-battery

For the saw, I am going to use an Axisflying 2207.5 brushless motor. It has a very good power-to-weight ratio.

https://www.aliexpress.com/item/1005006344056844.html

For the arm, I am going to use a Micro 16mm 16GA-050 Metal Gearbox Motor (336 RPM) because I already have this motor at home.

https://www.aliexpress.com/item/1005005905317146.html

For the arm ESC, I am going to use a 20A bidirectional brushed ESC with brake functionality because I already have one available.

https://www.aliexpress.com/item/1005008085017227.html

For the saw ESC, I am going to use a PBB Edition Ready to Sky 35A Brushless ESC. I already have a similar ESC available.

https://palmbeachbots.com/products/ready-to-sky-35a-brushless-esc-with-3-5mm-bullet-connectors

For the drive ESC, I am planning to use the Repeat Robotics Dual AM32 ESC.

https://palmbeachbots.com/products/repeat-robotics-am32-dual-brushless-drive-esc-with-bec

For the receiver and transmitter, I am going to use a FlySky FS-i6 because I already own one.

https://www.aliexpress.com/item/1005012028909932.html

Researching and selecting all of these components took approximately 2 hours.

Finding and Creating CAD Models

Next, I started finding or creating CAD models for all of the components.

I found CAD models for the saw motor and drive motor:

https://grabcad.com/library/pacer-2207-v2-motor-2

https://grabcad.com/library/repeat-drive-compact-1

However, I had to design the arm motor model myself.



I was also able to find CAD models for some of the electronics:

https://grabcad.com/library/repeat-am32-dual-brushless-drive-esc-1

https://grabcad.com/library/fs2a-radio-receiver-afhds-2a-protocol-1

I designed the battery model myself.

Finding CAD files and creating the missing models took approximately 1.5 hours.

then i started the robots cad proces first step was arange the motors and electronics

 it took several tries but i settled on this beacase everything is very compact

this took 1h

![](https://fabricate.hackclub-assets.com/a66e8b739ec9b9dd7c435501b8c1cf3d1ad16583b057ad3441c13f9dee935be7/image-png/Screenshot%202026-11-09%20222201.png)
![](https://fabricate.hackclub-assets.com/6c9d57af2d3199157baaa7775b80ae272cd3381aedd7bfcc4d2870c5dee410e9/image-png/Screenshot%202026-11-09%20222206.png)

**Total time spent: 4h 12m**

# November 9, 2026 (entry 15): rear armot mootor guard and hamersaw
<!-- fabricate:entry 2514 -->

Added rear armour and a protective guard to prevent debris or opponents from getting into the motor. Switched to a Repeat Robotics 2004 motor to help reduce weight, as the robot was starting to look overweight.

Researched other hammersaw weapon designs and noticed that many use aggressive attack angles and incorporate a tooth into the counterweight. Based on these observations, I designed and manufactured my own blade, weighing 20 g. Including the motor mounting plate and screws, the complete assembly should weigh approximately 40 g.

Also added a mechanical stop to the arm to prevent the weapon from hitting the ground.

![](https://fabricate.hackclub-assets.com/af16f3256ce6ab7599f8392414f04b6293e9fbaddaeb4810c82bd468b7e5d6e1/image-png/Screenshot%202026-11-09%20223045.png)
![](https://fabricate.hackclub-assets.com/a66cd1dea5fb588104eb2f05e35201a5c4f40c0f9e374a65a7d26604aa804d77/image-png/Screenshot%202026-11-09%20223053.png)
![](https://fabricate.hackclub-assets.com/fe161f44da7b63e94255174aeecec67f2c98f72d115d109ebb6457cf5e6928e4/image-png/Screenshot%202026-11-09%20223105.png)
![](https://fabricate.hackclub-assets.com/e3cfa359f5804acf3d64d07f7e723574648607a98b6461ab8dd8b08e08e2ff4a/image-png/Screenshot%202026-11-09%20223109.png)
![](https://fabricate.hackclub-assets.com/9314a57af0f5fb4f1fd8d99f2f73d84f4c538550ac88682134338139b13ab1e4/image-png/Screenshot%202026-11-09%20223114.png)

**Total time spent: 2h 18m**

# November 9, 2026 (entry 16): wheels
<!-- fabricate:entry 2515 -->

i decided to make custom silicone wheels to mount the wheels to the motor i am going to use custom aluminum wheel hub atached to a tpu wheel for absorbing hits

![](https://fabricate.hackclub-assets.com/82028fa1bb5bcf12c986395f758106a436fe525ae26e35fb2d6fcdd9ac3224db/image-png/Screenshot%202026-11-09%20223342.png)
![](https://fabricate.hackclub-assets.com/1b08840eb8b0e8442c30ebfd3cb89a1c5eea40d8c55ba91e94ed3226979d0487/image-png/Screenshot%202026-11-09%20223345.png)
![](https://fabricate.hackclub-assets.com/52547fc68f93d646dfc6cc3bc74139c2ccfe68f8b2dc7772a32f745aec93bb79/image-png/Screenshot%202026-11-09%20223350.png)

**Total time spent: 1h 18m**

# November 9, 2026 (entry 17): forks
<!-- fabricate:entry 2516 -->

I restricted the fork movement so they can't get stuck underneath the robot.

I also added a fork in the middle. The idea is that when I drive head-on into an eggbeater spinner, the fork will deflect the weapon and hopefully cause it to stall.

Finally, I reinforced the fork mounts with fillets to make them stronger and reduce stress concentrations around the joints.

![](https://fabricate.hackclub-assets.com/fee25f5ece9d53318e2bb31b52c752a9b2dce7c17b54783802c6c0ac128d89f6/image-png/Screenshot%202026-11-09%20223525.png)
![](https://fabricate.hackclub-assets.com/fae6956c538e40e3b7e9d16cd29e5565c711de68d22fa8e1dd7fba29ca357f88/image-png/Screenshot%202026-11-09%20223530.png)

**Total time spent: 1h**

# November 9, 2026 (entry 18): forks
<!-- fabricate:entry 2520 -->

I designed several different fork options for the robot. One set is made from steel and has a rounded shape that is better suited for deflecting drum and eggbeater weapons. I also designed normal fork design with weight-reduction pockets, allowing it to be manufactured from steel while still keeping the weight low. steel alows the forks to remain sharper for longer

![](https://fabricate.hackclub-assets.com/78061991f12e6565bdadf378f5a95ecfa70f6196af824d268a97d66b2ebda02d/image-png/Screenshot%202026-11-09%20223913.png)
![](https://fabricate.hackclub-assets.com/1fd6deaba11977ab776247d27ad8a09d5a5ee4e2bdcc8435149f8aa219ba4e32/image-png/image.png)

**Total time spent: 30m**

# November 9, 2026 (entry 19): the redizein driwe
<!-- fabricate:entry 2523 -->

With as much power as the Blitz Lite motors provide, the biggest limitation would likely be traction. Many hammersaw robots use four-wheel drive to improve traction and control. The Blitz Lites also have far more power than a typical 1 lb robot needs, and they are a bit expensive for my budget.

Because of this, I started looking for other solutions that would provide strong drive power while remaining lightweight and making a 4WD setup easy to implement.

After a lot of research, I found the Repeat Robotics Tangent Drive Motor, which fit all of my requirements. It has around 15% more stator volume than the Blitz Lite while weighing less than one-third as much. Since it does not use a gearbox and instead relies on the wheel diameter for reduction, it is both lighter and mechanically simpler. After selecting the motors, I started implementing them into the design. This is my first version of integrating the motors

I also changed the battery to a Tattu 450mAh 4S 75C 14.8V pack since I already have one available.

In addition, I switched back to a larger weapon motor and changed the weapon to a grinding disk. This should be more effective against metal armor, and since I already have a 70 mm grinding disk, there is no need to order a custom weapon

![](https://fabricate.hackclub-assets.com/4ba4ce959272ee35d322a3cbd888fd998b413463610d3250daef03bcfbec1d24/image-png/Screenshot%202026-11-09%20224319.png)
![](https://fabricate.hackclub-assets.com/a359c6a13244dab4b26eb04507a2d1205e5b2b95e4750966028146ddb9aac781/image-png/Screenshot%202026-11-09%20224324.png)

**Total time spent: 2h 30m**

# November 9, 2026 (entry 20): wheels
<!-- fabricate:entry 2528 -->

This session, I designed the wheels. They are very similar to the previous version, but they will now run on 4×8×3 mm bearings.

For traction, I am using 20A silicone because it is easily available to me and should provide good grip

![](https://fabricate.hackclub-assets.com/351f311dc24a0ab3ae793f25ea84797e40f94f7249f0941aae8367d1329d8650/image-png/Screenshot%202026-11-09%20231753.png)

**Total time spent: 54m**

# November 9, 2026 (entry 21): wiering diagram
<!-- fabricate:entry 2533 -->

This session, I cleaned up my repository by adding the source files and making a wiring diagram.

I probably made the wiring diagram the hard way I created it in CAD using sketches and extrusions instead of a dedicated wiring tool

![](https://fabricate.hackclub-assets.com/c7fcf9c130a1b14b263826d88e80e2ec780478995e8de7a00f2a60495aa76453/image-png/Screenshot%202026-11-09%20232810.png)

**Total time spent: 1h**

# December 3, 2026: wheels
<!-- fabricate:entry 4487 -->

i discovered that the silicone coud yust slip of so i aded  riges 

And i adet countersunks to the driwe motor mount holes so they are flush and dont interfier with wheels

![](https://fabricate.hackclub-assets.com/53b9dfa983363edb521c9fa4e1a11a83cf3ab52101d971f9dd931aca789a872a/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20093503.png)
![](https://fabricate.hackclub-assets.com/079fa770402587a08edae7e68a7da38dbf90197ca9258f01b7151f456f510129/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20093856.png)

**Total time spent: 42m**

# December 3, 2026 (entry 2): gears and printing
<!-- fabricate:entry 4488 -->

made the arm gears to fit my bearings   and adet chamfers for smother fiting

then i started to print everything  the parts were printed from petg as that is what i had and this is a prototype

![](https://fabricate.hackclub-assets.com/7e2fc5858bb24ae7f6a7177398d20970c0a6b889dc937019aa71a1d1d71a9597/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20094431.png)
![](https://fabricate.hackclub-assets.com/8709a2b404fda15557058ed626f0b57b1f0831729e47c88f0650afb1812bed43/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20095827.png)

**Total time spent: 1h**

# December 11, 2026: fitment
<!-- fabricate:entry 5898 -->

after printing it was aperant that there where some tolerance isues   so i fixed them the arm motor fitment and i also changed up the wheel desing  now it susez  hyroid infill to atach silicone 
 then i rinted everything out

![](https://fabricate.hackclub-assets.com/ebcc51bacdaa5f1462572e6d10b84f6e76474d0ff8dce45fa4048da2c8ad43f8/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-11%20135247.png)
![](https://fabricate.hackclub-assets.com/0b73894a2fe8e06162a86d0a9bea0aa8a011ab96aa468950090637f670b7b8ca/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-11%20135313.png)

**Total time spent: 2h**

# December 11, 2026 (entry 2): asembaling
<!-- fabricate:entry 5899 -->

first i cast the theels  frm 10A 2 part silicone   unfotunetley i had silicone for only one pair but i haad some other wheels from other bots that fit for the other side 

then i asembeled the   most of the chasis

![](https://fabricate.hackclub-assets.com/e018376a0971cc19ca17c2fdaa4b19ba65d90a455c5d1b6a6d55e1ec92406fc3/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35%20%281%29.jpeg)
![](https://fabricate.hackclub-assets.com/b8eda201e7232613fd6fc434e4bb210ea139885281dd7223ec948739e1ed8b01/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35.jpeg)

**Total time spent: 2h**

# December 11, 2026 (entry 3): solthering
<!-- fabricate:entry 5901 -->

now   i sothered every  thing it was a fairy long proces sine the original motor wiers where too sort and  one of my  recivers was dead  but i got it working    i also atachead the spining dysk at the end of the arm

![](https://fabricate.hackclub-assets.com/ecc060c50ebc9f862f677ece4ab7040794d942d5cacbcf031fbcd5261a112cb7/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35%20%282%29.jpeg)

**Total time spent: 2h 12m**

# December 11, 2026 (entry 4): finishing
<!-- fabricate:entry 5902 -->

now i finised the  whole bot   organized the wiers atached the front put in the bateryuy 

and it worked all systems were funcchonal and it was driwing 

there ase some  upgrades planed  
1 more space for wiers   
2 cast the other wheels 
3 get better materials to print it out from 

but theze are upgrades for the future  and whith this i call it built

![](https://fabricate.hackclub-assets.com/46039da574b290dcd3618a0464d16314e4a6f35f91dc0907a295437c378aa93d/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35%20%283%29.jpeg)
![](https://fabricate.hackclub-assets.com/c32023f42736426592772d9743a696bff4dc78831546378187488be4e2c1795f/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35%20%284%29.jpeg)
![](https://fabricate.hackclub-assets.com/679419034576e009f5a7dc61269d04be8fef226d20c898786b761b6893a89366/image-jpeg/WhatsApp%20Image%202026-12-11%20at%2013.48.35%20%285%29.jpeg)
![](https://fabricate.hackclub-assets.com/5676e330ca1f64588235b07147289d29202ce1fa84189600e7b400e6781e42b4/video-mp4/WhatsApp%20Video%202026-12-11%20at%2013.48.35.mp4)

**Total time spent: 1h 30m**

# resharching the electronics and puting them in cad

**Time spent:** 4.5h

I found that the best drive motors for my robot would be the Repeat Robotics Compact 1806 22mm Brushless Planetary Motors because I need a lot of drive power to push opponents around the arena.

https://palmbeachbots.com/products/repeat-robotics-compact-1806-22mm-brushless-planetary-motor-beetle-drive

For the battery, I am going to use a GAONENG GNB LiHV 4S 15.2V 380mAh 90C XT30 LiPo battery.

https://www.gaoneng.shop/products/gaoneng-gnb-lihv-4s-15-2v-380mah-90c-xt30-lipo-battery

For the saw, I am going to use an Axisflying 2207.5 brushless motor. It has a very good power-to-weight ratio.

https://www.aliexpress.com/item/1005006344056844.html

For the arm, I am going to use a Micro 16mm 16GA-050 Metal Gearbox Motor (336 RPM) because I already have this motor at home.

https://www.aliexpress.com/item/1005005905317146.html

For the arm ESC, I am going to use a 20A bidirectional brushed ESC with brake functionality because I already have one available.

https://www.aliexpress.com/item/1005008085017227.html

For the saw ESC, I am going to use a PBB Edition Ready to Sky 35A Brushless ESC. I already have a similar ESC available.

https://palmbeachbots.com/products/ready-to-sky-35a-brushless-esc-with-3-5mm-bullet-connectors

For the drive ESC, I am planning to use the Repeat Robotics Dual AM32 ESC.

https://palmbeachbots.com/products/repeat-robotics-am32-dual-brushless-drive-esc-with-bec

For the receiver and transmitter, I am going to use a FlySky FS-i6 because I already own one.

https://www.aliexpress.com/item/1005012028909932.html

Researching and selecting all of these components took approximately 2 hours.

Finding and Creating CAD Models

Next, I started finding or creating CAD models for all of the components.

I found CAD models for the saw motor and drive motor:

https://grabcad.com/library/pacer-2207-v2-motor-2

https://grabcad.com/library/repeat-drive-compact-1

However, I had to design the arm motor model myself.

Screenshot 2026-06-13 021857

I was also able to find CAD models for some of the electronics:

https://grabcad.com/library/repeat-am32-dual-brushless-drive-esc-1

https://grabcad.com/library/fs2a-radio-receiver-afhds-2a-protocol-1

I designed the battery model myself.

Finding CAD files and creating the missing models took approximately 1.5 hours.

then i started the robots cad proces first step was arange the motors and electronics

it took several tries but i settled on this beacase everything is very compact

this took 1h

<img width="614" height="628" alt="Screenshot 2026-11-09 222206" src="https://fabricate.hackclub-assets.com/6c9d57af2d3199157baaa7775b80ae272cd3381aedd7bfcc4d2870c5dee410e9/image-png/366d86a5-29ed-43c0-9efd-d72255ef0045.png" />
<img width="672" height="519" alt="Screenshot 2026-11-09 222201" src="https://fabricate.hackclub-assets.com/a66e8b739ec9b9dd7c435501b8c1cf3d1ad16583b057ad3441c13f9dee935be7/image-png/41c9ec6f-1e94-4100-9ddc-7e034c75a7bc.png" />

## Undated notes

### Started zagitis 1lb
