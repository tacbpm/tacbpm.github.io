[Demo](#demo)
[Overview](#overview)
[Prior](#prior-gallery)
[Downstream](#downstream-gallery)
[Cross-Hand](#artimano-gallery)
[Axis Control](#axis-gallery)
[Real Comparisons](#real-comparison-gallery)
[Arm-Hand](#arm-hand-gallery)
[BibTeX](#BibTeX)

# TacBPM: A Tactile-conditioned Behavior Prior Model for Dexterous Reorientation

### Anonymous Submission

Anonymous Authors

Anonymous Institution(s)

Paper (Soon)

Code (Soon)

Tactile Behavior Priors for Dexterous Reorientation

TacBPM distills multi-scale sphere specialists into a reusable tactile-proprioceptive latent controller, then freezes the tactile prior so downstream policies learn compact residual latent actions instead of raw joint commands while finetuning the decoder for new geometry and achieving successful sim-to-real transfer.

Your browser does not support the video tag.

Overview timeline:
[0-2.5 s](#) TacBPM motivation,
[2.5-6.5 s](#) multi-scale tactile prior,
[6.5-12.5 s](#) residual latent downstream reuse,
[12.5-17.2 s](#) multi-object rotation,
[17.2-22.2 s](#) Arti-Mano cross-hand validation,
[22.2-34.2 s](#) continuous axis control in simulation,
[34.2-42.2 s](#) successful sim-to-real axis control,
[42.2-47.2 s](#) single-axis multiface comparisons,
[47.2-51.2 s](#) challenging +z tennis comparisons,
[51.2-59.2 s](#) arm-hand consecutive-goal transfer,
[59.2-64.2 s](#) arm-hand held-out tool transfer,
[64.2-69.2 s](#) successful real arm-hand transfer,
[69.2-71.7 s](#) takeaway.
For compact presentation, some clips are played back faster than real time.

## TL;DR

**TacBPM** learns a contact-aware behavior prior model for dexterous reorientation. The task is difficult because policies must explore from **low-level 22-DoF hand actions** while maintaining contact under **shape, scale, axis-command, and hardware shifts**. TacBPM first trains sphere reorientation specialists across scale factors 0.3 to 1.0, corresponding to roughly **2.4-8 cm grasp diameters** and **nearly covering the hand's reachable aperture workspace**, then distills them into a single variational latent controller for downstream reuse.

The downstream policy predicts only a residual latent code around the prior mean. This **keeps exploration close to stable contact behaviors** while still allowing task-specific adaptation to anisotropic objects, multi-object settings, and commanded rotation axes, leading to **successful sim-to-real transfer** on both real hand rotation and arm-hand hammer rollouts.

Stage 1
**Specialist behavior coverage**

Eight sphere-scale teachers span **2.4-8 cm grasp diameters**, nearly covering the hand's reachable aperture workspace while exposing different tactile force patterns and rolling or regrasping regimes.

Stage 2
**Tactile latent controller**

A variational encoder, learned prior, and decoder are conditioned on joint history, previous targets, contact magnitudes, 3D contact locations, and scale cues.

Stage 3
**Residual latent transfer**

Downstream policies keep the tactile prior fixed, learn compact residual latent actions, and finetune the decoder for geometry adaptation.

## Representative Results

The table below condenses the main quantitative claims from the paper into reviewer-facing takeaways. It highlights where the tactile-conditioned prior improves transfer, rather than listing every object-specific column on the project page.

| Question | Setting | Key number | Takeaway |
| --- | --- | --- | --- |
| Generalist coverage | Seen sphere scales 0.3-1.0 | **95.62% success** | One distilled prior preserves the multi-scale teacher family. |
| Extrapolation | Held-out scales and unseen objects | **60.38% success** vs. 40.05% w/o tactile | Tactile conditioning improves transfer beyond the sphere teachers. |
| Downstream transfer | Complex-object AnyPose-to-AnyPose | **70.00% multi-object success** with main finetuned decoder | Residual latent control remains stable when several object geometries are trained jointly. |
| Axis-conditioned reuse | Continuous commanded rotation | **342.39 deg** on block\_03 z-axis | The learned substrate can be reused for rotation rewards, not only target-pose matching. |
| Arm-hand generalization | Diverse Grasp-to-AnyPose tools | **96.73% avg success** vs. 49.24% raw-action PPO | The same prior-centered paradigm scales to coupled grasp, lift, transport, and goal-pose reaching. |
| Sim-to-real transfer | Real hand and arm-hand hardware | **Successful real-robot deployment** | **TacBPM preserves contact-stable behavior** under hardware noise, calibration error, and object inertia. |

## Qualitative Demonstrations

The gallery is organized as a reviewer-facing stress test of the same learned interface: TacBPM first distills reusable tactile contact behavior, then reuses it for **harder object geometries**, **cross-hand transfer to Arti-Mano**, **signed-axis commands**, **successful sim-to-real transfer**, and finally a larger arm-hand embodiment that must acquire, lift, transport, and reorient a tool.

### Generalist Prior Coverage

TacBPM starts from multi-scale sphere teachers whose **2.4-8 cm grasp diameters** nearly span the hand's reachable aperture workspace. This **controlled scale sweep** is meant to cover the main contact regimes the hand can physically realize before the prior is reused on harder shapes.

Your browser does not support the video tag.

#### Multi-scale sphere reorientation

The distilled TacBPM generalist handles sphere scales from small fingertip grasps to **near-maximum hand aperture**, illustrating **reusable contact behavior** before downstream finetuning.

### Downstream Reuse for New Objects

With the tactile prior fixed, downstream policies only learn compact residual latent actions for complex shapes and multi-object reuse while the decoder is finetuned for geometry adaptation. The paper also reports a frozen-decoder ablation to diagnose strict prior reuse.

#### AnyPose-to-AnyPose downstream transfer

These rollouts use the TacBPM prior-centered residual latent interface while a downstream policy adapts to different object geometries. The prior remains fixed and the decoder is finetuned for the downstream geometry.

Your browser does not support the video tag.

#### block\_03

Residual latent policy transfers the sphere-trained contact prior to a block-shaped downstream object.

Your browser does not support the video tag.

#### block\_05

A harder block variant tests whether the latent prior remains useful under changed contact affordances.

Your browser does not support the video tag.

#### bottle\_01

The downstream controller reuses tactile behavior on an elongated object with different rolling dynamics.

Your browser does not support the video tag.

#### cube

The policy adjusts contact on a sharp-edged object rather than relying on sphere-specific rolling.

Your browser does not support the video tag.

#### fruit\_02

The same latent interface adapts to an irregular object while preserving stable contact behavior.

Your browser does not support the video tag.

#### trash\_can\_02

This downstream rollout tests TacBPM on a broader, container-like object whose contact geometry differs from the sphere teachers.

#### Multi-object downstream reuse

Your browser does not support the video tag.

#### Multi-object downstream rotation

A downstream policy rotates five different objects in the same setting, testing whether TacBPM's contact prior can support joint object coverage.

### Cross-Hand Transfer to Arti-Mano

To test whether TacBPM's training-and-reuse mechanism transfers across hand morphologies, we retrain it for the fixed-wrist 22-DoF Arti-Mano hand. Its stable multi-finger grasp workspace is smaller than SharpaWave's, so the Arti-Mano teacher set uses the three reliable sphere scales 0.4, 0.6, and 0.8. We distill these teachers into one tactile prior and decoder, then reuse the interface on five objects selected to vary in size, aspect ratio, curvature, and contact geometry. Matched raw-action policies trained from scratch did not converge on these five objects.

#### Arti-Mano sphere specialists

- **Sphere 0.4:** The smallest teacher covers compact grasps inside the reliable Arti-Mano workspace.
- **Sphere 0.6:** The middle scale supplies a distinct aperture and rolling-contact regime for distillation.
- **Sphere 0.8:** The largest reliable teacher approaches the upper grasp range used for this hand.

#### Prior reuse on complex objects

- **block\_03:** The reused prior supports five consecutive goals on a faceted block with changing edge contacts.
- **block\_05:** Three consecutive goals test the same interface on a second block geometry with different support contacts.
- **bottle\_01:** The elongated bottle changes curvature and load distribution relative to the sphere teachers.
- **fruit\_02:** The rounded irregular shape tests reuse beyond the scale-only variation seen by the teachers.
- **trash\_can\_02:** The broader container-like object changes both local contact geometry and grasp aperture.

### Axis-conditioned Reorientation

Continuous commanded-axis videos are grouped by domain: simulation first, followed by real-robot rollouts demonstrating **successful sim-to-real transfer**. The policy responds to **six signed rotation commands** and performs **continuous transitions** as the requested rotation axis changes.

#### Simulated axis-conditioned rotation

These simulation rollouts follow the automatic recording schedule used by the axis-conditioned downstream evaluation: each object receives **+x/-x**, **+y/-y**, and **+z/-z** commands. The same residual-latent controller changes direction without resetting the grasp, illustrating **continuous contact through axis switches**.

Your browser does not support the video tag.

#### block\_03, commanded-axis rotation

Simulation rollout under the fixed axis schedule:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

Your browser does not support the video tag.

#### block\_08, commanded-axis rotation

A second block geometry tests whether the axis-conditioned policy preserves contact while the command changes:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

Your browser does not support the video tag.

#### block\_14, commanded-axis rotation

This block variant highlights reuse of the frozen tactile prior under a six-axis command sweep:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

Your browser does not support the video tag.

#### bottle\_02, commanded-axis rotation

The elongated bottle object stresses the downstream policy across changing rotation axes:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

Your browser does not support the video tag.

#### corner block, commanded-axis rotation

Sharp edges make the commanded-axis changes depend on stable regrasping and contact regulation:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

Your browser does not support the video tag.

#### strawberry, commanded-axis rotation

The irregular strawberry shape tests whether the axis-conditioned policy remains stable beyond block-like objects:
[0-10 s](#) +x,
[10-20 s](#) +y,
[20-30 s](#) +z,
[30-40 s](#) -x,
[40-50 s](#) -y,
[50-60 s](#) -z.

#### Real robot axis-conditioned rotation

These real-robot rollouts evaluate whether the downstream policy can condition on a commanded rotation axis while TacBPM supplies **stable tactile contact behavior** through the hand prior, showing **successful sim-to-real transfer** without real-robot policy finetuning.

Your browser does not support the video tag.

#### Small tennis ball (d=4 cm)

The smallest tennis ball stresses contact regulation under repeated axis changes:
[0-5 s](#) +x,
[5-20 s](#) +z,
[20-38 s](#) +x,
[38-50 s](#) +z,
[50-56.4 s](#) -y.

Your browser does not support the video tag.

#### Middle tennis ball (d=5 cm)

The medium tennis ball tests repeated axis changes on a rounded object:
[0-10 s](#) +z,
[10-22 s](#) -z,
[22-40 s](#) +x,
[40-51 s](#) -x,
[51-70 s](#) -y,
[70-79.6 s](#) +y.

Your browser does not support the video tag.

#### Standard tennis ball (d=6.5 cm)

The standard tennis ball video is trimmed to the commanded-axis portion:
[0-10 s](#) +y,
[10-25 s](#) +z,
[25-55 s](#) -z,
[55-87 s](#) +x,
[87-94.5 s](#) -x.

Your browser does not support the video tag.

#### Corner block

The physical hand maintains edge contacts while following scheduled commanded axes:
[0-9 s](#) +y,
[9-17 s](#) +z,
[17-26 s](#) -z,
[26-32 s](#) +x.

Your browser does not support the video tag.

#### Multiface object

The controller adapts to changing face contacts under the axis schedule:
[0-10 s](#) +z,
[10-20 s](#) +x,
[20-30 s](#) +y,
[30-40 s](#) -z,
[40-48 s](#) -x.

Your browser does not support the video tag.

#### Strawberry

The irregular fruit shape tests axis-conditioned reuse on non-spherical contacts:
[0-8 s](#) +x,
[8-20 s](#) +z,
[20-26 s](#) -z.

### Real-Robot Comparisons and Failure Cases

Matched single-axis comparisons and representative failures are grouped together because they answer the same reviewer question: when contact becomes **hard on hardware**, does the tactile prior preserve usable rolling behavior while ablations **drift, stall, drop, or leave the training distribution**?

The following videos compare TacBPM, No tactile, and From scratch on isolated real-robot axis commands. The comparison highlights that **tactile-conditioned residual latent control** maintains usable rolling contact, while the baselines are more likely to show **slow progress**, **drops**, or **out-of-distribution postures**.

#### Matched single-axis comparisons

##### Multiface object, +x command

Your browser does not support the video tag.

#### TacBPMStable rolling

**Tactile feedback** keeps the multiface object in **controllable rolling contact**.

Your browser does not support the video tag.

#### No tactileDrop

Without contact feedback, **contact drift** quickly becomes an object **drop**.

Your browser does not support the video tag.

#### From scratchSlow

Raw-action learning produces **weaker and slower progress** under the same command.

##### Multiface object, +y command

Your browser does not support the video tag.

#### TacBPMStable rolling

The tactile prior recovers **usable rolling contact** on a faceted object.

Your browser does not support the video tag.

#### No tactileStuck

The object becomes **stuck**, trapped between fingers instead of rotating.

Your browser does not support the video tag.

#### From scratchSlow

The raw-action policy keeps partial contact but makes **slow progress** under the +y command.

##### Multiface object, -x command

Your browser does not support the video tag.

#### TacBPMCommand following

TacBPM completes the recorded segment while maintaining **stable contact**.

Your browser does not support the video tag.

#### No tactileSlow

The policy keeps partial contact but makes **slow, side-biased progress**.

Your browser does not support the video tag.

#### From scratchSlow

The raw-action policy keeps partial contact but makes **slow progress** instead of stable commanded rotation.

##### Small tennis ball, +z-axis command

Your browser does not support the video tag.

#### TacBPMStable +z-axis

TacBPM keeps **contact and rotation stable** on the small ball.

Your browser does not support the video tag.

#### No tactileOff-axis OOD stop

The no-tactile policy starts rotating but shows **obvious off-axis, slow motion**; without stopping the program or the ball getting stuck between fingers, it drifts **OOD** and stops moving.

Your browser does not support the video tag.

#### From scratchOOD/drop

The from-scratch policy leaves the contact regime and **drops the ball**.

#### Failure cases: contact-loss and OOD modes

Representative failures show how real contact errors accumulate into drops, stuck grasps, slow rotations, out-of-distribution hand states, and command-switching failures.

**Failure summary.** Across the recorded No tactile and From scratch trials, failures mostly appear as **drops after contact drift**, **stuck configurations**, **slow or side-biased rotations**, and **out-of-distribution hand postures**. A rare TacBPM failure occurs under frequent command switching when an axis change arrives during unstable contact.

Your browser does not support the video tag.

#### No tactilecorner block +y

**Edge contact drift** accumulates until the block is **dropped**.

Your browser does not support the video tag.

#### No tactilesmall tennis +y

The hand keeps contact but cannot escape a **stuck grasp**.

Your browser does not support the video tag.

#### From scratchsmall tennis -z

The policy leaves the contact regime and **drops the ball**.

Your browser does not support the video tag.

#### From scratchmultiface +y

**Facet contacts** push the hand into an **out-of-distribution posture**.

Your browser does not support the video tag.

#### TacBPMcorner block switch

[52 s](#): -x to +z switch during **unstable** contact, causing a **drop**.
Occurs after nearly one minute of frequent command switches.

### Arm-Hand Reorientation

Grasp-to-AnyPose instantiates the same prior-centered pipeline on the North right arm and hand. Instead of starting from an already supported in-hand object, the robot must **grasp a tool-like object, lift and transport it, and then move it toward sampled goal poses** while preserving useful fingertip contact. In this setting, TacBPM reuses a rubber-hammer teacher prior with fingertip contacts and a frozen decoder, testing whether the latent interface remains useful when arm motion, gravity loading, object geometry, and hand reorientation are coupled.

#### Long-horizon simulated hammer transfer, 50 goals

Your browser does not support the video tag.

#### North arm-hand hammer sequence

This rollout stress-tests whether the arm-hand policy can maintain **contact-stable grasp, lift, transport, and reorientation** over a long sequence rather than a single goal. The visible counter marks **50 consecutive target goals**; repeated success is important because small contact errors would otherwise accumulate into drops, OOD hand states, or failed pose reaching.

#### Simulated Grasp-to-AnyPose on held-out tool geometries

The four simulation clips show category-level generalization from the rubber-hammer teacher family to new tool geometries. Each rollout requires the policy to acquire the object, maintain contact through lift and transport, and reduce both position and orientation error toward a random goal pose.

Your browser does not support the video tag.

#### Small hammer

A compact hammer tests whether the prior can preserve grasp stability while adapting to a smaller handle and head geometry.

Your browser does not support the video tag.

#### Blue brush

The elongated brush changes the load distribution and contact affordances relative to the rubber-hammer teachers.

Your browser does not support the video tag.

#### Staples marker

The marker geometry stresses grasp acquisition and goal-pose reaching on a thinner object with different support contacts.

Your browser does not support the video tag.

#### Mallet hammer

The heavier mallet-like shape tests transport and reorientation under a larger head and stronger moment arm.

#### Real Sharpa-North arm-hand hammer grasp, lift, and reorientation from diverse starts

The real-robot clips are not meant as isolated demos of a scripted grasp; they expose the same **contact-maintenance challenge** under hardware effects such as compliance, calibration error, tool inertia, and changing wrist posture. The 2x2 layout highlights **successful sim-to-real transfer** across several rollouts rather than a single favorable take.

Your browser does not support the video tag.

#### Sim-to-real Inference 1

Initial tool acquisition: the arm places the hand while the fingers stabilize an asymmetric hammer instead of a compact object.

Your browser does not support the video tag.

#### Sim-to-real Inference 2

Lift under changing load: contact must remain usable as gravity and the hammer's moment arm perturb the grasp.

Your browser does not support the video tag.

#### Sim-to-real Inference 3

Post-lift pose adjustment: the hand reorients the hammer after support is removed, where small slips can quickly compound.

Your browser does not support the video tag.

#### Sim-to-real Inference 4

Repeated hardware validation: the same prior-centered interface supports another grasp-lift-reorientation rollout.

## BibTeX

```
@article{anonymous2026tacbpm,
  author  = {Anonymous Authors},
  title   = {TacBPM: A Tactile-conditioned Behavior Prior Model for Dexterous Reorientation},
  journal = {Manuscript in preparation},
  year    = {2026},
}
```

TBD

This website is licensed under a [Creative
Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).

This website presents TacBPM, a tactile-conditioned behavior prior model for dexterous reorientation.
