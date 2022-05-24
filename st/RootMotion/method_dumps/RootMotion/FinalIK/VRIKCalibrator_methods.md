Type: VRIKCalibrator


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator
	static System.Void RecalibrateScale(RootMotion.FinalIK.VRIK ik, RootMotion.FinalIK.VRIKCalibrator/Settings settings)
		RootMotion.FinalIK.IKSolverVR solver = ik.solver
		RootMotion.FinalIK.IKSolverVR/Spine spine = solver.spine
		UnityEngine.Transform headTarget = spine.headTarget

		UnityEngine.Vector3 position = spine.position
		RootMotion.FinalIK.VRIK/References references = ik.references
		UnityEngine.Transform root = references.root

		UnityEngine.Vector3 position2 = spine.position
		RootMotion.FinalIK.VRIK/References references2 = ik.references
		UnityEngine.Transform head = references2.head

		UnityEngine.Vector3 position3 = spine.position
		RootMotion.FinalIK.VRIK/References references3 = ik.references
		UnityEngine.Transform root2 = references3.root

		UnityEngine.Vector3 position4 = spine.position
		RootMotion.FinalIK.VRIK/References references4 = ik.references
		UnityEngine.Transform root3 = references4.root

		UnityEngine.Vector3 localScale = spine.localScale
		System.Single single = localScale.z
		System.Single local25 =  * settings.scaleMlp

		root3.set_localScale()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator
	static RootMotion.FinalIK.VRIKCalibrator/CalibrationData Calibrate(RootMotion.FinalIK.VRIK ik, RootMotion.FinalIK.VRIKCalibrator/Settings settings, UnityEngine.Transform headTracker, UnityEngine.Transform bodyTracker, UnityEngine.Transform leftHandTracker, UnityEngine.Transform rightHandTracker, UnityEngine.Transform leftFootTracker, UnityEngine.Transform rightFootTracker)
		RootMotion.FinalIK.IKSolverVR solver = ik.solver

		if ( != 0)
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(headTracker, local10) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData calibrationData = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData()

		        calibrationData..ctor()
		        RootMotion.FinalIK.IKSolverVR solver2 = ik.solver

		        solver2.FixTransforms()

		        UnityEngine.Vector3 position = solver2.position

		        UnityEngine.Quaternion rotation = solver2.rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single = settings.headOffset.z

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.VRIK/References references = ik.references
		        UnityEngine.Transform root = references.root

		        UnityEngine.Vector3 position2 = single.position

		        root.set_position()

		        UnityEngine.Quaternion rotation2 = root.rotation
		        System.Single single2 = settings.headTrackerForward.z

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.VRIK/References references2 = ik.references
		        UnityEngine.Transform root2 = references2.root

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()

		        root2.set_rotation()
		        RootMotion.FinalIK.IKSolverVR solver3 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine = solver3.spine
		        UnityEngine.Transform headTarget = spine.headTarget
		        ulong local53 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(headTarget, local53) //(Object x, Object y)

		        if (boolean2 != False)
		            UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		            gameObject..ctor("Head Target") //(String name)

		            UnityEngine.Transform transform = gameObject.transform
		        else
		            RootMotion.FinalIK.IKSolverVR solver4 = ik.solver
		            RootMotion.FinalIK.IKSolverVR/Spine spine2 = solver4.spine
		            UnityEngine.Transform headTarget2 = spine2.headTarget
		        endif
                

		        headTarget2.position = local53
		        RootMotion.FinalIK.VRIK/References references3 = ik.references
		        UnityEngine.Transform head = references3.head

		        UnityEngine.Quaternion rotation3 = headTarget2.rotation

		        headTarget2.set_rotation()

		        headTarget2.parent = headTracker
		        RootMotion.FinalIK.IKSolverVR solver5 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine3 = solver5.spine
		        spine3.headTarget = headTarget2

		        UnityEngine.Vector3 position3 = .position
		        RootMotion.FinalIK.VRIK/References references4 = ik.references
		        UnityEngine.Transform root3 = references4.root

		        UnityEngine.Vector3 position4 = .position
		        RootMotion.FinalIK.VRIK/References references5 = ik.references
		        UnityEngine.Transform head2 = references5.head

		        UnityEngine.Vector3 position5 = .position
		        RootMotion.FinalIK.VRIK/References references6 = ik.references
		        UnityEngine.Transform root4 = references6.root

		        UnityEngine.Vector3 position6 = .position
		        RootMotion.FinalIK.VRIK/References references7 = ik.references
		        UnityEngine.Transform root5 = references7.root

		        UnityEngine.Vector3 localScale = .localScale
		        System.Single local94 =  * settings.scaleMlp

		        root5.set_localScale()
		        ulong local97 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(bodyTracker, local97) //(Object x, Object y)
		        ulong local99 = 0

		        if (boolean3 != False)
                    goto INSN_1839FAF2D
                endif

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		        if (boolean4 == False)
                    goto INSN_1839FB10C
                endif
		        ulong local104 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality(bodyTracker, local104) //(Object x, Object y)

		        if (boolean5 == False)
                    goto INSN_1839FB10C
                endif
		        RootMotion.FinalIK.IKSolverVR solver6 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine4 = solver6.spine
		        spine4.maxRootAngle = local99

		        INSN_1839FAF2D:
		        RootMotion.FinalIK.IKSolverVR solver7 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine5 = solver7.spine
		        UnityEngine.Transform pelvisTarget = spine5.pelvisTarget
		        ulong local112 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Equality(pelvisTarget, local112) //(Object x, Object y)

		        if (boolean6 == False)
                    goto INSN_1839FAFB6
                endif
		        UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		        gameObject2..ctor("Pelvis Target") //(String name)

		        UnityEngine.Transform transform2 = gameObject2.transform

		        INSN_1839FAFB6:
		        RootMotion.FinalIK.IKSolverVR solver8 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine6 = solver8.spine
		        UnityEngine.Transform pelvisTarget2 = spine6.pelvisTarget
		        RootMotion.FinalIK.VRIK/References references8 = ik.references
		        UnityEngine.Transform pelvis = references8.pelvis

		        UnityEngine.Vector3 position7 = gameObject2.position

		        pelvisTarget2.set_position()
		        RootMotion.FinalIK.VRIK/References references9 = ik.references
		        UnityEngine.Transform pelvis2 = references9.pelvis

		        UnityEngine.Quaternion rotation4 = pelvisTarget2.rotation

		        pelvisTarget2.set_rotation()

		        pelvisTarget2.parent = pelvis2
		        RootMotion.FinalIK.IKSolverVR solver9 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine7 = solver9.spine
		        spine7.pelvisTarget = pelvisTarget2
		        RootMotion.FinalIK.IKSolverVR solver10 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine8 = solver10.spine
		        System.Single pelvisPositionWeight = settings.pelvisPositionWeight
		        spine8.pelvisPositionWeight = pelvisPositionWeight
		        System.Single pelvisRotationWeight = settings.pelvisRotationWeight
		        spine8.pelvisRotationWeight = pelvisRotationWeight
		        solver10.plantFeet = False
		        RootMotion.FinalIK.IKSolverVR solver11 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine9 = solver11.spine
		        spine9.maxRootAngle = 180
		        ulong local141 = 0

		        INSN_1839FB10C:
		        ulong local143 = 0

		        System.Boolean boolean7 = UnityEngine.Object.op_Inequality(headTracker, local143) //(Object x, Object y)
		        RootMotion.FinalIK.IKSolverVR solver12 = ik.solver

		        if (boolean7 != False)
                    goto INSN_1839FB179
                endif
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm = solver12.leftArm
		        leftArm.positionWeight = local141
		        leftArm.rotationWeight = local141

		        INSN_1839FB179:
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm2 = solver12.leftArm
		        UnityEngine.Transform target = leftArm2.target
		        ulong local150 = 0

		        System.Boolean boolean8 = UnityEngine.Object.op_Equality(target, local150) //(Object x, Object y)

		        if (boolean8 == False)
                    goto INSN_1839FB1FE
                endif
		        UnityEngine.GameObject gameObject3 = new UnityEngine.GameObject()

		        gameObject3..ctor("Left Hand Target") //(String name)

		        UnityEngine.Transform transform3 = gameObject3.transform

		        INSN_1839FB1FE:
		        RootMotion.FinalIK.IKSolverVR solver13 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm3 = solver13.leftArm
		        UnityEngine.Transform target2 = leftArm3.target

		        UnityEngine.Vector3 position8 = gameObject3.position

		        UnityEngine.Quaternion rotation5 = gameObject3.rotation

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single3 = settings.handOffset.z

		        UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		        target2.set_position()
		        RootMotion.FinalIK.IKSolverVR solver14 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm4 = solver14.leftArm

		        UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Cross()
		        System.Single single4 = vector34.z

		        UnityEngine.Quaternion rotation6 = leftArm4.rotation

		        UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverVR solver15 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm5 = solver15.leftArm
		        System.Single single5 = settings.handTrackerForward.z

		        UnityEngine.Quaternion quaternion8 = RootMotion.QuaTools.MatchRotation()

		        target2.set_rotation()

		        target2.parent = headTracker
		        RootMotion.FinalIK.IKSolverVR solver16 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm6 = solver16.leftArm
		        leftArm6.target = target2
		        RootMotion.FinalIK.IKSolverVR solver17 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm7 = solver17.leftArm
		        leftArm7.positionWeight = 1
		        ulong local204 = 0
		        leftArm7.rotationWeight = 1
		        ulong local206 = 0

		        System.Boolean boolean9 = UnityEngine.Object.op_Inequality(headTracker, local206) //(Object x, Object y)
		        RootMotion.FinalIK.IKSolverVR solver18 = ik.solver

		        if (boolean9 != False)
                    goto INSN_1839FB5B0
                endif
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm = solver18.rightArm
		        rightArm.positionWeight = local204
		        rightArm.rotationWeight = local204

		        INSN_1839FB5B0:
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm2 = solver18.rightArm
		        UnityEngine.Transform target3 = rightArm2.target
		        ulong local213 = 0

		        System.Boolean boolean10 = UnityEngine.Object.op_Equality(target3, local213) //(Object x, Object y)

		        if (boolean10 == False)
                    goto INSN_1839FB635
                endif
		        UnityEngine.GameObject gameObject4 = new UnityEngine.GameObject()

		        gameObject4..ctor("Right Hand Target") //(String name)

		        UnityEngine.Transform transform4 = gameObject4.transform

		        INSN_1839FB635:
		        RootMotion.FinalIK.IKSolverVR solver19 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm3 = solver19.rightArm
		        UnityEngine.Transform target4 = rightArm3.target

		        UnityEngine.Vector3 position9 = gameObject4.position

		        UnityEngine.Quaternion rotation7 = gameObject4.rotation

		        UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion10 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single6 = settings.handOffset.z

		        UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		        target4.set_position()
		        RootMotion.FinalIK.IKSolverVR solver20 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm4 = solver20.rightArm

		        UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Cross()

		        UnityEngine.Quaternion rotation8 = rightArm4.rotation

		        UnityEngine.Quaternion quaternion11 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion12 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverVR solver21 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm5 = solver21.rightArm
		        System.Single single7 = settings.handTrackerForward.z

		        UnityEngine.Quaternion quaternion13 = RootMotion.QuaTools.MatchRotation()

		        target4.set_rotation()

		        target4.parent = headTracker
		        RootMotion.FinalIK.IKSolverVR solver22 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm6 = solver22.rightArm
		        rightArm6.target = target4
		        RootMotion.FinalIK.IKSolverVR solver23 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm7 = solver23.rightArm
		        rightArm7.positionWeight = 1
		        rightArm7.rotationWeight = 1

		        System.Boolean boolean11 = UnityEngine.Object.op_Inequality()

		        if (boolean11 == False)
                    goto INSN_1839FBABA
                endif
		        RootMotion.FinalIK.IKSolverVR solver24 = ik.solver
		        RootMotion.FinalIK.VRIK/References references10 = ik.references
		        UnityEngine.Transform leftToes = references10.leftToes
		        ulong local275 = 0

		        System.Boolean boolean12 = UnityEngine.Object.op_Inequality(leftToes, local275) //(Object x, Object y)
		        RootMotion.FinalIK.VRIK/References references11 = ik.references

		        if (boolean12 == False)
                    goto INSN_1839FBA51
                endif

		        INSN_1839FBA51:
		        UnityEngine.Transform root6 = references11.root

		        UnityEngine.Vector3 forward = references11.forward
		        System.Single single8 = forward.z

		        RootMotion.FinalIK.VRIKCalibrator.CalibrateLeg()

		        INSN_1839FBABA:

		        System.Boolean boolean13 = UnityEngine.Object.op_Inequality()

		        if (boolean13 == False)
                    goto INSN_1839FBBC3
                endif
		        RootMotion.FinalIK.IKSolverVR solver25 = ik.solver
		        RootMotion.FinalIK.VRIK/References references12 = ik.references
		        UnityEngine.Transform rightToes = references12.rightToes
		        ulong local294 = 0

		        System.Boolean boolean14 = UnityEngine.Object.op_Inequality(rightToes, local294) //(Object x, Object y)
		        RootMotion.FinalIK.VRIK/References references13 = ik.references

		        if (boolean14 == False)
                    goto INSN_1839FBB5A
                endif

		        INSN_1839FBB5A:
		        UnityEngine.Transform rightFoot = references13.rightFoot
		        UnityEngine.Transform root7 = references13.root

		        UnityEngine.Vector3 forward2 = references13.forward

		        INSN_1839FBBC3:
		        ulong local305 = 0

		        System.Boolean boolean15 = UnityEngine.Object.op_Inequality(rightFoot, local305) //(Object x, Object y)

		        if (boolean15 == False)
                    goto INSN_1839FBBFD
                endif

		        INSN_1839FBBFD:

		        System.Boolean boolean16 = UnityEngine.Object.op_Inequality()

		        if (boolean16 != False)
                    goto INSN_1839FBC30
                endif

		        INSN_1839FBC30:

		        System.Boolean boolean17 = UnityEngine.Object.op_Inequality()
		        RootMotion.FinalIK.VRIK/References references14 = ik.references
		        UnityEngine.Transform root8 = references14.root

		        RootMotion.FinalIK.VRIKRootController component = root8.GetComponent<RootMotion.FinalIK.VRIKRootController>()

		        if (boolean17 != False)
                    goto INSN_1839FBCE7
                endif
		        ulong local319 = 0

		        System.Boolean boolean18 = UnityEngine.Object.op_Inequality(component, local319) //(Object x, Object y)

		        if (boolean18 == False)
                    goto INSN_1839FBD5E
                endif

		        UnityEngine.Object.Destroy(component) //(Object obj)

		        INSN_1839FBCE7:

		        if ( == 4)
                    goto INSN_1839FBCFE
                endif

		        if ( != 0)
                    goto INSN_1839FBCFE
                endif

		        INSN_1839FBCFE:
		        ulong local323 = 0

		        System.Boolean boolean19 = UnityEngine.Object.op_Equality(component, local323) //(Object x, Object y)

		        if (boolean19 == False)
                    goto INSN_1839FBD4B
                endif
		        RootMotion.FinalIK.VRIK/References references15 = ik.references
		        UnityEngine.Transform root9 = references15.root

		        UnityEngine.GameObject gameObject5 = root9.gameObject

		        RootMotion.FinalIK.VRIKRootController vRIKRootController = gameObject5.AddComponent<RootMotion.FinalIK.VRIKRootController>()

		        INSN_1839FBD4B:

		        vRIKRootController.Calibrate()

		        INSN_1839FBD5E:
		        RootMotion.FinalIK.IKSolverVR solver26 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine10 = solver26.spine
		        spine10.minHeadHeight = 0
		        RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = solver26.locomotion
		        ulong local335 = 0

		        System.Boolean boolean20 = UnityEngine.Object.op_Equality(rightFoot, local335) //(Object x, Object y)

		        if (boolean20 == False)
                    goto INSN_1839FBE28
                endif

		        System.Boolean boolean21 = UnityEngine.Object.op_Equality()

		        if (boolean21 == False)
                    goto INSN_1839FBE28
                endif

		        System.Boolean boolean22 = UnityEngine.Object.op_Equality()

		        if (boolean22 == False)
                    goto INSN_1839FBE28
                endif

		        INSN_1839FBE28:
		        RootMotion.FinalIK.VRIK/References references16 = ik.references
		        locomotion.weight = constant306
		        UnityEngine.Transform root10 = references16.root

		        UnityEngine.Vector3 localScale2 = single4.localScale
		        calibrationData.scale = constant202
		        RootMotion.FinalIK.IKSolverVR solver27 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine11 = solver27.spine
		        UnityEngine.Transform headTarget3 = spine11.headTarget
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target5 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target5..ctor(headTarget3) //(Transform t)
		        calibrationData.head = target5
		        RootMotion.FinalIK.IKSolverVR solver28 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine12 = solver28.spine
		        UnityEngine.Transform pelvisTarget3 = spine12.pelvisTarget
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target6 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target6..ctor(pelvisTarget3) //(Transform t)
		        calibrationData.pelvis = target6
		        RootMotion.FinalIK.IKSolverVR solver29 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm8 = solver29.leftArm
		        UnityEngine.Transform target7 = leftArm8.target
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target8 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target8..ctor(target7) //(Transform t)
		        calibrationData.leftHand = target8
		        RootMotion.FinalIK.IKSolverVR solver30 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm8 = solver30.rightArm
		        UnityEngine.Transform target9 = rightArm8.target
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target10 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target10..ctor(target9) //(Transform t)
		        calibrationData.rightHand = target10
		        RootMotion.FinalIK.IKSolverVR solver31 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Leg leftLeg = solver31.leftLeg
		        UnityEngine.Transform target11 = leftLeg.target
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target12 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target12..ctor(target11) //(Transform t)
		        calibrationData.leftFoot = target12
		        RootMotion.FinalIK.IKSolverVR solver32 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Leg rightLeg = solver32.rightLeg
		        UnityEngine.Transform target13 = rightLeg.target
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target14 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target14..ctor(target13) //(Transform t)
		        calibrationData.rightFoot = target14
		        RootMotion.FinalIK.IKSolverVR solver33 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Leg leftLeg2 = solver33.leftLeg
		        UnityEngine.Transform bendGoal = leftLeg2.bendGoal
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target15 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target15..ctor(bendGoal) //(Transform t)
		        calibrationData.leftLegGoal = target15
		        RootMotion.FinalIK.IKSolverVR solver34 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Leg rightLeg2 = solver34.rightLeg
		        UnityEngine.Transform bendGoal2 = rightLeg2.bendGoal
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target target16 = new RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target()

		        target16..ctor(bendGoal2) //(Transform t)
		        calibrationData.rightLegGoal = target16
		        ulong local389 = 0

		        System.Boolean boolean23 = UnityEngine.Object.op_Inequality(vRIKRootController, local389) //(Object x, Object y)

		        if (boolean23 == False)
                    goto INSN_1839FC12C
                endif

		        INSN_1839FC12C:

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single9 = zero.z
		        calibrationData.pelvisTargetRight.z = single9
		        RootMotion.FinalIK.IKSolverVR solver35 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine13 = solver35.spine
		        System.Single pelvisPositionWeight2 = spine13.pelvisPositionWeight
		        calibrationData.pelvisPositionWeight = pelvisPositionWeight2
		        System.Single pelvisRotationWeight2 = spine13.pelvisRotationWeight
		        calibrationData.pelvisRotationWeight = pelvisRotationWeight2
		    endif
            

		    UnityEngine.Debug.LogError("Can not calibrate VRIK without the head tracker.") //(Object message)
		    ulong local400 = 0
		    return local400
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator
	static System.Void CalibrateLeg(RootMotion.FinalIK.VRIKCalibrator/Settings settings, UnityEngine.Transform tracker, RootMotion.FinalIK.IKSolverVR/Leg leg, UnityEngine.Transform lastBone, UnityEngine.Vector3 rootForward, System.Boolean isLeft)
		string local6 =  != 0 ? "Left" : "Right"
		UnityEngine.Transform target = leg.target
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(target, local9) //(Object x, Object y)

		if (boolean != False)

		    System.String string = System.String.Concat(local6, " Foot Target") //(String str0, String str1)
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor(string) //(String name)

		    UnityEngine.Transform transform = gameObject.transform
		else
		    UnityEngine.Transform target2 = leg.target
		endif
        

		UnityEngine.Quaternion rotation = target.rotation
		System.Single single = settings.footTrackerUp.z
		System.Single single2 = settings.footTrackerForward.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single3 = forward.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		ulong local33 = 0
		System.Single single4 = vector3.z

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()

		if ( != 0)
            goto INSN_1839FA1F5
        endif

		INSN_1839FA1F5:

		UnityEngine.Vector3 position = .position
		System.Single footForwardOffset = settings.footForwardOffset

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single5 = vector32.z

		target2.set_position()

		UnityEngine.Vector3 position2 = .position
		System.Single single6 = position2.z

		UnityEngine.Vector3 position3 = .position
		System.Single single7 = position3.z

		UnityEngine.Vector3 position4 = .position

		target2.set_position()

		UnityEngine.Quaternion rotation2 = target2.rotation

		target2.set_rotation()

		UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()
		System.Single single8 = axisVectorToDirection.z

		UnityEngine.Quaternion rotation3 = .rotation

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single9 = vector33.z
		  =  * .

		if (local33 <= constant30)
            goto INSN_1839FA48A
        endif

		INSN_1839FA48A:

		UnityEngine.Quaternion rotation4 = .rotation

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		System.Single local83 = local46 * 57.29578

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.AngleAxis()

		UnityEngine.Quaternion rotation5 = .rotation

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		target2.set_rotation()

		target2.parent = tracker
		leg.target = target2
		UnityEngine.Transform bendGoal = leg.bendGoal
		leg.positionWeight = 1
		leg.rotationWeight = 1
		ulong local98 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(bendGoal, local98) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1839FA682
        endif

		System.String string2 = System.String.Concat(local6, " Leg Bend Goal") //(String str0, String str1)
		UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		gameObject2..ctor(string2) //(String name)

		UnityEngine.Transform transform2 = gameObject2.transform

		INSN_1839FA682:
		UnityEngine.Transform bendGoal2 = leg.bendGoal

		UnityEngine.Vector3 position5 = gameObject2.position

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		System.Single single10 = vector36.z
		ulong local116 = 0

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector37 = UnityEngine.Quaternion.op_Multiply()

		bendGoal2.position = local116

		bendGoal2.parent = tracker
		leg.bendGoal = bendGoal2
		leg.bendGoalWeight = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator
	static System.Void Calibrate(RootMotion.FinalIK.VRIK ik, RootMotion.FinalIK.VRIKCalibrator/CalibrationData data, UnityEngine.Transform headTracker, UnityEngine.Transform bodyTracker, UnityEngine.Transform leftHandTracker, UnityEngine.Transform rightHandTracker, UnityEngine.Transform leftFootTracker, UnityEngine.Transform rightFootTracker)
		RootMotion.FinalIK.IKSolverVR solver = ik.solver

		if ( != 0)
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(headTracker, local10) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.IKSolverVR solver2 = ik.solver

		        solver2.FixTransforms()
		        RootMotion.FinalIK.IKSolverVR solver3 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine = solver3.spine
		        UnityEngine.Transform headTarget = spine.headTarget
		        ulong local17 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(headTarget, local17) //(Object x, Object y)

		        if (boolean2 != False)
		            UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		            gameObject..ctor("Head Target") //(String name)

		            UnityEngine.Transform transform = gameObject.transform
		        else
		            RootMotion.FinalIK.IKSolverVR solver4 = ik.solver
		            RootMotion.FinalIK.IKSolverVR/Spine spine2 = solver4.spine
		            UnityEngine.Transform headTarget2 = spine2.headTarget
		        endif
                

		        headTarget2.parent = headTracker
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target head = data.head

		        head.SetTo(headTarget2) //(Transform t)
		        RootMotion.FinalIK.IKSolverVR solver5 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine3 = solver5.spine
		        spine3.headTarget = headTarget2
		        RootMotion.FinalIK.VRIK/References references = ik.references
		        UnityEngine.Transform root = references.root

		        UnityEngine.Vector3 one = UnityEngine.Vector3.one
		        System.Single single = one.z

		        root.set_localScale()
		        ulong local39 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(bodyTracker, local39) //(Object x, Object y)
		        ulong local41 = 0

		        if (boolean3 != False)
                    goto INSN_1839FC5E6
                endif

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		        if (boolean4 == False)
                    goto INSN_1839FC754
                endif

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		        if (boolean5 == False)
                    goto INSN_1839FC754
                endif
		        RootMotion.FinalIK.IKSolverVR solver6 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine4 = solver6.spine
		        spine4.maxRootAngle = local41

		        INSN_1839FC5E6:
		        RootMotion.FinalIK.IKSolverVR solver7 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine5 = solver7.spine
		        UnityEngine.Transform pelvisTarget = spine5.pelvisTarget
		        ulong local54 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Equality(pelvisTarget, local54) //(Object x, Object y)

		        if (boolean6 == False)
                    goto INSN_1839FC66F
                endif
		        UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		        gameObject2..ctor("Pelvis Target") //(String name)

		        UnityEngine.Transform transform2 = gameObject2.transform

		        INSN_1839FC66F:
		        RootMotion.FinalIK.IKSolverVR solver8 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine6 = solver8.spine
		        UnityEngine.Transform pelvisTarget2 = spine6.pelvisTarget

		        pelvisTarget2.parent = bodyTracker
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target pelvis = data.pelvis

		        pelvis.SetTo(pelvisTarget2) //(Transform t)
		        RootMotion.FinalIK.IKSolverVR solver9 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine7 = solver9.spine
		        spine7.pelvisTarget = pelvisTarget2
		        RootMotion.FinalIK.IKSolverVR solver10 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine8 = solver10.spine
		        System.Single pelvisPositionWeight = data.pelvisPositionWeight
		        spine8.pelvisPositionWeight = pelvisPositionWeight
		        System.Single pelvisRotationWeight = data.pelvisRotationWeight
		        spine8.pelvisRotationWeight = pelvisRotationWeight
		        solver10.plantFeet = local41
		        RootMotion.FinalIK.IKSolverVR solver11 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine9 = solver11.spine
		        spine9.maxRootAngle = 180

		        INSN_1839FC754:

		        System.Boolean boolean7 = UnityEngine.Object.op_Inequality()
		        RootMotion.FinalIK.IKSolverVR solver12 = ik.solver

		        if (boolean7 != False)
                    goto INSN_1839FC7C7
                endif
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm = solver12.leftArm
		        leftArm.positionWeight = local41
		        leftArm.rotationWeight = local41

		        INSN_1839FC7C7:
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm2 = solver12.leftArm
		        UnityEngine.Transform target = leftArm2.target
		        ulong local82 = 0

		        System.Boolean boolean8 = UnityEngine.Object.op_Equality(target, local82) //(Object x, Object y)

		        if (boolean8 == False)
                    goto INSN_1839FC84C
                endif
		        UnityEngine.GameObject gameObject3 = new UnityEngine.GameObject()

		        gameObject3..ctor("Left Hand Target") //(String name)

		        UnityEngine.Transform transform3 = gameObject3.transform

		        INSN_1839FC84C:
		        RootMotion.FinalIK.IKSolverVR solver13 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm3 = solver13.leftArm
		        UnityEngine.Transform target2 = leftArm3.target

		        target2.set_parent()
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target leftHand = data.leftHand

		        leftHand.SetTo(target2) //(Transform t)
		        RootMotion.FinalIK.IKSolverVR solver14 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm4 = solver14.leftArm
		        leftArm4.target = target2
		        RootMotion.FinalIK.IKSolverVR solver15 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm5 = solver15.leftArm
		        leftArm5.positionWeight = 1
		        leftArm5.rotationWeight = 1

		        System.Boolean boolean9 = UnityEngine.Object.op_Inequality()
		        RootMotion.FinalIK.IKSolverVR solver16 = ik.solver

		        if (boolean9 != False)
                    goto INSN_1839FC978
                endif
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm = solver16.rightArm
		        rightArm.positionWeight = local41
		        rightArm.rotationWeight = local41

		        INSN_1839FC978:
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm2 = solver16.rightArm
		        UnityEngine.Transform target3 = rightArm2.target
		        ulong local106 = 0

		        System.Boolean boolean10 = UnityEngine.Object.op_Equality(target3, local106) //(Object x, Object y)

		        if (boolean10 == False)
                    goto INSN_1839FC9FD
                endif
		        UnityEngine.GameObject gameObject4 = new UnityEngine.GameObject()

		        gameObject4..ctor("Right Hand Target") //(String name)

		        UnityEngine.Transform transform4 = gameObject4.transform

		        INSN_1839FC9FD:
		        RootMotion.FinalIK.IKSolverVR solver17 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm3 = solver17.rightArm
		        UnityEngine.Transform target4 = rightArm3.target

		        target4.set_parent()
		        RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target rightHand = data.rightHand

		        rightHand.SetTo(target4) //(Transform t)
		        RootMotion.FinalIK.IKSolverVR solver18 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm4 = solver18.rightArm
		        rightArm4.target = target4
		        RootMotion.FinalIK.IKSolverVR solver19 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Arm rightArm5 = solver19.rightArm
		        rightArm5.positionWeight = 1
		        rightArm5.rotationWeight = 1

		        System.Boolean boolean11 = UnityEngine.Object.op_Inequality()

		        if (boolean11 == False)
                    goto INSN_1839FCBBF
                endif
		        RootMotion.FinalIK.IKSolverVR solver20 = ik.solver
		        RootMotion.FinalIK.VRIK/References references2 = ik.references
		        UnityEngine.Transform leftToes = references2.leftToes
		        ulong local130 = 0

		        System.Boolean boolean12 = UnityEngine.Object.op_Inequality(leftToes, local130) //(Object x, Object y)
		        RootMotion.FinalIK.VRIK/References references3 = ik.references

		        if (boolean12 == False)
                    goto INSN_1839FCB56
                endif

		        INSN_1839FCB56:
		        UnityEngine.Transform root2 = references3.root

		        UnityEngine.Vector3 forward = .forward
		        System.Single single2 = forward.z

		        RootMotion.FinalIK.VRIKCalibrator.CalibrateLeg()

		        INSN_1839FCBBF:

		        System.Boolean boolean13 = UnityEngine.Object.op_Inequality()

		        if (boolean13 == False)
                    goto INSN_1839FCCC8
                endif
		        RootMotion.FinalIK.IKSolverVR solver21 = ik.solver
		        RootMotion.FinalIK.VRIK/References references4 = ik.references
		        UnityEngine.Transform rightToes = references4.rightToes
		        ulong local149 = 0

		        System.Boolean boolean14 = UnityEngine.Object.op_Inequality(rightToes, local149) //(Object x, Object y)
		        RootMotion.FinalIK.VRIK/References references5 = ik.references

		        if (boolean14 == False)
                    goto INSN_1839FCC5F
                endif

		        INSN_1839FCC5F:
		        UnityEngine.Transform root3 = references5.root

		        UnityEngine.Vector3 forward2 = .forward
		        System.Single single3 = forward2.z

		        RootMotion.FinalIK.VRIKCalibrator.CalibrateLeg()

		        INSN_1839FCCC8:
		        ulong local160 = 0

		        System.Boolean boolean15 = UnityEngine.Object.op_Inequality(bodyTracker, local160) //(Object x, Object y)

		        if (boolean15 == False)
                    goto INSN_1839FCCFE
                endif

		        INSN_1839FCCFE:

		        System.Boolean boolean16 = UnityEngine.Object.op_Inequality()

		        if (boolean16 != False)
                    goto INSN_1839FCD32
                endif

		        INSN_1839FCD32:

		        System.Boolean boolean17 = UnityEngine.Object.op_Inequality()
		        RootMotion.FinalIK.VRIK/References references6 = ik.references
		        UnityEngine.Transform root4 = references6.root

		        RootMotion.FinalIK.VRIKRootController component = root4.GetComponent<RootMotion.FinalIK.VRIKRootController>()

		        if (boolean17 != False)
                    goto INSN_1839FCDEA
                endif
		        ulong local173 = 0

		        System.Boolean boolean18 = UnityEngine.Object.op_Inequality(component, local173) //(Object x, Object y)

		        if (boolean18 == False)
                    goto INSN_1839FCE65
                endif

		        UnityEngine.Object.Destroy(component) //(Object obj)

		        INSN_1839FCDEA:

		        if ( == 4)
                    goto INSN_1839FCE01
                endif

		        if ( != local41)
                    goto INSN_1839FCE01
                endif

		        INSN_1839FCE01:
		        ulong local177 = 0

		        System.Boolean boolean19 = UnityEngine.Object.op_Equality(component, local177) //(Object x, Object y)

		        if (boolean19 == False)
                    goto INSN_1839FCE4E
                endif
		        RootMotion.FinalIK.VRIK/References references7 = ik.references
		        UnityEngine.Transform root5 = references7.root

		        UnityEngine.GameObject gameObject5 = root5.gameObject

		        RootMotion.FinalIK.VRIKRootController vRIKRootController = gameObject5.AddComponent<RootMotion.FinalIK.VRIKRootController>()

		        INSN_1839FCE4E:

		        vRIKRootController.Calibrate(data) //(CalibrationData data)

		        INSN_1839FCE65:
		        RootMotion.FinalIK.IKSolverVR solver22 = ik.solver
		        RootMotion.FinalIK.IKSolverVR/Spine spine10 = solver22.spine
		        spine10.minHeadHeight = local41
		        RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = solver22.locomotion
		        ulong local189 = 0

		        System.Boolean boolean20 = UnityEngine.Object.op_Equality(bodyTracker, local189) //(Object x, Object y)

		        if (boolean20 == False)
                    goto INSN_1839FCF2D
                endif

		        System.Boolean boolean21 = UnityEngine.Object.op_Equality()

		        if (boolean21 == False)
                    goto INSN_1839FCF2D
                endif

		        System.Boolean boolean22 = UnityEngine.Object.op_Equality()

		        if (boolean22 == False)
                    goto INSN_1839FCF2D
                endif

		        INSN_1839FCF2D:
		        ulong local197 = 0
		        locomotion.weight = local197
		    else

		        UnityEngine.Debug.LogError("Can not calibrate VRIK without the head tracker.") //(Object message)
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator
	static System.Void CalibrateLeg(RootMotion.FinalIK.VRIKCalibrator/CalibrationData data, UnityEngine.Transform tracker, RootMotion.FinalIK.IKSolverVR/Leg leg, UnityEngine.Transform lastBone, UnityEngine.Vector3 rootForward, System.Boolean isLeft)
		string local6 =  != 0 ? "Left" : "Right"
		UnityEngine.Transform target = leg.target
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(target, local9) //(Object x, Object y)

		if (boolean != False)

		    System.String string = System.String.Concat(local6, " Foot Target") //(String str0, String str1)
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor(string) //(String name)

		    UnityEngine.Transform transform = gameObject.transform
		else
		    UnityEngine.Transform target2 = leg.target
		endif
        

		target2.parent = tracker

		if ( != 0)
            goto INSN_1839F9E49
        endif

		INSN_1839F9E49:
		RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target leftFoot = data.leftFoot

		leftFoot.SetTo(target2) //(Transform t)
		leg.target = target2
		UnityEngine.Transform bendGoal = leg.bendGoal
		ulong local24 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(bendGoal, local24) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1839F9EF8
        endif

		System.String string2 = System.String.Concat(local6, " Leg Bend Goal") //(String str0, String str1)
		UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		gameObject2..ctor(string2) //(String name)

		UnityEngine.Transform transform2 = gameObject2.transform

		INSN_1839F9EF8:
		UnityEngine.Transform bendGoal2 = leg.bendGoal

		bendGoal2.parent = tracker

		if ( != 0)
            goto INSN_1839F9F1C
        endif

		INSN_1839F9F1C:
		RootMotion.FinalIK.VRIKCalibrator/CalibrationData/Target leftLegGoal = data.leftLegGoal

		leftLegGoal.SetTo(bendGoal2) //(Transform t)
		leg.bendGoal = bendGoal2
		return
		throw new System.NullReferenceException()


