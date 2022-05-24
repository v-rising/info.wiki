Type: IKSolverLimb


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void MaintainRotation()

		if ( != 0)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		    UnityEngine.Transform transform = bone3.transform

		    UnityEngine.Quaternion rotation = .rotation
		    this.maintainRotationFor1Frame = True
		    this.maintainRotation = constant5
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void MaintainBend()

		if ( != 0)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1

		    UnityEngine.Vector3 bendNormalFromCurrentRotation = .GetBendNormalFromCurrentRotation()
		    System.Single single = bendNormalFromCurrentRotation.z
		    this.animationNormal.z = single
		    this.maintainBendFor1Frame = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void OnInitiateVirtual()
		UnityEngine.Transform root = this.root

		UnityEngine.Quaternion rotation = .rotation
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		this.defaultRootRotation = constant5
		UnityEngine.Transform transform = bone1.transform

		UnityEngine.Transform parent = transform.parent
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local9) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		    UnityEngine.Transform transform2 = bone12.transform

		    UnityEngine.Transform parent2 = transform2.parent

		    UnityEngine.Quaternion rotation2 = transform2.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    this.parentDefaultRotation = constant19
		endif
        
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3

		RootMotion.FinalIK.RotationLimit rotationLimit = bone3.rotationLimit
		ulong local26 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(rotationLimit, local26) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184F6C73D
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3

		RootMotion.FinalIK.RotationLimit rotationLimit2 = bone32.rotationLimit

		rotationLimit2.Disable()

		INSN_184F6C73D:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone33 = this.bone3
		UnityEngine.Transform transform3 = bone33.transform

		UnityEngine.Quaternion rotation3 = rotationLimit2.rotation
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		this.bone3DefaultRotation = constant31
		UnityEngine.Transform transform4 = bone2.transform

		UnityEngine.Vector3 position = rotationLimit2.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone13 = this.bone1
		UnityEngine.Transform transform5 = bone13.transform

		UnityEngine.Vector3 position2 = rotationLimit2.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone34 = this.bone3
		UnityEngine.Transform transform6 = bone34.transform

		UnityEngine.Vector3 position3 = rotationLimit2.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		UnityEngine.Transform transform7 = bone22.transform

		UnityEngine.Vector3 position4 = rotationLimit2.position

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		System.Single single = vector3.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		if (boolean3 == False)
            goto INSN_184F6C931
        endif
		this.bendNormal.z = single

		INSN_184F6C931:
		System.Single single2 = this.bendNormal.z
		this.animationNormal.z = single2

		this.StoreAxisDirections()

		this.StoreAxisDirections()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void OnUpdateVirtual()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (iKPositionWeight > local2)
		    System.Single bendModifierWeight = this.bendModifierWeight
		    ulong local5 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(bendModifierWeight, local5, 1) //(Single value, Single min, Single max)
		    this.bendModifierWeight = single
		    ulong local8 = 0
		    System.Single maintainRotationWeight = this.maintainRotationWeight

		    System.Single single2 = UnityEngine.Mathf.Clamp(maintainRotationWeight, local8, 1) //(Single value, Single min, Single max)
		    System.Single single3 = this.bendNormal.z
		    this.maintainRotationWeight = single2
		    this._bendNormal.z = single3

		    UnityEngine.Vector3 modifiedBendNormal = .GetModifiedBendNormal()
		    System.Single single4 = modifiedBendNormal.z
		    this.bendNormal.z = single4
		endif
        
		System.Single local16 = iKPositionWeight * this.maintainRotationWeight

		if (local16 <= local2)
            goto INSN_184F6CB61
        endif

		if (this.maintainRotationFor1Frame == False)
            goto INSN_184F6CB2E
        endif

		INSN_184F6CB2E:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		UnityEngine.Transform transform = bone3.transform

		UnityEngine.Quaternion rotation = .rotation
		this.bone3RotationBeforeSolve = constant8
		this.maintainRotationFor1Frame = False

		INSN_184F6CB61:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void OnPostSolveVirtual()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (iKPositionWeight > local2)
		    System.Single single = this._bendNormal.z
		    this.bendNormal.z = single
		endif
        
		System.Single local4 = iKPositionWeight * this.maintainRotationWeight

		if (local4 <= local2)
            goto INSN_184F6CA62
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		UnityEngine.Transform transform = bone3.transform

		UnityEngine.Quaternion rotation = .rotation
		System.Single iKPositionWeight2 = this.IKPositionWeight
		UnityEngine.Quaternion bone3RotationBeforeSolve = this.bone3RotationBeforeSolve
		System.Single local12 = iKPositionWeight2 * this.maintainRotationWeight

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()

		transform.set_rotation()

		INSN_184F6CA62:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void .ctor()
		this.bendModifierWeight = 1
		RootMotion.FinalIK.IKSolverLimb/AxisDirection[] local1 = new RootMotion.FinalIK.IKSolverLimb/AxisDirection[4]
		this.axisDirectionsLeft = local1
		RootMotion.FinalIK.IKSolverLimb/AxisDirection[] local2 = new RootMotion.FinalIK.IKSolverLimb/AxisDirection[4]
		this.axisDirectionsRight = local2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void .ctor(UnityEngine.AvatarIKGoal goal)
		System.Int32 local2 = goal.value__
		this.bendModifierWeight = 1
		RootMotion.FinalIK.IKSolverLimb/AxisDirection[] local3 = new RootMotion.FinalIK.IKSolverLimb/AxisDirection[4]
		this.axisDirectionsLeft = local3
		RootMotion.FinalIK.IKSolverLimb/AxisDirection[] local4 = new RootMotion.FinalIK.IKSolverLimb/AxisDirection[4]
		this.axisDirectionsRight = local4

		base..ctor()
		this.goal = local2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	RootMotion.FinalIK.IKSolverLimb/AxisDirection[] get_axisDirections()

		if (this.goal != 2)
		    RootMotion.FinalIK.IKSolverLimb/AxisDirection[] axisDirectionsRight = this.axisDirectionsRight
		    return axisDirectionsRight
		endif
        
		RootMotion.FinalIK.IKSolverLimb/AxisDirection[] axisDirectionsLeft = this.axisDirectionsLeft
		return axisDirectionsLeft



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	System.Void StoreAxisDirections(RootMotion.FinalIK.IKSolverLimb/AxisDirection[]& axisDirections)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		ulong local8 = 0

		..ctor()

		..ctor()

		..ctor()

		..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLimb
	UnityEngine.Vector3 GetModifiedBendNormal()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < )

		    if ("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned." == 0)
                goto INSN_184F6C41F
            endif

		    if ("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned." == 0)
                goto INSN_184F6C373
            endif

		    if ("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned." == 0)
                goto INSN_184F6C1F4
            endif

		    if ("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned." == 0)
                goto INSN_184F6BBD4
            endif

		    if ("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned." == 1)
		        ulong local4 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)

		            UnityEngine.Vector3 position = .position
		            System.Single single = position.z
		              = single.

		            UnityEngine.Vector3 position2 = .position
		            //UNKNOWN CLASS OFFSET READ HERE

		            UnityEngine.Vector3 position3 = .position
		            System.Single single2 = position3.z

		            UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		            ulong local18 = 0
		            System.Single single3 = vector3.z

		            UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		            System.Boolean boolean2 = UnityEngine.Vector3.op_Equality(local1, local18) //(Vector3 lhs, Vector3 rhs)

		            if (boolean2 != False)
                        goto INSN_184F6BB56
                    endif

		            System.Single single4 = UnityEngine.Mathf.Clamp01()
		            this. = single3
		        else

		            il2cppMethodInfo.LogWarning("Trying to use the 'Goal' Bend Modifier, but the Bend Goal is unassigned.") //(String message)
		        endif
                
		        this. = local1
		    endif
            
		    return this

		    INSN_184F6BBD4:
		    UnityEngine.Vector3 iKPosition = this.IKPosition

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)

		        if ("{il2cpp array field il2cppMethodInfo->}" > 1)
		            //UNKNOWN CLASS OFFSET READ HERE

		            UnityEngine.Vector3 position4 = this.position

		            UnityEngine.Vector3 normalized = this.normalized
		            System.Single single5 = normalized.z
		            UnityEngine.Vector3 iKPosition2 = this.IKPosition

		            [instruction error - managed method being called is null]

		            UnityEngine.Quaternion rotation = iKPosition2.rotation

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single6 = vector32.z

		            if ("{il2cpp array field il2cppMethodInfo->}" == 2)
		            endif
                    
		            System.Int64 local51 = 1

		            if (single6 == 2.802596928649634E-45)
                        goto INSN_184F6BE07
                    endif

		            INSN_184F6BE07:

		            if (local51 >= iKPosition2.upVector)
                        goto INSN_184F6BF3B
                    endif

		            if (single6 == 2.802596928649634E-45)
                        goto INSN_184F6BE2E
                    endif

		            INSN_184F6BE2E:

		            if (single6 == 2.802596928649634E-45)
                        goto INSN_184F6BE4C
                    endif

		            INSN_184F6BE4C:
		            System.Int64 local52 = local51 * 28

		            System.Single single7 = UnityEngine.Mathf.Clamp()
		            System.Int64 local55 = local52 * 28
		            local55.m_value = single7

		            if (local52 == constant75)
                        goto INSN_184F6BEDB
                    endif

		            INSN_184F6BEDB:

		            if (local52 == constant77)
                        goto INSN_184F6BEF9
                    endif

		            INSN_184F6BEF9:
		            ulong local56 = 0
		            System.Int32 2 = 2

		            System.Single single8 = RootMotion.Interp.Float(single7, 2) //(Single t, InterpolationMode mode)
		            local55.m_value = single8
		            local51 += 1

		            INSN_184F6BF3B:

		            if (local52 == constant81)
                        goto INSN_184F6BF49
                    endif

		            INSN_184F6BF49:
		            ulong local58 = 0
		              = local52.

		            if (local52 == constant84)
                        goto INSN_184F6BFA7
                    endif

		            INSN_184F6BFA7:

		            if (local51 >= iKPosition2.upVector)
                        goto INSN_184F6C087
                    endif

		            if (local52 == constant86)
                        goto INSN_184F6BFCE
                    endif

		            INSN_184F6BFCE:
		            System.Int64 local62 = local51 * 28

		            if (local52 == constant90)
                        goto INSN_184F6BFFC
                    endif

		            INSN_184F6BFFC:
		            System.Int64 local63 = local52 * 28

		            UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp()
		            local51 += 1
		            System.Single single9 = vector33.z

		            INSN_184F6C087:

		            if (single9 != 2.802596928649634E-45)
                        goto INSN_184F6C0AE
                    endif

		            INSN_184F6C0AE:
		              = single9.

		            [instruction error - managed method being called is null]

		            UnityEngine.Quaternion rotation2 = local63.rotation

		            UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()

		            System.Single single10 = UnityEngine.Mathf.Clamp01()
		        endif
                

		        INSN_184F6C1F4:

		        [instruction error - managed method being called is null]

		        System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		        if (boolean4 == False)
		              = boolean4.

		            [instruction error - managed method being called is null]

		            UnityEngine.Quaternion rotation3 = .rotation

		            UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		            UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.op_Multiply()
		            ulong local100 = 0

		            UnityEngine.Quaternion quaternion10 = UnityEngine.Quaternion.Slerp()

		            UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		            INSN_184F6C373:

		            UnityEngine.Quaternion quaternion11 = UnityEngine.Quaternion.Inverse()

		            UnityEngine.Quaternion quaternion12 = UnityEngine.Quaternion.op_Multiply()
		            ulong local109 = 0

		            UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		            ulong local111 = 0

		            UnityEngine.Quaternion quaternion13 = UnityEngine.Quaternion.Slerp()

		            UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single11 = vector36.z

		            INSN_184F6C41F:

		            if ("{il2cpp array field il2cppMethodInfo->}" != single11)
                        goto INSN_184F6C459
                    endif

		            if ("{il2cpp array field il2cppMethodInfo->}" == single11)
                        goto INSN_184F6C459
                    endif

		            UnityEngine.Vector3 bendNormalFromCurrentRotation = .GetBendNormalFromCurrentRotation()
		            System.Single single12 = bendNormalFromCurrentRotation.z
		            il2cppMethodInfo. = single12

		            INSN_184F6C459:
		            il2cppMethodInfo. = 0
		            throw new System.NullReferenceException()


