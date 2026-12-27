# CrewTimer Printables

3D printable parts for use with [CrewTimer](https://crewtimer.com) regatta timing.

Each part includes an STL file ready for slicing and the Autodesk Fusion source
(`.f3d` / `.f3z`) for making modifications.

## Parts

| Part | Description | Print | Source |
| --- | --- | --- | --- |
| Aida right angle bracket | U-shaped Arca mounting bracket for an Aida camera | [STL](camera/AidaRightAngleArcaU.stl) | [Fusion](camera/AidaRightAngleArcaU.f3d) |
| Aida rain shield | Two-piece rain shield that fits the U bracket | [STL](camera/AidaRainCoverUBracket.stl) | [Fusion](camera/AidaRainCoverUBracket.f3z) |

STL dimensions are in millimeters.

## Aida right angle bracket

The following slicer settings are recommended for stiffness and strength:

| Setting | Value |
| --- | --- |
| Perimeters (walls) | 5 |
| Top and bottom solid layers | 10 |
| Top and bottom minimum shell thickness | 2 mm |
| Infill | 50%, Gyroid |

## Aida rain shield

The rain shield is printed as two pieces.

- **Slicer settings:** defaults are fine. Use variable layer height if your slicer
  supports it.
- **Hardware:** the two pieces are held together with #2 x 1/4" screws
  (McMaster-Carr [99512A153](https://www.mcmaster.com/99512A153/)).

> [!NOTE]
> The rain shield STL contains three bodies in their assembled positions: the two
> shield pieces plus the U bracket for reference. Split the model into separate
> objects in your slicer, delete the bracket, and orient each shield piece for
> printing. Print the bracket from its own STL using the stronger settings above.

## License

Released under the [MIT License](LICENSE). You are free to use, modify, print,
and sell these designs, provided the copyright and license notice are retained.
