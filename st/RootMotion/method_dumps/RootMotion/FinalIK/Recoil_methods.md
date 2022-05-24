Type: Recoil


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Boolean get_isFinished()
		ulong local1 = 0

		System.Single time = UnityEngine.Time.time
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void SetHandRotations(UnityEngine.Quaternion leftHandRotation, UnityEngine.Quaternion rightHandRotation)
		this.handRotationsSet = True

		if (this.handedness != 1)
		    this.primaryHandRotation = constant2
		    return
		endif
        
		this.primaryHandRotation = constant3
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void Fire(System.Single magnitude)
		ulong local2 = 0

		System.Single value = UnityEngine.Random.value
		System.Single single = this.rotationRandom.z
		ulong local5 = 0
		System.Single local6 = value * this.magnitudeRandom
		this.magnitudeMlp = local6

		System.Single value2 = UnityEngine.Random.value
		value2 = magnitude

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()
		RootMotion.FinalIK.Recoil/RecoilOffset[] offsets = this.offsets
		ulong local11 = 0
		this.randomRotation = constant3
		System.Int32 length = offsets.Length

		if (local11 < length)
		    RootMotion.FinalIK.Recoil/RecoilOffset recoilOffset = offsets[local11]

		    recoilOffset.Start()
		    local11 += 1
		endif
        
		ulong local15 = 0

		System.Single time = UnityEngine.Time.time
		System.Single endTime = this.endTime

		if (endTime > time)
            goto INSN_18387B23D
        endif

		INSN_18387B23D:
		ulong local18 = 0
		this.blendWeight = local18
		UnityEngine.AnimationCurve recoilWeight = this.recoilWeight

		UnityEngine.Keyframe[] keys = recoilWeight.keys
		System.Int32 length2 = keys.Length
		System.Int32 local23 = length2 - 1
		System.Int64 local24 = local23 * 28
		local24 += keys

		[instruction error - managed method being called is null]
		ulong local26 = 0
		this.length = local18

		System.Single time2 = UnityEngine.Time.time
		this.endTime = time2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void OnModifyOffset()
		RootMotion.FinalIK.AimIK aimIK = this.aimIK
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(aimIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.AimIK aimIK2 = this.aimIK
		    RootMotion.FinalIK.IKSolverAim solver = aimIK2.solver
		    System.Single single = solver.axis.z
		    this.aimIKAxis.z = single
		endif
        
		ulong local8 = 0

		System.Single time = UnityEngine.Time.time

		if (time >= this.endTime)
            goto INSN_18387C3FC
        endif
		ulong local10 = 0

		if (this.initiated != local10)
            goto INSN_18387B85B
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local13) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18387B85B
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		this.initiated = True
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver2.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'AfterFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onPostUpdate, updateDelegate) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_18387B79F
        endif

		if (delegate == 0)
            goto INSN_18387C467
        endif

		INSN_18387B79F:
		solver2.OnPostUpdate = delegate
		RootMotion.FinalIK.AimIK aimIK3 = this.aimIK
		ulong local24 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(aimIK3, local24) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_18387B85B
        endif
		RootMotion.FinalIK.AimIK aimIK4 = this.aimIK
		RootMotion.FinalIK.IKSolverAim solver3 = aimIK4.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate2 = solver3.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'AfterAimIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(onPostUpdate2, updateDelegate2) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_18387B84E
        endif

		if (delegate2 == 0)
            goto INSN_18387C45B
        endif

		INSN_18387B84E:
		solver3.OnPostUpdate = delegate2

		INSN_18387B85B:
		System.Single blendTime = this.blendTime
		ulong local35 = 0
		ulong local36 = 0

		System.Single single2 = UnityEngine.Mathf.Max(blendTime, local35) //(Single a, Single b)
		this.blendTime = single2

		if (single2 > local36)
            goto INSN_18387B882
        endif

		INSN_18387B882:
		ulong local39 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime

		System.Single single3 = UnityEngine.Mathf.Min(1, 1) //(Single a, Single b)
		this.blendWeight = single3
		ulong local43 = 0
		UnityEngine.AnimationCurve recoilWeight = this.recoilWeight
		System.Single length = this.length

		System.Single time2 = UnityEngine.Time.time

		System.Single single4 = recoilWeight.Evaluate(length) //(Single time)
		System.Single local50 = single4 * this.magnitudeMlp
		System.Single blendWeight = this.blendWeight
		length = local50
		System.Single single5 = this.w

		System.Single single6 = UnityEngine.Mathf.Lerp(single5, length, blendWeight) //(Single a, Single b, Single t)
		RootMotion.FinalIK.AimIK aimIK5 = this.aimIK
		this.w = single6
		ulong local57 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(aimIK5, local57) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18387BAB7
        endif
		RootMotion.FinalIK.AimIK aimIK6 = this.aimIK
		RootMotion.FinalIK.IKSolverAim solver4 = aimIK6.solver
		UnityEngine.Transform transform = solver4.transform
		ulong local63 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(transform, local63) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18387BAB7
        endif

		if (this.aimIKSolvedLast != local10)
            goto INSN_18387BAB7
        endif
		RootMotion.FinalIK.AimIK aimIK7 = this.aimIK
		RootMotion.FinalIK.IKSolverAim solver5 = aimIK7.solver
		UnityEngine.Transform transform2 = solver5.transform

		UnityEngine.Vector3 position = solver5.position
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		RootMotion.BipedReferences references = fullBodyBipedIK3.references
		UnityEngine.Transform root = references.root

		UnityEngine.Vector3 up = solver5.up

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		INSN_18387BAB7:
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		RootMotion.BipedReferences references2 = fullBodyBipedIK4.references
		UnityEngine.Transform root2 = references2.root
		ulong local83 = 0

		UnityEngine.Quaternion rotation = references2.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.Recoil/RecoilOffset[] offsets = this.offsets
		System.Int32 length2 = offsets.Length

		if (local10 >= length2)
            goto INSN_18387BBBD
        endif
		RootMotion.FinalIK.Recoil/RecoilOffset recoilOffset = offsets[local10]
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBodyBipedIK5.solver
		ulong local93 = 0
		System.Single single7 = this.w
		System.Single length3 = this.length
		System.Single endTime = this.endTime

		System.Single time3 = UnityEngine.Time.time

		recoilOffset.Apply(solver6, local83, single7, length3, endTime) //(IKSolverFullBodyBiped solver, Quaternion rotation, Single masterWeight, Single length, Single timeLeft)
		local10 += 1

		INSN_18387BBBD:

		if (this.handRotationsSet != local10)
            goto INSN_18387BC38
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BBEF
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBodyBipedIK6.solver

		RootMotion.FinalIK.IKEffector leftHandEffector = solver7.leftHandEffector

		INSN_18387BBEF:
		System.Single single8 = leftHandEffector.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector = single8.rightHandEffector
		UnityEngine.Transform bone = rightHandEffector.bone

		UnityEngine.Quaternion rotation2 = single8.rotation
		this.primaryHandRotation = constant81

		INSN_18387BC38:
		this.handRotationsSet = local10

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single9 = this.handRotationOffset.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Euler()

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Lerp()
		this.rotationOffset = constant85

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()
		this.handRotation = constant87

		if (this.twoHanded == local10)
            goto INSN_18387C2D4
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BD55
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver8 = fullBodyBipedIK7.solver

		RootMotion.FinalIK.IKEffector leftHandEffector2 = solver8.leftHandEffector

		INSN_18387BD55:
		System.Single single10 = leftHandEffector2.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector2 = single10.rightHandEffector
		UnityEngine.Transform bone2 = rightHandEffector2.bone

		UnityEngine.Quaternion rotation3 = single10.rotation

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK8 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BDD7
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver9 = fullBodyBipedIK8.solver

		RootMotion.FinalIK.IKEffector rightHandEffector3 = solver9.rightHandEffector

		INSN_18387BDD7:
		System.Single single11 = rightHandEffector3.rotation.w

		RootMotion.FinalIK.IKEffector leftHandEffector3 = single11.leftHandEffector
		UnityEngine.Transform bone3 = leftHandEffector3.bone

		UnityEngine.Vector3 position2 = single11.position
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK9 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BE4E
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver10 = fullBodyBipedIK9.solver

		RootMotion.FinalIK.IKEffector leftHandEffector4 = solver10.leftHandEffector

		INSN_18387BE4E:
		System.Single single12 = leftHandEffector4.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector4 = single12.rightHandEffector
		UnityEngine.Transform bone4 = rightHandEffector4.bone

		UnityEngine.Vector3 position3 = single12.position

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK10 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BF1E
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver11 = fullBodyBipedIK10.solver

		RootMotion.FinalIK.IKEffector leftHandEffector5 = solver11.leftHandEffector

		INSN_18387BF1E:
		System.Single single13 = leftHandEffector5.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector5 = single13.rightHandEffector
		UnityEngine.Transform bone5 = rightHandEffector5.bone

		UnityEngine.Quaternion rotation4 = single13.rotation

		UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK11 = this.ik

		if (this.handedness == local10)
            goto INSN_18387BFA0
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver12 = fullBodyBipedIK11.solver

		RootMotion.FinalIK.IKEffector rightHandEffector6 = solver12.rightHandEffector

		INSN_18387BFA0:
		System.Single single14 = rightHandEffector6.rotation.w

		RootMotion.FinalIK.IKEffector leftHandEffector6 = single14.leftHandEffector
		UnityEngine.Transform bone6 = leftHandEffector6.bone

		UnityEngine.Quaternion rotation5 = single14.rotation

		UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK12 = this.ik
		this.secondaryHandRelativeRotation = constant123

		if (this.handedness == local10)
            goto INSN_18387C032
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver13 = fullBodyBipedIK12.solver

		RootMotion.FinalIK.IKEffector leftHandEffector7 = solver13.leftHandEffector

		INSN_18387C032:
		System.Single single15 = leftHandEffector7.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector7 = single15.rightHandEffector
		UnityEngine.Transform bone7 = rightHandEffector7.bone

		UnityEngine.Vector3 position4 = single15.position
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK13 = this.ik

		if (this.handedness == local10)
            goto INSN_18387C0A9
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver14 = fullBodyBipedIK13.solver

		RootMotion.FinalIK.IKEffector leftHandEffector8 = solver14.leftHandEffector

		INSN_18387C0A9:
		System.Single single16 = leftHandEffector8.rotation.w

		RootMotion.FinalIK.IKEffector rightHandEffector8 = single16.rightHandEffector

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK14 = this.ik

		if (this.handedness == local10)
            goto INSN_18387C173
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver15 = fullBodyBipedIK14.solver

		RootMotion.FinalIK.IKEffector rightHandEffector9 = solver15.rightHandEffector

		INSN_18387C173:
		System.Single single17 = rightHandEffector9.rotation.w

		RootMotion.FinalIK.IKEffector leftHandEffector9 = single17.leftHandEffector
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK15 = this.ik

		if (this.handedness == local10)
            goto INSN_18387C1D5
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver16 = fullBodyBipedIK15.solver

		RootMotion.FinalIK.IKEffector rightHandEffector10 = solver16.rightHandEffector

		INSN_18387C1D5:
		System.Single single18 = rightHandEffector10.rotation.w

		RootMotion.FinalIK.IKEffector leftHandEffector10 = single18.leftHandEffector
		UnityEngine.Transform bone8 = leftHandEffector10.bone

		UnityEngine.Vector3 position5 = single18.position
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK16 = this.ik

		if (this.handedness == local10)
            goto INSN_18387C24C
        endif
		RootMotion.FinalIK.IKSolverFullBodyBiped solver17 = fullBodyBipedIK16.solver

		RootMotion.FinalIK.IKEffector rightHandEffector11 = solver17.rightHandEffector

		INSN_18387C24C:
		System.Single single19 = rightHandEffector11.rotation.w

		RootMotion.FinalIK.IKEffector leftHandEffector11 = single19.leftHandEffector
		System.Single single20 = leftHandEffector11.positionOffset.z
		leftHandEffector9.positionOffset.z = single20

		INSN_18387C2D4:
		RootMotion.FinalIK.AimIK aimIK8 = this.aimIK
		ulong local238 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(aimIK8, local238) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_18387C40E
        endif

		if (this.aimIKSolvedLast == local10)
            goto INSN_18387C40E
        endif
		RootMotion.FinalIK.AimIK aimIK9 = this.aimIK
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK17 = this.ik
		RootMotion.FinalIK.IKSolverAim solver18 = aimIK9.solver
		RootMotion.BipedReferences references3 = fullBodyBipedIK17.references
		UnityEngine.Transform root3 = references3.root

		UnityEngine.Quaternion rotation6 = aimIK8.rotation

		UnityEngine.Quaternion quaternion10 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion11 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion12 = UnityEngine.Quaternion.op_Multiply()
		System.Single single21 = this.aimIKAxis.z

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single22 = vector34.z
		solver18.axis.z = single22

		INSN_18387C3FC:

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.rotationOffset = constant165

		INSN_18387C40E:
		return

		INSN_18387C45B:

		INSN_18387C467:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void AfterFBBIK()
		ulong local1 = 0

		System.Single time = UnityEngine.Time.time

		if (time < this.endTime)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		    if (this.handedness != 0)
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		        RootMotion.FinalIK.IKEffector leftHandEffector = solver.leftHandEffector
		    else
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK.solver

		        RootMotion.FinalIK.IKEffector rightHandEffector = solver2.rightHandEffector
		    endif
            
		    UnityEngine.Transform bone = rightHandEffector.bone
		    UnityEngine.Quaternion handRotation = this.handRotation

		    bone.rotation = handRotation

		    if (this.twoHanded == False)
                goto INSN_18387B125
            endif
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik

		    if (this.handedness == 0)
                goto INSN_18387B05A
            endif
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK2.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector2 = solver3.rightHandEffector

		    INSN_18387B05A:
		    System.Single single = rightHandEffector2.rotation.w

		    RootMotion.FinalIK.IKEffector leftHandEffector2 = single.leftHandEffector
		    UnityEngine.Transform bone2 = leftHandEffector2.bone
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik

		    if (this.handedness == 0)
                goto INSN_18387B0AD
            endif
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK3.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector3 = solver4.leftHandEffector

		    INSN_18387B0AD:
		    System.Single single2 = leftHandEffector3.rotation.w

		    RootMotion.FinalIK.IKEffector rightHandEffector3 = single2.rightHandEffector
		    UnityEngine.Transform bone3 = rightHandEffector3.bone

		    UnityEngine.Quaternion rotation = .rotation
		    UnityEngine.Quaternion secondaryHandRelativeRotation = this.secondaryHandRelativeRotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()

		    bone2.set_rotation()

		    INSN_18387B125:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void AfterAimIK()

		if (this.aimIKSolvedLast != False)
		    RootMotion.FinalIK.AimIK aimIK = this.aimIK
		    RootMotion.FinalIK.IKSolverAim solver = aimIK.solver
		    System.Single single = this.aimIKAxis.z
		    solver.axis.z = single
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	RootMotion.FinalIK.IKEffector get_primaryHandEffector()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		if (this.handedness != 0)
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector = solver.leftHandEffector
		    return leftHandEffector
		endif
        
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKEffector rightHandEffector = solver2.rightHandEffector
		return rightHandEffector
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	RootMotion.FinalIK.IKEffector get_secondaryHandEffector()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		if (this.handedness != 0)
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector = solver.rightHandEffector
		    return rightHandEffector
		endif
        
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKEffector leftHandEffector = solver2.leftHandEffector
		return leftHandEffector
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	UnityEngine.Transform get_primaryHand()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		if (this.handedness != 0)
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector = solver.leftHandEffector
		else
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector = solver2.rightHandEffector
		endif
        
		UnityEngine.Transform bone = rightHandEffector.bone
		return bone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	UnityEngine.Transform get_secondaryHand()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		if (this.handedness != 0)
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector rightHandEffector = solver.rightHandEffector
		else
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK.solver

		    RootMotion.FinalIK.IKEffector leftHandEffector = solver2.leftHandEffector
		endif
        
		UnityEngine.Transform bone = leftHandEffector.bone
		return bone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)
		ulong local5 = 0

		if (boolean != False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'ModifyOffset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_18387B5A9
                endif
		    endif
            
		    solver.OnPreUpdate = local5
		endif
        
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(fullBodyBipedIK3, local15) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18387B589
        endif

		if (this.initiated == local5)
            goto INSN_18387B589
        endif
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK4.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver2.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate2 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate2..ctor(this, {'AfterFBBIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Remove(onPostUpdate, updateDelegate2) //(Delegate source, Delegate value)

		if (delegate2 == 0)
            goto INSN_18387B4D8
        endif

		if (delegate2 == 0)
            goto INSN_18387B5BE
        endif

		INSN_18387B4D8:
		solver2.OnPostUpdate = delegate2
		RootMotion.FinalIK.AimIK aimIK = this.aimIK
		ulong local26 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(aimIK, local26) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_18387B589
        endif
		RootMotion.FinalIK.AimIK aimIK2 = this.aimIK
		RootMotion.FinalIK.IKSolverAim solver3 = aimIK2.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate2 = solver3.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate3 = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate3..ctor(this, {'AfterAimIK' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate3 = System.Delegate.Remove(onPostUpdate2, updateDelegate3) //(Delegate source, Delegate value)

		if (delegate3 == 0)
            goto INSN_18387B579
        endif

		if (delegate3 == 0)
            goto INSN_18387B5B5
        endif

		INSN_18387B579:
		solver3.OnPostUpdate = delegate3

		INSN_18387B589:
		return
		throw new System.NullReferenceException()

		INSN_18387B5A9:

		INSN_18387B5BE:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil
	System.Void .ctor()
		this.twoHanded = True
		this.magnitudeRandom = 0.1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.magnitudeMlp = 1
		this.endTime = -1
		this.rotationOffset = constant3
		this.length = 1

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.weight = 1
		this.primaryHandRotation = constant4

		base..ctor()
		return


