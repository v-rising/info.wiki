Type: Footstep


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Boolean get_isStepping()
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Single get_stepProgress()
		System.Single stepProgress = this.<stepProgress>k__BackingField
		return stepProgress



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void set_stepProgress(System.Single value)
		this.<stepProgress>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void .ctor(UnityEngine.Quaternion rootRotation, UnityEngine.Vector3 footPosition, UnityEngine.Quaternion footRotation, UnityEngine.Vector3 characterSpaceOffset)
		this.stepSpeed = 3

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.rotation = constant3

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.stepToRootRot = constant5

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.stepFromRot = constant7

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		this.stepToRot = constant9

		UnityEngine.Quaternion identity5 = UnityEngine.Quaternion.identity
		this.footRelativeToRoot = constant10

		base..ctor()
		this.characterSpaceOffset.z = 0
		System.Single single = footPosition.z
		this.rotation = constant14
		this.position.z = single
		this.stepFrom.z = single
		this.stepTo.z = single
		this.stepFromRot = constant15
		this.stepToRot = constant15
		this.stepToRootRot = constant16

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		this.footRelativeToRoot = constant23
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void Reset(UnityEngine.Quaternion rootRotation, UnityEngine.Vector3 footPosition, UnityEngine.Quaternion footRotation)
		System.Single single = footPosition.z
		this.position.z = single
		this.<stepProgress>k__BackingField = 1
		this.rotation = constant1
		this.stepFrom.z = single
		this.stepTo.z = single
		this.stepFromRot = constant2
		this.stepToRot = constant2
		this.stepToRootRot = constant3
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void StepTo(UnityEngine.Vector3 p, UnityEngine.Quaternion rootRotation, System.Single stepThreshold)
		System.Single single = this.stepTo.z
		System.Single single2 = p.z
		ulong local7 = 0

		if (stepThreshold > local7)
		    UnityEngine.Quaternion stepToRootRot = this.stepToRootRot

		    [instruction error - managed method being called is null]

		    System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot()

		    if (isEqualUsingDot != False)
                goto INSN_1839EDE1E
            endif
		    ulong local13 = 0

		    System.Single single3 = UnityEngine.Mathf.Min(local13, 1) //(Single a, Single b)
		    System.Single local16 = single3 * 57.29578
		endif
        
		System.Single single4 = this.position.z
		UnityEngine.Quaternion footRelativeToRoot = this.footRelativeToRoot
		UnityEngine.Quaternion rotation = this.rotation
		this.stepFrom.z = single4
		System.Single single5 = p.z
		this.stepFromRot = rotation
		this.stepTo.z = single5
		this.stepToRootRot = constant18

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		this.<stepProgress>k__BackingField = 0
		this.stepToRot = constant19

		INSN_1839EDE1E:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void UpdateStepping(UnityEngine.Vector3 p, UnityEngine.Quaternion rootRotation, System.Single speed)
		System.Single single = this.stepTo.z
		ulong local6 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		ulong local8 = 0

		System.Single single2 = UnityEngine.Mathf.Clamp01(deltaTime) //(Single value)
		this.stepTo.z = single

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply(local6, local8) //(Quaternion lhs, Quaternion rhs)
		ulong local14 = 0

		System.Single deltaTime2 = UnityEngine.Time.deltaTime
		speed = deltaTime2

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		this.stepToRot = constant3

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse(local14) //(Quaternion rotation)

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply(local14, local8) //(Quaternion lhs, Quaternion rhs)
		this.stepToRootRot = constant8
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void UpdateStanding(UnityEngine.Quaternion rootRotation, System.Single minAngle, System.Single speed)
		ulong local4 = 0

		if (local4 < speed)

		    if (minAngle < 180)
		        UnityEngine.Quaternion footRelativeToRoot = this.footRelativeToRoot

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Quaternion rotation = this.rotation

		        [instruction error - managed method being called is null]

		        System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot()

		        if (isEqualUsingDot == False)
		            ulong local14 = 0

		            System.Single single = UnityEngine.Mathf.Min(local14, 1) //(Single a, Single b)
		            System.Single local17 = single * 57.29578
		        endif
                

		        if (local4 <= minAngle)
                    goto INSN_1839EDF9D
                endif
		        UnityEngine.Quaternion rotation2 = this.rotation
		        ulong local19 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime

		        System.Single single2 = UnityEngine.Mathf.Min(deltaTime, local4) //(Single a, Single b)
		        speed = single2

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.RotateTowards()
		        this.rotation = constant13
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Footstep
	System.Void Update(RootMotion.InterpolationMode interpolation, UnityEngine.Events.UnityEvent onStep)
		System.Int32 local3 = interpolation.value__

		if (this.isSupportLeg != False)
		else
		endif
        

		System.Single single = UnityEngine.Mathf.SmoothDamp()
		System.Single stepProgress = this.<stepProgress>k__BackingField
		this.supportLegW = single
		ulong local9 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single stepSpeed = this.stepSpeed
		deltaTime = stepProgress

		System.Single single2 = UnityEngine.Mathf.MoveTowards(deltaTime, 1, stepSpeed) //(Single current, Single target, Single maxDelta)
		this.<stepProgress>k__BackingField = single2

		onStep.Invoke()

		System.Single single3 = RootMotion.Interp.Float()
		System.Single single4 = this.stepTo.z
		System.Single single5 = this.stepFrom.z

		System.Single single6 = UnityEngine.Mathf.Clamp01(single3) //(Single value)
		stepSpeed = stepProgress
		UnityEngine.Quaternion stepFromRot = this.stepFromRot
		single6 = stepProgress
		UnityEngine.Quaternion stepToRot = this.stepToRot
		this.position.z = single4

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		this.rotation = constant10
		return
		throw new System.NullReferenceException()


