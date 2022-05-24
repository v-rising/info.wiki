Type: IKSolverCCD


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverCCD
	System.Void FadeOutBoneWeights()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length
		RootMotion.FinalIK.IKSolver/Bone local3 = bones[0]
		local3.weight = 1
		System.Int32 length2 = bones.Length
		System.Int64 local5 = 1
		System.Int32 length3 = bones.Length

		if (local5 < length3)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local5]
		    length3 -= local5
		    local5 += 1
		    bone.weight = 
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverCCD
	System.Void OnInitiate()

		if ( == 0)
		    ulong local1 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_184F5C95E
            endif
		endif
        
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length
		System.Int32 local5 = length - 1
		RootMotion.FinalIK.IKSolver/Bone bone = bones[local5]
		UnityEngine.Transform transform = bone.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.IKPosition.z = single

		INSN_184F5C95E:

		base.InitiateBones()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverCCD
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (local2 < iKPositionWeight)
		    ulong local4 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local4, 1) //(Single value, Single min, Single max)
		    UnityEngine.Transform target = this.target
		    this.IKPositionWeight = single
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local8) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform target2 = this.target

		        UnityEngine.Vector3 position = target.position
		        System.Single single2 = position.z
		        this.IKPosition.z = single2
		    endif
            

		    if ( == 0)
                goto INSN_184F5CAB4
            endif
		    RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local15 = bones[0]
		    UnityEngine.Transform transform = local15.transform

		    UnityEngine.Vector3 position2 = local15.position
		    this.IKPosition.z = single

		    INSN_184F5CAB4:

		    if ( <= 1)
                goto INSN_184F5CADB
            endif

		    UnityEngine.Vector3 singularityOffset = local15.GetSingularityOffset()

		    INSN_184F5CADB:

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    ulong local25 = 0

		    if ( <= local25)
                goto INSN_184F5CC3B
            endif

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		    if (boolean2 == False)
                goto INSN_184F5CB68
            endif
		    System.Single tolerance = this.tolerance

		    if (tolerance <= local2)
                goto INSN_184F5CB68
            endif

		    System.Single positionOffset = base.positionOffset
		    System.Single tolerance2 = this.tolerance

		    if (tolerance2 > positionOffset)
                goto INSN_184F5CC2B
            endif

		    INSN_184F5CB68:

		    UnityEngine.Vector3 localDirection = this.localDirection
		    RootMotion.FinalIK.IKSolver/IterationDelegate onPreIteration = this.OnPreIteration
		    System.Single single3 = localDirection.z
		    this.lastLocalDirection.z = single3

		    if (onPreIteration == 0)
                goto INSN_184F5CBA7
            endif

		    onPreIteration.Invoke(local25) //(Int32 i)

		    INSN_184F5CBA7:

		    if (local25 != 0)
                goto INSN_184F5CBBE
            endif

		    INSN_184F5CBBE:
		    ulong local40 = 0

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		    this.Solve(local40) //(Vector3 targetPosition)
		    local25 += 1

		    INSN_184F5CC2B:

		    INSN_184F5CC3B:

		    UnityEngine.Vector3 localDirection2 = this.localDirection
		    System.Single single4 = localDirection2.z
		    this.lastLocalDirection.z = single4
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverCCD
	System.Void Solve(UnityEngine.Vector3 targetPosition)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones

		if ( == 0)
		    System.Int32 length = bones.Length

		    if (length > -1)
		        ulong local4 = 0
		        ulong local5 = 0
		        RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		        System.Int32 length2 = bones2.Length
		        RootMotion.FinalIK.IKSolver/Bone bone = bones2[length]
		        System.Single weight = bone.weight
		        System.Single local10 = weight * this.IKPositionWeight

		        if (local10 > local5)
		            System.Int32 local11 = length2 - 1
		            RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local11]
		            UnityEngine.Transform transform = bone2.transform

		            UnityEngine.Vector3 position = local11.position
		            System.Single single = position.z
		            RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone3 = bones3[length]
		            UnityEngine.Transform transform2 = bone3.transform

		            UnityEngine.Vector3 position2 = bone3.position
		            RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone4 = bones4[length]
		            UnityEngine.Transform transform3 = bone4.transform

		            UnityEngine.Vector3 position3 = bone4.position

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		            RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone5 = bones5[length]
		            UnityEngine.Transform transform4 = bone5.transform

		            UnityEngine.Quaternion rotation = bone4.rotation

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		            RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones

		            if (local10 < 1)
		                RootMotion.FinalIK.IKSolver/Bone bone6 = bones6[length]
		                UnityEngine.Transform transform5 = bone6.transform

		                UnityEngine.Quaternion rotation2 = bones6.rotation

		                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()
		            else
		                RootMotion.FinalIK.IKSolver/Bone bone7 = bones6[length]
		                UnityEngine.Transform transform6 = bone7.transform
		            endif
                    

		            transform6.set_rotation()
		        endif
                

		        if ( == local4)
                    goto INSN_184F5D106
                endif
		        RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone8 = bones7[length]

		        RootMotion.FinalIK.RotationLimit rotationLimit = bone8.rotationLimit
		        ulong local60 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(rotationLimit, local60) //(Object x, Object y)

		        if (boolean == False)
                    goto INSN_184F5D106
                endif
		        RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone9 = bones8[length]

		        RootMotion.FinalIK.RotationLimit rotationLimit2 = bone9.rotationLimit

		        System.Boolean boolean2 = rotationLimit2.Apply()

		        INSN_184F5D106:
		    endif
            
		    return
		endif
        
		System.Int32 length3 = bones.Length

		if (length3 <= -1)
            goto INSN_184F5D111
        endif
		ulong local69 = 0
		RootMotion.FinalIK.IKSolver/Bone[] bones9 = this.bones
		System.Int32 length4 = bones9.Length
		RootMotion.FinalIK.IKSolver/Bone bone10 = bones9[length3]
		System.Single weight2 = bone10.weight
		System.Single local74 = weight2 * this.IKPositionWeight

		if (local74 <= local69)
            goto INSN_184F5D3E6
        endif
		System.Int32 local75 = length4 - 1
		RootMotion.FinalIK.IKSolver/Bone bone11 = bones9[local75]
		UnityEngine.Transform transform7 = bone11.transform

		UnityEngine.Vector3 position4 = local75.position
		RootMotion.FinalIK.IKSolver/Bone[] bones10 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone12 = bones10[length3]
		UnityEngine.Transform transform8 = bone12.transform

		UnityEngine.Vector3 position5 = bone12.position
		RootMotion.FinalIK.IKSolver/Bone[] bones11 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone13 = bones11[length3]
		UnityEngine.Transform transform9 = bone13.transform

		UnityEngine.Vector3 position6 = bone13.position
		RootMotion.FinalIK.IKSolver/Bone[] bones12 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone14 = bones12[length3]
		UnityEngine.Transform transform10 = bone14.transform

		System.Single single2 = UnityEngine.Mathf.DeltaAngle()
		ulong local95 = 0

		UnityEngine.Vector3 back = UnityEngine.Vector3.back
		System.Single single3 = back.z

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.AngleAxis(single2, local95) //(Single angle, Vector3 axis)
		RootMotion.FinalIK.IKSolver/Bone[] bones13 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone15 = bones13[length3]
		UnityEngine.Transform transform11 = bone15.transform

		UnityEngine.Quaternion rotation3 = bone14.rotation

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		transform10.set_rotation()

		INSN_184F5D3E6:

		if ( == 0)
            goto INSN_184F5D47F
        endif
		RootMotion.FinalIK.IKSolver/Bone[] bones14 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone16 = bones14[length3]

		RootMotion.FinalIK.RotationLimit rotationLimit3 = bone16.rotationLimit
		ulong local115 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(rotationLimit3, local115) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_184F5D47F
        endif
		RootMotion.FinalIK.IKSolver/Bone[] bones15 = this.bones
		RootMotion.FinalIK.IKSolver/Bone bone17 = bones15[length3]

		RootMotion.FinalIK.RotationLimit rotationLimit4 = bone17.rotationLimit

		System.Boolean boolean4 = rotationLimit4.Apply()

		INSN_184F5D47F:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverCCD
	System.Void .ctor()
		this.maxIterations = 4
		ulong local1 = 0
		this.useRotationLimits = True
		RootMotion.FinalIK.IKSolver/Bone[] local2 = new RootMotion.FinalIK.IKSolver/Bone[local1]
		this.bones = local2

		base..ctor()
		return


