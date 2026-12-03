# Four-Panel Solar Tracker

A hardware concept for a two-axis tracker built around four owned solar panels, an upright trailer spindle and hub, a fabricated steel bearing bracket, and an aluminum square-tube panel frame.

**This is an early CAD and layout study.** The panels and trailer hub kit are on hand, but the tracker has not been built or load-tested. The shaft, bearings, motor, sprockets, chain, frame sections, fasteners, and most mounting details remain provisional.

## Current layout

- Four panels arranged in two rows and two columns. Each panel is 45 × 68 in, with the 68-in side horizontal. The exact panel model and mass have not been recorded yet.
- Clear gaps are 120 mm between columns and 60 mm between rows. The row gap is based on two panel clamps that each extend 30 mm from the panel edge to the back of the clamp.
- Four continuous vertical aluminum square tubes and four horizontal rails support the panels. The model uses 25.4 mm outside dimensions as a starting proxy; wall thickness and connection details are open.
- A nominal 1-in tilt shaft runs across the frame. Custom moving shaft-clamp proxies sit 720 mm apart, with two support bearings 320 mm apart inside them.
- The array's viewing faces point upward at Wind 0°. Winter 71° is the Tacoma winter-facing layout position. These are preview positions, not verified operating limits.

![Current assembled model at Winter 71 degrees](images/assembly-winter-71.png)

The render shows the four-panel array, continuous frame rails, mast, and raised pivot bracket in the current winter layout.

## Pivot bracket and tilt drive

The main pivot is a trailer hub and upward-facing spindle mounted in a ground-set 6×6 post. A round steel interface plate sits on the hub. The current bracket concept raises two bearing pads above that plate, with bolt-on side gussets and two mast bridge plates.

A provisional right-angle geared motor attaches to the inside face of one bracket riser. Its body hangs downward and its output shaft passes outward through the motor plate. A 12-tooth motor sprocket drives a 28-tooth sprocket on the tilt shaft with a bicycle-chain loop. The preview places that drive between one support bearing and the moving frame clamp.

A separate 72-tooth sprocket proxy is shown at the fixed spindle flange for the pan drive. The fixed sprocket sits on the surface-mounted flange, with the pan pinion and chain aligned to it. The preview is limited to 180° total pan travel.

![Current tilt bracket and right-angle gearmotor render](images/tilt-drive-detail.png)

## Interactive model

[Open the interactive four-panel assembly viewer](https://raw.githack.com/ThatOneGuyDavid/2x2-panel-solar-tracker/main/assembly-viewer.html). Select Hub close-up and clear Wood post in the View tree to see the spindle stub below the flange. Use **Winter 71°**, **Wind 0°**, or the tilt slider to change the panel position. The View list controls visible assemblies, and the bill of materials lists modeled parts and quantities. Use **Pan drive** or **Tilt drive** to inspect either provisional motor and chain arrangement; **Tilt plate only** isolates the tilt plate.

The accompanying [OpenSCAD shape study](azimuth-post-spindle.scad) is editable. Dimensions and simplified geometry are recorded as design inputs, not fabrication drawings.

## Measured hub and spindle

The tracker uses a Silscvtt five-lug trailer hub and a round #84 spindle. These measurements came from the hardware received for this build.

| Feature | Measurement |
| --- | --- |
| Rotating hub flange | 160 mm outside diameter × 18 mm thick |
| Hub barrel | 78 mm maximum outside diameter |
| Center boss and cap | 73 mm maximum diameter, 42 mm above the mounting face |
| Wheel studs | Five studs, 12.5 mm thread diameter, projecting 33.5 mm from the mounting face |
| Stud spacing | 75 mm between adjacent centers, implying a 127.6 mm bolt circle for five equally spaced studs |
| Fixed spindle flange | 95 × 95 × 6 mm, with four 12 mm holes on 72.7 × 72.7 mm centers |
| Post-end spindle stub | 50 mm diameter |

The model places the steel flange directly on the flat post top. The round stub enters a centered bore in the wood. Stub insertion depth (shown as 50 mm) and assembled height from the fixed flange top to the rotating mounting face (shown as 77 mm) are provisional. Actual stud thread pitch also awaits confirmation.

The seller lists a 5-on-5-in hub pattern, 1/2-20 lug nuts, 8.25-in overall length, 3.37-in spindle length, 2-in spindle base diameter, and a 1.72 × 2.56-in grease seal. The listed bearing and race numbers are L68149/L68111 and L44649/L44610. The advertised 3,500 lb rating applies to the trailer application. Tracker loading still needs evaluation.

![Trailer hub, spindle, bearings, seal, and included hardware from the seller listing](images/hub-spindle-product-crop.png)

The provisional 1-in tilt-shaft support bearing is McMaster-Carr [6244K56](https://www.mcmaster.com/product/6244K56/), a sealed base-mount unit with two set screws. It is a separate tilt support bearing, not a bearing inside the trailer hub. Its catalog dimensions and load limits still need to be checked against the actual design.

## Pan drive and drawing updates

The pan and tilt gearmotor proxies use the same gearbox, output flange, body, and shaft dimensions. The pan motor body runs along model −X, with its output aimed down at the fixed sprocket. The pan motor flange sits below the gearbox in the same plane as a separate adapter plate, with four stand-offs attaching it to the hub-mounted plate's Y-oriented tension slots. The modeled clearance from the chain's top edge to the adapter/flange is about 9.35 mm.

[Open the Rev C drive and spindle review sheets](mechanical/REV-C/README.md). They include revised tilt and pan plates, the new pan adapter plate, and a fixed sprocket / spindle flange / post recess interface study. That sheet predates the measured flange and surface mount shown in the viewer. The sprocket teeth are schematic and are not a manufacturable profile. Every sheet is marked **NOT FOR FABRICATION**; dimensions and interfaces remain provisional.

## Modeled bill of materials

| Assembly | Modeled quantity | Current status |
| --- | ---: | --- |
| 45 × 68-in solar panels | 4 | Owned; exact model and mass pending |
| 6×6 post and trailer hub/spindle | 1 each | Hub kit received; installation and load path unverified |
| Bent hub and bearing bracket | 1 | Shape study; dimensions and strength unverified |
| Bolt-on side gussets | 2 | Provisional steel plates |
| Tilt support bearings | 2 | Not purchased |
| 1-in tilt shaft | 1 | Planned size; not purchased or checked for strength/deflection |
| Custom moving shaft clamps and spacers | 2 each | Geometry proxies; fastening not designed |
| Aluminum square-tube frame | 8 members | 25.4-mm outside-size proxy; wall and joints open |
| Right-angle tilt gearmotor | 1 | Placeholder; no motor selected |
| Right-angle pan gearmotor and adapter | 1 each | Proxy motor and new stand-off adapter plate |
| Tilt sprockets and chain | 2 sprockets, 1 loop | Provisional 12/28 tooth layout; chain details open |
| Fixed pan sprocket | 1 | Placeholder mounted at spindle flange |
| Wind mast and bridge plates | 1 mast, 2 plates | Placeholder; mast size and sensor selection open |

## Design status and next work

This model helps review layout and component relationships. It does not establish structural capacity, wind survival, actuator torque, bearing life, foundation adequacy, or safe operating limits.

Before fabrication, the design needs the exact panel data, the remaining assembled hub and spindle dimensions, chosen bearings and shaft, selected motors and chain, actual aluminum tube sections, complete fastener patterns, and load calculations for the panels, bracket, post, and foundation. The 60-mm panel-clamp seam and the modeled clearances also need confirmation against the physical hardware.
