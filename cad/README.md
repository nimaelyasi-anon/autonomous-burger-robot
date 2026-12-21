# Mechanical design and fabrication files

Selected original Group 7 CAD artifacts, preserved in their source formats. These are collaborative UCLA MAE 162E project files, not a claim of sole design authorship.

![Robot CAD assembly](../assets/engineering/robot-cad-assembly.png)

## Native CAD and manufacturing

| Directory | Contents |
|---|---|
| [solidworks-6.2](solidworks-6.2/) | Selected native SolidWorks assembly and part files from the June 2 project archive; plus separately stored cylinder part and LiDAR STEP assembly |
| [print-stl](print-stl/) | Exported part meshes from April and May revisions, including switch mounts and gripper components |
| [fabrication-dxf](fabrication-dxf/) | Plate geometry for fabrication; original revisions retained |
| [drawings](drawings/) | Final-report engineering drawing images for end effector, motor holder, LiDAR mount and battery holder |

## Complete assembly

[Original June 2 (6.2) SolidWorks archive — 105 MB](https://drive.google.com/file/d/13o-OQHrEFGMmbAq6Yq77uxzIGPmVnCvc/view?usp=drivesdk) (Google Drive access required). The archive contains the large `TopAssem.SLDASM` and `NEUVO_Board_Assembly.SLDASM` along with their component models. Those two assembly files are not duplicated here. The selected local part models and end-effector assembly may have missing external references; use the complete archive for opening the full robot in SolidWorks. Files have not been independently rebuilt or checked for CAD reference resolution.

[Original team board STEP](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/mechanical/NUEVO%20baord/NEUVO_Board_Assembly.step) (65.7 MB) is available directly from the team repository.

## Design evolution

| Initial pickup concept | Final compliant gripper |
|---|---|
| ![Early spatula CAD](../assets/engineering/early-spatula-design.png) | ![Two-arm gripper CAD](../assets/engineering/end-effector-cad.png) |
| Rotating spatula approached underneath the ingredient; sensitive to height and approach. | Geared claw pair with passive compliance, contact feedback and modular printed bodies. |

![Exploded modular gripper](../assets/engineering/modular-gripper-exploded.png)

The images above are original renders from the team's MAE 162E presentation. See the [engineering case study](../docs/engineering-case-study.md) for the design rationale.
