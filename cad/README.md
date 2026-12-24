# Mechanical design and fabrication files

Original Group 7 CAD artifacts, preserved in their source formats. These are collaborative UCLA MAE 162E project files, not a claim of sole design authorship.

![Robot CAD assembly](../assets/engineering/robot-cad-assembly.png)

## Native CAD and manufacturing

| Directory | Contents |
|---|---|
| [solidworks-6.2](solidworks-6.2/) | All 23 SolidWorks part files from the June 2 archive, the native end-effector assembly, and the separately stored cylinder part and LiDAR STEP assembly |
| [print-stl](print-stl/) | Exported part meshes from April and May revisions, including switch mounts and gripper components |
| [fabrication-dxf](fabrication-dxf/) | Plate geometry for fabrication; original revisions retained |
| [drawings](drawings/) | Final-report engineering drawing images for end effector, motor holder, LiDAR mount and battery holder |

## Complete assembly

The individual component models from the original June 2 SolidWorks archive are included, together with `EndEffectorAssem.SLDASM`. Two large assembly files (`TopAssem.SLDASM` and `NEUVO_Board_Assembly.SLDASM`) remain outside the repository. The full 105 MB source archive is not mirrored here. The files have not been independently rebuilt or checked for external reference resolution. `LDO_NEMA_17_Holder_OutOfDate.SLDPRT` is an archived revision, not a final manufacturing file.

[Original team board STEP](https://github.com/jkep-chun/Project-NUEVO/blob/mae162de_sp26/mechanical/NUEVO%20baord/NEUVO_Board_Assembly.step) (65.7 MB) is available directly from the team repository.

## Design evolution

| Initial pickup concept | Final compliant gripper |
|---|---|
| ![Early spatula CAD](../assets/engineering/early-spatula-design.png) | ![Two-arm gripper CAD](../assets/engineering/end-effector-cad.png) |
| Rotating spatula approached underneath the ingredient; sensitive to height and approach. | Geared claw pair with passive compliance, contact feedback and modular printed bodies. |

![Exploded modular gripper](../assets/engineering/modular-gripper-exploded.png)

The images above are original renders from the team's MAE 162E presentation. See the [engineering case study](../docs/engineering-case-study.md) for the design rationale.
