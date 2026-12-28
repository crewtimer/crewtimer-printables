# AIDA UHD-NDI3-X30 Camera Parts

Printable mounting and weather protection parts for the AIDA UHD-NDI3-X30 camera.

<img src="images/AidaCameraMounted.jpg" alt="AIDA camera in the printed rain shield, mounted on a tripod" width="500">

> [!NOTE]
> These parts are designed for the AIDA UHD-NDI3-X30. The camera needs to be rotated 90 degrees from its normal orientation because of its rolling shutter, which then exposes the image one column at a time.  As a result, the finish line is a single exposure from top to bottom.
> 
> The U bracket has an Arca-compatible mount, which allows the camera to be mounted in this rotated position.

## Parts

| Part | Description | Print | Source |
| --- | --- | --- | --- |
| AIDA right angle bracket | U bracket with an Arca-compatible mount for mounting the camera rotated 90 degrees | [STL](AidaRightAngleArcaU.stl) | [Fusion](AidaRightAngleArcaU.f3d) |
| AIDA rain shield | Two-piece rain shield that fits the U bracket | [STL](AidaRainCoverUBracket.stl) | [Fusion](AidaRainCoverUBracket.f3z) |
| Polarizing filter receiver | Threaded ring that adds a 67 mm polarizing filter to the front of the camera | [STL](Polarizing%20Filter%20Receiver.stl) | [Fusion](Polarizing%20Filter%20Receiver.f3d) |

STL dimensions are in millimeters.

## AIDA right angle bracket

![U-shaped AIDA right angle bracket](images/AidaRightAngleArcaU.png)

The following slicer settings are recommended for stiffness and strength:

| Setting | Value |
| --- | --- |
| Perimeters (walls) | 5 |
| Top and bottom solid layers | 10 |
| Top and bottom minimum shell thickness | 2 mm |
| Infill | 50%, Gyroid |

Hardware:

- **1/4-20 screws** secure the bracket to the camera. They also secure the rain
  shield to the bracket. To source them, search for
  `1/4"-20 Slotted Screw for Camera Quick Release Plate`.
- **Four M4 x 20 mm hex socket head cap screws** add extra support. Including them
  is recommended.

## AIDA rain shield

![Two-piece AIDA rain shield, assembled](images/AidaRainCoverUBracket.png)

The rain shield is printed as two pieces.

- **Slicer settings:** defaults are fine. Use variable layer height if your slicer
  supports it.  If your printer supports multi material the logo elements can be printed in a different color.  If you delete the elements then the logo will be printed as a 0.35mm deep embossment.
- **Hardware:** the two pieces are held together with #2 x 1/4" screws
  (McMaster-Carr [99512A153](https://www.mcmaster.com/99512A153/)).
  The assembled shield attaches to the U bracket with 1/4-20 screws.

The STL contains both pieces in their assembled positions. Split the model into
separate objects in your slicer and orient each piece for printing.

## Polarizing filter receiver

<img src="images/PolarizingFilterReceiver.png" alt="Polarizing filter receiver ring with four corner screw holes" width="500">

This add-on ring attaches to the front of the camera and accepts a 67 mm threaded
polarizing filter.

**Slicer settings:** a layer height of 0.15 mm or smaller is recommended because of the fine threads.

To mount it:

1. Remove the four existing corner screws from the front of the camera.
2. Place the threaded ring on the front of the camera.
3. Secure the ring with the same four screws.

## Vertical Timing Guide

The rain shield supports screwing in a 1/4-20 timing guide for manual timers stationed behind the camera.  A DIY solution is to take an aluminum arrow and expoxy a 1/4-20 stud into the end.