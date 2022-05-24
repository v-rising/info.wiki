Type: Arm


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	UnityEngine.Vector3 get_position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void set_position(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<position>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	UnityEngine.Quaternion get_rotation()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void set_rotation(UnityEngine.Quaternion value)
		this.<rotation>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_shoulder()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local2 = bones[0]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_upperArm()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Boolean hasShoulder = this.hasShoulder
		System.Boolean local4 = hasShoulder != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[]
		return local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_forearm()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Boolean hasShoulder = this.hasShoulder
		System.Boolean local4 = hasShoulder != False
		local4 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[]
		return local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_hand()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Boolean hasShoulder = this.hasShoulder
		System.Boolean local4 = hasShoulder != False
		System.Int64 local6 = 48
		RootMotion.FinalIK.IKSolverVR/VirtualBone local7 = bones[local6]
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void OnRead(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasChest, System.Boolean hasNeck, System.Boolean hasShoulders, System.Boolean hasToes, System.Boolean hasLegs, System.Int32 rootIndex, System.Int32 index)
		System.Int32 length = positions.Length
		System.Int32 length2 = rotations.Length
		 += 2
		 += VirtualBone
		 += VirtualBone
		 += VirtualBone
		 += 2
		 += VirtualBone

		if ( == 0)
		    this.IKPosition.z = VirtualBone
		    this.hasShoulder = VirtualBone
		    this.IKRotation = 
		    this.<rotation>k__BackingField = 
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] local12 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[0]
		    this.bones = local12
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones

		    if (this.hasShoulder == False)
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone..ctor()

		        if (virtualBone != 0)

		            if (virtualBone == 0)
                        goto INSN_1839E6A83
                    endif
		        endif
                
		        bones[0] = virtualBone
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone2..ctor()

		        if (virtualBone2 == 0)
                    goto INSN_1839E6242
                endif

		        if (virtualBone2 == 0)
                    goto INSN_1839E6AA3
                endif

		        INSN_1839E6242:
		        bones2[1] = virtualBone2
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone3..ctor()

		        if (virtualBone3 == 0)
                    goto INSN_1839E62C1
                endif

		        if (virtualBone3 == 0)
                    goto INSN_1839E6AC3
                endif

		        INSN_1839E62C1:
		    else
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone4..ctor()

		        if (virtualBone4 != 0)

		            if (virtualBone4 == 0)
                        goto INSN_1839E6AE3
                    endif
		        endif
                
		        bones[0] = virtualBone4
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone5..ctor()

		        if (virtualBone5 == 0)
                    goto INSN_1839E63A7
                endif

		        if (virtualBone5 == 0)
                    goto INSN_1839E6B03
                endif

		        INSN_1839E63A7:
		        bones4[1] = virtualBone5
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone6..ctor()

		        if (virtualBone6 == 0)
                    goto INSN_1839E6422
                endif

		        if (virtualBone6 == 0)
                    goto INSN_1839E6B23
                endif

		        INSN_1839E6422:
		        bones5[2] = virtualBone6
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone7 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone7..ctor()

		        if (virtualBone7 == 0)
                    goto INSN_1839E64A1
                endif

		        if (virtualBone7 == 0)
                    goto INSN_1839E6B43
                endif

		        INSN_1839E64A1:
		    endif
            
		    bones6[3] = virtualBone7
		    UnityEngine.Quaternion local33 = rotations[0]

		    UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    System.Single single = forward.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Quaternion rootRotation = this.rootRotation
		    System.Single single2 = vector3.z

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Quaternion rootRotation2 = this.rootRotation
		    System.Single single3 = vector32.z
		    this.chestForwardAxis.z = single3

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		    UnityEngine.Quaternion local50 = rotations[0]

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single4 = up.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = vector33.z

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single6 = vector34.z
		    this.chestUpAxis.z = single6

		    UnityEngine.Vector3 axisVectorToDirection = RootMotion.AxisTools.GetAxisVectorToDirection()
		    System.Single single7 = axisVectorToDirection.z

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single8 = vector35.z
		      = single2 * .
		    ulong local66 = 0

		    if (local66 <= constant97)
                goto INSN_1839E66F3
            endif

		    INSN_1839E66F3:

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse(local50) //(Quaternion rotation)

		    UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single9 = vector36.z

		    UnityEngine.Vector3 vector37 = UnityEngine.Vector3.Cross()
		    System.Single single10 = vector37.z
		    this.upperArmBendAxis.z = single10
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones

		if (this.hasShoulder != False)
            goto INSN_1839E691C
        endif
		RootMotion.FinalIK.IKSolverVR/VirtualBone local77 = bones7[0]

		local77.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local80 = bones8[1]

		local80.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones9 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local83 = bones9[2]

		local83.Read()
		return

		INSN_1839E691C:
		RootMotion.FinalIK.IKSolverVR/VirtualBone local85 = bones9[0]

		local85.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones10 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local88 = bones10[1]

		local88.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones11 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local92 = bones11[2]

		local92.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones12 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local96 = bones12[3]
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void PreSolve()
		UnityEngine.Transform target = this.target
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform target2 = this.target

		    UnityEngine.Vector3 position = .position
		    UnityEngine.Transform target3 = this.target
		    System.Single single = position.z
		    this.IKPosition.z = single

		    UnityEngine.Quaternion rotation = .rotation
		    this.IKRotation = constant14
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Boolean hasShoulder = this.hasShoulder
		ulong local14 = 0
		System.Boolean local15 = hasShoulder != False
		System.Int64 local17 = 48
		RootMotion.FinalIK.IKSolverVR/VirtualBone local18 = bones[local17]
		System.Single single2 = this.IKPosition.z
		System.Single single3 = local18.solverPosition.z

		UnityEngine.Vector3 vector3 = RootMotion.V3Tools.Lerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Boolean hasShoulder2 = this.hasShoulder
		System.Single single4 = vector3.z
		this.<position>k__BackingField.z = single4
		System.Boolean local26 = hasShoulder2 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local27 = bones2[local17]
		UnityEngine.Quaternion iKRotation = this.IKRotation
		UnityEngine.Quaternion solverRotation = local27.solverRotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.Lerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		this.<rotation>k__BackingField = constant29
		RootMotion.FinalIK.IKSolverVR/VirtualBone local33 = bones3[0]

		UnityEngine.Vector3 normalized = .normalized
		System.Single single5 = normalized.z
		local33.axis.z = single5
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Boolean hasShoulder3 = this.hasShoulder
		System.Boolean local39 = hasShoulder3 != False
		System.Int64 local41 = 40
		RootMotion.FinalIK.IKSolverVR/VirtualBone local42 = bones4[local41]
		UnityEngine.Quaternion solverRotation2 = local42.solverRotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse(solverRotation) //(Quaternion rotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		System.Boolean hasShoulder4 = this.hasShoulder
		System.Boolean local48 = hasShoulder4 != False
		local48 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone local49 = bones5[local41]
		UnityEngine.Quaternion solverRotation3 = local49.solverRotation

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		this.forearmRelToUpperArm = constant52
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void ApplyOffsets()
		System.Single single = this.handPositionOffset.z
		System.Single single2 = this.<position>k__BackingField.z
		this.<position>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void Stretching()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Boolean hasShoulder = this.hasShoulder
		System.Int32 length = bones.Length
		System.Boolean local5 = hasShoulder != False
		System.Int64 local7 = 40
		RootMotion.FinalIK.IKSolverVR/VirtualBone local8 = bones[local7]
		System.Boolean local10 = hasShoulder != False
		local10 += 1
		System.Int64 local11 = 48
		RootMotion.FinalIK.IKSolverVR/VirtualBone local12 = bones[local7]

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single armLengthMlp = this.armLengthMlp
		System.Int32 56 = 56

		if (local12 != 0)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    System.Boolean hasShoulder2 = this.hasShoulder
		    System.Int32 length2 = bones2.Length
		    System.Boolean local21 = hasShoulder2 != False
		    local21 += 1
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local22 = bones2[local7]
		    System.Boolean local23 = hasShoulder2 != False
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local24 = bones2[local7]
		    System.Boolean local27 = hasShoulder2 != False
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local28 = bones2[local11]
		    System.Single single = local22.solverPosition.z
		    local22.solverPosition.z = single
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		    System.Boolean hasShoulder3 = this.hasShoulder
		    System.Boolean local34 = hasShoulder3 != False
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local35 = bones3[local11]
		    System.Single single2 = local35.solverPosition.z
		    local35.solverPosition.z = single2
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Boolean hasShoulder4 = this.hasShoulder
		System.Boolean local39 = hasShoulder4 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local40 = bones4[local7]

		System.Single single3 = UnityEngine.Vector3.Distance()
		UnityEngine.AnimationCurve stretchCurve = this.stretchCurve

		System.Single single4 = stretchCurve.Evaluate(single3) //(Single time)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		armLengthMlp = single4
		System.Single local49 = armLengthMlp * this.positionWeight
		System.Boolean hasShoulder5 = this.hasShoulder
		System.Int32 length3 = bones5.Length
		System.Boolean local52 = hasShoulder5 != False
		local52 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone local53 = bones5[local7]
		System.Boolean local54 = hasShoulder5 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local55 = bones5[local7]
		single4 = single3
		System.Boolean local58 = hasShoulder5 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local59 = bones5[local11]
		single4 = single3
		System.Single single5 = local53.solverPosition.z
		local49 = single3
		single4 = local49
		local53.solverPosition.z = single5
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		System.Boolean hasShoulder6 = this.hasShoulder
		System.Boolean local65 = hasShoulder6 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local66 = bones6[local11]
		System.Single single6 = local66.solverPosition.z
		single4 = single3
		local66.solverPosition.z = single6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void Solve(System.Boolean isLeft)
		ulong local3 = 0
		System.Single single = this.chestForwardAxis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		System.Single single3 = this.chestUpAxis.z

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector32.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		this.chestRotation = constant5

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single5 = forward.z

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single6 = vector33.z
		this.chestForward.z = single6

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single7 = up.z

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single8 = vector34.z
		this.chestUp.z = single8

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Boolean hasShoulder = this.hasShoulder
		ulong local31 = 0
		ulong local32 = 0

		if (hasShoulder != False)
		    System.Single shoulderRotationWeight = this.shoulderRotationWeight

		    if (shoulderRotationWeight > local32)

		        if ( < 1)
		            RootMotion.FinalIK.IKSolverVR/Arm/ShoulderRotationMode shoulderRotationMode = this.shoulderRotationMode

		            if (shoulderRotationMode == 0)
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		                RootMotion.FinalIK.IKSolverVR/VirtualBone local37 = bones[0]
		                System.Single single9 = local37.solverPosition.z
		                System.Single single10 = this.<position>k__BackingField.z

		                UnityEngine.Vector3 normalized = local37.normalized
		                System.Single single11 = normalized.z

		                if (isLeft != False)
		                else
		                endif
                        
		                System.Single single12 = this.chestUp.z

		                UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(single10, local3) //(Single angle, Vector3 axis)

		                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		                UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single13 = vector35.z

		                UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		                System.Single single14 = up2.z
		                  = single13 * .

		                if (isLeft == False)
                            goto INSN_1839E73EF
                        endif

		                INSN_1839E73EF:

		                System.Single single15 = this.DamperValue()
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		                RootMotion.FinalIK.IKSolverVR/VirtualBone local61 = bones2[0]

		                UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single16 = vector36.z

		                UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		                UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.AngleAxis()

		                UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward

		                UnityEngine.Vector3 vector37 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Vector3 vector38 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.FromToRotation()

		                if (isLeft != False)
                            goto INSN_1839E755F
                        endif

		                INSN_1839E755F:

		                UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.AngleAxis()

		                UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()

		                if (isLeft == False)
                            goto INSN_1839E75C6
                        endif

		                INSN_1839E75C6:

		                UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.AngleAxis()

		                UnityEngine.Quaternion quaternion10 = UnityEngine.Quaternion.op_Multiply()
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		                RootMotion.FinalIK.IKSolverVR/VirtualBone local95 = bones3[0]
		                System.Single single17 = this.<position>k__BackingField.z

		                if (isLeft == False)
                            goto INSN_1839E7693
                        endif
		                single17 = local97
		                System.Single single18 = this.<position>k__BackingField.z

		                UnityEngine.Vector3 right = UnityEngine.Vector3.right

		                INSN_1839E7693:

		                UnityEngine.Vector3 left = UnityEngine.Vector3.left
		                System.Single single19 = left.z

		                UnityEngine.Vector3 vector39 = UnityEngine.Quaternion.op_Multiply()
		                System.Single mag = this.<mag>k__BackingField
		                System.Single single20 = vector39.z
		                  = mag * .

		                UnityEngine.Quaternion quaternion11 = UnityEngine.Quaternion.Inverse()

		                UnityEngine.Vector3 vector310 = UnityEngine.Quaternion.op_Multiply()

		                System.Single single21 = UnityEngine.Mathf.Clamp()
		                System.Int32 2 = 2

		                System.Single single22 = RootMotion.Interp.Float(single21, 2) //(Single t, InterpolationMode mode)

		                System.Single single23 = UnityEngine.Mathf.Lerp(-15, 75, single22) //(Single a, Single b, Single t)
		                ulong local120 = 0

		                UnityEngine.Vector3 right2 = UnityEngine.Vector3.right

		                UnityEngine.Vector3 vector311 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Quaternion quaternion12 = UnityEngine.Quaternion.AngleAxis(single23, local120) //(Single angle, Vector3 axis)

		                UnityEngine.Quaternion quaternion13 = UnityEngine.Quaternion.op_Multiply()
		                System.Single shoulderRotationWeight2 = this.shoulderRotationWeight
		                System.Single local131 = shoulderRotationWeight2 * this.positionWeight

		                if (1 <= local131)
                            goto INSN_1839E78CF
                        endif
		                ulong local132 = 0

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		                System.Single positionWeight = this.positionWeight
		                System.Single local135 = positionWeight * this.shoulderRotationWeight

		                UnityEngine.Quaternion quaternion14 = UnityEngine.Quaternion.Lerp()

		                INSN_1839E78CF:
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones

		                RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateBy(bones4, local132) //(VirtualBone[] bones, Quaternion rotation)

		                this.Stretching()
		                System.Single single24 = this.<position>k__BackingField.z

		                RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm = this.upperArm

		                UnityEngine.Vector3 bendNormal = this.GetBendNormal()
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		                System.Single single25 = this.<position>k__BackingField.z
		                System.Single positionWeight2 = this.positionWeight

		                RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		                System.Single local151 = single23 * this.positionWeight
		                ulong local153 = 0
		                System.Single local154 = local151 * this.shoulderRotationWeight
		                System.Single local155 = local154 * this.shoulderTwistWeight
		                positionWeight2 = local155

		                System.Single single26 = UnityEngine.Mathf.Clamp(positionWeight2, local153, 180) //(Single value, Single min, Single max)
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		                RootMotion.FinalIK.IKSolverVR/VirtualBone local158 = bones6[0]

		                if (isLeft == False)
                            goto INSN_1839E7A51
                        endif

		                INSN_1839E7A51:

		                UnityEngine.Vector3 vector312 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Quaternion quaternion15 = UnityEngine.Quaternion.AngleAxis()
		                RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		                RootMotion.FinalIK.IKSolverVR/VirtualBone local168 = bones7[0]

		                UnityEngine.Quaternion quaternion16 = UnityEngine.Quaternion.op_Multiply()
		                local158.solverRotation = constant86

		                RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm2 = this.upperArm

		                RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm3 = this.upperArm

		                RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm4 = this.upperArm

		                if (isLeft == False)
                            goto INSN_1839E7B77
                        endif
		                System.Single single27 = upperArm4.axis.z

		                INSN_1839E7B77:

		                UnityEngine.Vector3 vector313 = UnityEngine.Quaternion.op_Multiply()

		                UnityEngine.Quaternion quaternion17 = UnityEngine.Quaternion.AngleAxis()

		                RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm5 = this.upperArm

		                UnityEngine.Quaternion quaternion18 = UnityEngine.Quaternion.op_Multiply()
		                upperArm2.solverRotation = constant94
		            endif
                    

		            if (shoulderRotationMode != 1)
                        goto INSN_1839E86AE
                    endif
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local192 = bones8[0]

		            RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm6 = this.upperArm
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones9 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local197 = bones9[0]
		            System.Single single28 = local197.solverPosition.z
		            System.Single single29 = upperArm6.solverPosition.z

		            UnityEngine.Vector3 normalized2 = bones9.normalized
		            System.Single single30 = normalized2.z
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones10 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local205 = bones10[0]
		            System.Single single31 = local205.solverPosition.z

		            UnityEngine.Quaternion quaternion19 = UnityEngine.Quaternion.FromToRotation()
		            ulong local210 = 0

		            UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		            System.Single shoulderRotationWeight3 = this.shoulderRotationWeight
		            System.Single local213 = shoulderRotationWeight3 * this.positionWeight

		            UnityEngine.Quaternion quaternion20 = UnityEngine.Quaternion.Slerp()
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones11 = this.bones

		            RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateBy(bones11, local210) //(VirtualBone[] bones, Quaternion rotation)

		            this.Stretching()
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones12 = this.bones
		            System.Single single32 = this.<position>k__BackingField.z

		            RootMotion.FinalIK.IKSolverVR/VirtualBone forearm = this.forearm
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones13 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local223 = bones13[0]
		            System.Single single33 = local223.solverPosition.z
		            shoulderRotationWeight = local213

		            RootMotion.FinalIK.IKSolverVR/VirtualBone hand = this.hand
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones14 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local229 = bones14[0]
		            local213 = shoulderRotationWeight
		            System.Single single34 = local229.solverPosition.z
		            shoulderRotationWeight = local213

		            UnityEngine.Vector3 vector314 = UnityEngine.Vector3.Cross()
		            System.Single single35 = vector314.z
		            System.Int32 3 = 3
		            System.Int32 2 = 2
		            System.Single shoulderRotationWeight4 = this.shoulderRotationWeight
		            System.Single local237 = shoulderRotationWeight4 * this.positionWeight

		            RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		            System.Single single36 = this.<position>k__BackingField.z

		            RootMotion.FinalIK.IKSolverVR/VirtualBone upperArm7 = this.upperArm
		            local237 = shoulderRotationWeight

		            UnityEngine.Vector3 bendNormal2 = this.GetBendNormal()
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones15 = this.bones
		            System.Single single37 = this.<position>k__BackingField.z
		            System.Single positionWeight3 = this.positionWeight

		            RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		            System.Single single38 = this.chestUp.z

		            UnityEngine.Quaternion quaternion21 = UnityEngine.Quaternion.LookRotation()

		            UnityEngine.Quaternion quaternion22 = UnityEngine.Quaternion.Inverse()
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones16 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local257 = bones16[0]

		            UnityEngine.Vector3 vector315 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Vector3 vector316 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single39 = vector316.z
		            RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones17 = this.bones
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local266 = bones17[0]

		            UnityEngine.Vector3 vector317 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Vector3 vector318 = UnityEngine.Quaternion.op_Multiply()
		            single39 = shoulderRotationWeight

		            System.Single single40 = UnityEngine.Mathf.DeltaAngle(shoulderRotationWeight, single39) //(Single current, Single target)

		            if (isLeft == False)
                        goto INSN_1839E830A
                    endif

		            INSN_1839E830A:
		            System.Single local277 = single40 * this.shoulderRotationWeight



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void ResetOffsets()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.handPositionOffset.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void Write(UnityEngine.Vector3[]& solvedPositions, UnityEngine.Quaternion[]& solvedRotations)
		System.Boolean hasShoulder = this.hasShoulder

		if (hasShoulder != False)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		    System.Int32 index = this.index
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local6 = bones[0]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    System.Int32 index2 = this.index
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local10 = bones2[0]
		    bones2 += bones2
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		System.Boolean local15 = hasShoulder != False
		System.Int64 local17 = 40
		RootMotion.FinalIK.IKSolverVR/VirtualBone local18 = bones3[local17]
		System.Int32 index3 = this.index
		index3 += 1
		System.Single single = local18.solverPosition.z
		hasShoulder. = single
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Boolean hasShoulder2 = this.hasShoulder
		System.Boolean local23 = hasShoulder2 != False
		local23 += 1
		System.Int64 local24 = 48
		RootMotion.FinalIK.IKSolverVR/VirtualBone local25 = bones4[local17]
		System.Int32 index4 = this.index
		index4 += 2
		System.Single single2 = local25.solverPosition.z
		bones4[1] = single2
		System.Boolean hasShoulder3 = this.hasShoulder
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		System.Boolean local30 = hasShoulder3 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local32 = bones5[local24]
		System.Int32 index5 = this.index
		index5 += 3
		System.Single single3 = local32.solverPosition.z
		bones5[1] = single3
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		System.Boolean hasShoulder4 = this.hasShoulder
		System.Boolean local37 = hasShoulder4 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local38 = bones6[local17]
		System.Int32 index6 = this.index
		index6 += 1
		index6 += 2
		index6 += index6
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		System.Boolean hasShoulder5 = this.hasShoulder
		System.Boolean local43 = hasShoulder5 != False
		local43 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone local44 = bones7[local17]
		System.Int32 index7 = this.index
		index7 += 2
		index7 += 2
		index7 += index7
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		System.Boolean hasShoulder6 = this.hasShoulder
		System.Boolean local50 = hasShoulder6 != False
		RootMotion.FinalIK.IKSolverVR/VirtualBone local51 = bones8[local24]
		bones8 += bones8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Single DamperValue(System.Single value, System.Single min, System.Single max, System.Single weight)
		value = max
		System.Single local5 = value * 0.5
		System.Single local6 = value * 0.5
		ulong local8 = 0
		local5 = local6

		System.Single single = UnityEngine.Mathf.Clamp(local5, local8, 1) //(Single value, Single min, Single max)
		System.Int32 2 = 2

		System.Single single2 = RootMotion.Interp.Float(single, 2) //(Single t, InterpolationMode mode)
		single2 = min

		System.Single single3 = UnityEngine.Mathf.Lerp(single2, max, single2) //(Single a, Single b, Single t)
		return single3



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	UnityEngine.Vector3 GetBendNormal(UnityEngine.Vector3 dir)
		  = dir.
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		      = dir.

		    UnityEngine.Vector3 position = .position
		      = dir.
		      = position.
		    System.Single single = position.z
		    dir. = single
		endif
        
		  = dir.
		  = boolean.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		  = dir.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 normalized = .normalized

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()

		UnityEngine.Vector3 back = UnityEngine.Vector3.back

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		  = dir.

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		  = dir.

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.FromToRotation()

		UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		  = dir.

		UnityEngine.Vector3 vector37 = UnityEngine.Quaternion.op_Multiply()
		  = dir.
		  = dir.

		UnityEngine.Vector3 vector38 = UnityEngine.Quaternion.op_Multiply()
		  = dir.
		  = dir.

		UnityEngine.Vector3 vector39 = UnityEngine.Quaternion.op_Multiply()
		  = dir.
		ulong local57 = 0
		  = dir.

		UnityEngine.Vector3 vector310 = UnityEngine.Vector3.Slerp()
		  = dir.

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.AngleAxis()

		UnityEngine.Vector3 vector311 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector312 = UnityEngine.Vector3.Cross()
		System.Single single2 = vector312.z
		this. = single2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void Visualize(RootMotion.FinalIK.IKSolverVR/VirtualBone bone1, RootMotion.FinalIK.IKSolverVR/VirtualBone bone2, RootMotion.FinalIK.IKSolverVR/VirtualBone bone3, UnityEngine.Color color)
		System.Single single = bone1.solverPosition.z
		System.Single single2 = bone2.solverPosition.z

		UnityEngine.Debug.DrawLine()
		System.Single single3 = bone3.solverPosition.z
		System.Single single4 = bone2.solverPosition.z

		UnityEngine.Debug.DrawLine()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Arm
	System.Void .ctor()
		this.positionWeight = 1
		this.rotationWeight = 1
		this.shoulderRotationWeight = 1
		this.shoulderTwistWeight = 1

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.wristToPalmAxis.z = single

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single2 = zero2.z
		this.palmToThumbAxis.z = single2
		this.armLengthMlp = 1
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.stretchCurve = animationCurve

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotation = constant10

		UnityEngine.Vector3 back = UnityEngine.Vector3.back
		System.Single single3 = back.z
		this.bendDirection.z = single3

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.chestRotation = constant13

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.forearmRelToUpperArm = constant16
		ulong local18 = 0
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] local19 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[local18]
		this.bones = local19

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		this.index = 4294967295
		this.rootRotation = constant21

		base..ctor()
		return


