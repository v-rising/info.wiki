Type: IKSolverAim


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Single GetAngle()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = this.rotation
		System.Single single = this.axis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Vector3 position = single.position

		System.Single single2 = UnityEngine.Vector3.Angle()
		return single2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	UnityEngine.Vector3 get_transformAxis()

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	UnityEngine.Vector3 get_transformPoleAxis()

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Void OnInitiate()

		if ( == 0)
		    ulong local1 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_184F5A072
            endif
		endif
        
		UnityEngine.Transform transform = this.transform
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local5) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184F5A072
        endif
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Vector3 position = transform.position
		UnityEngine.Transform transform3 = this.transform

		UnityEngine.Quaternion rotation = transform.rotation
		System.Single single = this.axis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		UnityEngine.Transform transform4 = this.transform
		this.IKPosition.z = single2

		UnityEngine.Vector3 position2 = single.position
		UnityEngine.Transform transform5 = this.transform

		UnityEngine.Quaternion rotation2 = single.rotation
		System.Single single3 = this.poleAxis.z

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector32.z
		this.polePosition.z = single4

		INSN_184F5A072:
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		ulong local30 = 0

		while (local30 < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local30]

		    RootMotion.FinalIK.RotationLimit rotationLimit = bone.rotationLimit
		    ulong local35 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(rotationLimit, local35) //(Object x, Object y)

		    if (boolean2 != False)
		        RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local30]

		        RootMotion.FinalIK.RotationLimit rotationLimit2 = bone2.rotationLimit

		        rotationLimit2.Disable()
		    endif
            
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    local30 += 1
		endwhile
        
		ulong local43 = 0
		this.step = constant33

		System.Boolean isPlaying2 = UnityEngine.Application.isPlaying

		if (isPlaying2 == False)
            goto INSN_184F5A19A
        endif

		UnityEngine.Vector3 normalized = local43.normalized
		System.Single single5 = normalized.z
		this.axis.z = single5

		INSN_184F5A19A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Void OnUpdate()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()
		    ulong local14 = 0

		    if (boolean2 != False)
		        System.Single poleWeight = this.poleWeight

		        if (poleWeight > local14)

		            base.LogWarning("IKSolverAim poleAxis is Vector3.zero.") //(String message)
		        else
		            UnityEngine.Transform target = this.target
		            ulong local19 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(target, local19) //(Object x, Object y)

		            if (boolean3 != False)
		                UnityEngine.Transform target2 = this.target

		                UnityEngine.Vector3 position = target.position
		                System.Single single = position.z
		                this.IKPosition.z = single
		            endif
                    
		            UnityEngine.Transform poleTarget = this.poleTarget
		            ulong local27 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(poleTarget, local27) //(Object x, Object y)

		            if (boolean4 == False)
                        goto INSN_184F5A410
                    endif
		            UnityEngine.Transform poleTarget2 = this.poleTarget

		            UnityEngine.Vector3 position2 = poleTarget.position
		            System.Single single2 = position2.z
		            this.polePosition.z = single2

		            INSN_184F5A410:

		            if ( == 0)
                        goto INSN_184F5A46C
                    endif
		            RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		            RootMotion.FinalIK.IKSolver/Bone local34 = bones[0]
		            UnityEngine.Transform transform = local34.transform

		            UnityEngine.Vector3 position3 = local34.position
		            this.IKPosition.z = 

		            INSN_184F5A46C:
		            System.Single iKPositionWeight = this.IKPositionWeight

		            if (local14 >= iKPositionWeight)
                        goto INSN_184F5A84C
                    endif
		            ulong local41 = 0

		            System.Single single3 = UnityEngine.Mathf.Clamp(iKPositionWeight, local41, 1) //(Single value, Single min, Single max)
		            UnityEngine.Transform transform2 = this.transform
		            UnityEngine.Transform lastTransform = this.lastTransform
		            this.IKPositionWeight = single3

		            System.Boolean boolean5 = UnityEngine.Object.op_Inequality(transform2, lastTransform) //(Object x, Object y)

		            if (boolean5 == False)
                        goto INSN_184F5A573
                    endif
		            UnityEngine.Transform transform3 = this.transform

		            RootMotion.FinalIK.RotationLimit component = transform3.GetComponent<RootMotion.FinalIK.RotationLimit>()
		            this.transformLimit = component
		            RootMotion.FinalIK.RotationLimit transformLimit = this.transformLimit
		            ulong local51 = 0

		            System.Boolean boolean6 = UnityEngine.Object.op_Inequality(transformLimit, local51) //(Object x, Object y)

		            if (boolean6 == False)
                        goto INSN_184F5A559
                    endif
		            RootMotion.FinalIK.RotationLimit transformLimit2 = this.transformLimit
		            ulong local55 = 0

		            transformLimit2.enabled = local55

		            INSN_184F5A559:
		            UnityEngine.Transform transform4 = this.transform
		            this.lastTransform = transform4

		            INSN_184F5A573:
		            RootMotion.FinalIK.RotationLimit transformLimit3 = this.transformLimit
		            ulong local59 = 0

		            System.Boolean boolean7 = UnityEngine.Object.op_Inequality(transformLimit3, local59) //(Object x, Object y)

		            if (boolean7 == False)
                        goto INSN_184F5A5C0
                    endif
		            RootMotion.FinalIK.RotationLimit transformLimit4 = this.transformLimit

		            System.Boolean boolean8 = transformLimit4.Apply()

		            INSN_184F5A5C0:
		            UnityEngine.Transform transform5 = this.transform
		            ulong local66 = 0

		            System.Boolean boolean9 = UnityEngine.Object.op_Equality(transform5, local66) //(Object x, Object y)

		            if (boolean9 != False)
                        goto INSN_184F5A87B
                    endif
		            System.Single clampWeight = this.clampWeight
		            ulong local70 = 0

		            System.Single single4 = UnityEngine.Mathf.Clamp(clampWeight, local70, 1) //(Single value, Single min, Single max)
		            this.clampWeight = single4

		            UnityEngine.Vector3 clampedIKPosition = transform5.GetClampedIKPosition()
		            UnityEngine.Transform transform6 = this.transform
		            System.Single single5 = clampedIKPosition.z
		            this.clampedIKPosition.z = single5

		            UnityEngine.Vector3 position4 = single5.position

		            UnityEngine.Vector3 transformAxis = single5.transformAxis

		            System.Single magnitude = single5.magnitude
		            ulong local85 = 0

		            UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		            UnityEngine.Transform transform7 = this.transform

		            UnityEngine.Vector3 position5 = single5.position
		            System.Single single6 = position5.z
		            this.clampedIKPosition.z = single6

		            if ( <= local85)
                        goto INSN_184F5A823
                    endif
		            System.Single tolerance = this.tolerance

		            if (tolerance > local14)

		                System.Single angle = this.GetAngle()
		                System.Single tolerance2 = this.tolerance

		                if (tolerance2 > angle)
                            goto INSN_184F5A823
                        endif
		            endif
                    

		            UnityEngine.Vector3 localDirection = single5.localDirection
		            RootMotion.FinalIK.IKSolver/IterationDelegate onPreIteration = this.OnPreIteration
		            System.Single single7 = localDirection.z
		            this.lastLocalDirection.z = single7

		            if (onPreIteration == 0)
                        goto INSN_184F5A812
                    endif

		            onPreIteration.Invoke(local85) //(Int32 i)

		            INSN_184F5A812:

		            this.Solve()
		            local85 += 1
		        endwhile
                
		        goto INSN_184F5A7D3
                

		        UnityEngine.Vector3 localDirection2 = this.localDirection
		        System.Single single8 = localDirection2.z
		        this.lastLocalDirection.z = single8

		        INSN_184F5A84C:
		    endif
            
		    return

		    INSN_184F5A87B:

		    base.LogWarning("Aim Transform unassigned in Aim IK solver. Please Assign a Transform (lineal descendant to the last bone in the spine) that you want to be aimed at IKPosition") //(String message)
		endif
        

		base.LogWarning("IKSolverAim axis is Vector3.zero.") //(String message)
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Int32 get_minBones()
		return 1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Void Solve()
		ulong local1 = 0
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length

		if (local1 < length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local1]
		    System.Single single = this.clampedIKPosition.z
		    local1 += 1
		    System.Single local6 =  * this.step
		    System.Single local7 = local6 * this.IKPositionWeight
		    System.Single local8 = local7 * bone.weight

		    this.RotateToTarget()
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		endif
        
		System.Int32 length2 = bones.Length
		System.Int32 local11 = length2 - 1
		System.Single iKPositionWeight = this.IKPositionWeight
		System.Single single2 = this.clampedIKPosition.z
		  = iKPositionWeight * .

		this.RotateToTarget()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	UnityEngine.Vector3 GetClampedIKPosition()
		ulong local2 = 0

		if (local2 < )

		    UnityEngine.Quaternion rotation = this.rotation

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 position = this.position
		    System.Single single = position.z

		    System.Single single2 = UnityEngine.Vector3.Angle()
		    System.Single local13 = single2 / 180

		    if ( > local2)
		        ulong local15 = 0

		        System.Single single3 = UnityEngine.Mathf.Clamp(1, local15, 1) //(Single value, Single min, Single max)
		    else
		    endif
            

		    if ( <= local2)
                goto INSN_184F59AD6
            endif
		    ulong local18 = 0

		    System.Single single4 = UnityEngine.Mathf.Clamp(1, local18, 1) //(Single value, Single min, Single max)

		    INSN_184F59AD6:

		    if (single <= 0)
                goto INSN_184F59B0D
            endif
		    local7 = single

		    if (single != 0)
                goto INSN_184F59AF3
            endif

		    INSN_184F59B0D:

		    UnityEngine.Vector3 position2 = this.position

		    UnityEngine.Quaternion rotation2 = this.rotation

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 position3 = this.position

		    UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp()
		    System.Single single5 = vector33.z
		    this. = single5
		    return this

		    UnityEngine.Vector3 position4 = this.position

		    UnityEngine.Quaternion rotation3 = this.rotation

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Vector3 position5 = this.position

		    System.Single magnitude = this.magnitude
		endif
        
		this. = constant25
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Void RotateToTarget(UnityEngine.Vector3 targetPosition, RootMotion.FinalIK.IKSolver/Bone bone, System.Single weight)
		ulong local4 = 0

		if ( == local4)
		    ulong local5 = 0
		    UnityEngine.Transform transform = this.transform

		    UnityEngine.Quaternion rotation = .rotation
		    System.Single single = this.axis.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Vector3 position = single.position

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		    UnityEngine.Transform transform3 = bone.transform

		    if (weight < 1)

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		        UnityEngine.Transform transform4 = bone.transform

		        UnityEngine.Quaternion rotation2 = single.rotation

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    else

		        UnityEngine.Quaternion rotation3 = single.rotation

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    endif
            

		    transform3.set_rotation()
		    System.Single poleWeight = this.poleWeight

		    if (poleWeight <= local5)
                goto INSN_184F5AE7B
            endif
		    UnityEngine.Transform transform5 = this.transform

		    UnityEngine.Vector3 position2 = transform3.position
		    UnityEngine.Transform transform6 = this.transform

		    UnityEngine.Quaternion rotation4 = transform3.rotation
		    System.Single single2 = this.axis.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		    [instruction error - managed method being called is null]
		    UnityEngine.Transform transform7 = this.transform

		    UnityEngine.Quaternion rotation5 = single2.rotation
		    System.Single single3 = this.poleAxis.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.FromToRotation()

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Lerp()
		else
		    ulong local64 = 0
		    UnityEngine.Transform transform8 = this.transform

		    UnityEngine.Quaternion rotation6 = .rotation
		    System.Single single4 = this.axis.z

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform9 = this.transform

		    UnityEngine.Vector3 position3 = single4.position
		    UnityEngine.Transform transform10 = bone.transform
		    System.Single local77 =  * 57.29578
		    System.Single local78 =  * 57.29578

		    System.Single single5 = UnityEngine.Mathf.DeltaAngle(local78, local77) //(Single current, Single target)
		    ulong local81 = 0
		    weight = single5

		    UnityEngine.Vector3 back = UnityEngine.Vector3.back
		    local77 = weight

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.AngleAxis(single5, local81) //(Single angle, Vector3 axis)
		endif
        
		UnityEngine.Transform transform11 = bone.transform

		UnityEngine.Quaternion rotation7 = single4.rotation

		UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()

		transform10.set_rotation()

		INSN_184F5AE7B:

		if ( == 0)
            goto INSN_184F5AEDF
        endif

		RootMotion.FinalIK.RotationLimit rotationLimit = bone.rotationLimit
		ulong local95 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(rotationLimit, local95) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184F5AEDF
        endif

		RootMotion.FinalIK.RotationLimit rotationLimit2 = bone.rotationLimit

		System.Boolean boolean2 = rotationLimit2.Apply()

		INSN_184F5AEDF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	UnityEngine.Vector3 get_localDirection()
		UnityEngine.Vector3 iKPosition = this.IKPosition

		UnityEngine.Vector3 forward = .forward
		System.Single single = forward.z

		UnityEngine.Vector3 vector3 = .InverseTransformDirection(iKPosition) //(Vector3 direction)
		System.Single single2 = vector3.z
		this. = single2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverAim
	System.Void .ctor()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single2 = up.z
		this.poleAxis.z = single2
		this.clampWeight = 0.1
		this.clampSmoothing = 2
		this.maxIterations = 4
		ulong local7 = 0
		this.useRotationLimits = True
		RootMotion.FinalIK.IKSolver/Bone[] local8 = new RootMotion.FinalIK.IKSolver/Bone[local7]
		this.bones = local8

		base..ctor()
		return


