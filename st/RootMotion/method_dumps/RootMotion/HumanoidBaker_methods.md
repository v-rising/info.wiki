Type: HumanoidBaker


	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void Awake()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this.animator = component

		if ( <= 1)
		    UnityEngine.Animator animator = this.animator
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local4) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_1839B8B46
            endif
		    UnityEngine.Animator animator2 = this.animator

		    System.Boolean isHuman = animator2.isHuman

		    if (isHuman == False)
                goto INSN_1839B8B46
            endif
		    UnityEngine.Animator animator3 = this.animator
		    ulong local11 = 0

		    animator3.cullingMode = local11
		endif
        
		ulong local12 = 0

		System.Int32 muscleCount = UnityEngine.HumanTrait.MuscleCount
		System.Single[] local14 = new System.Single[muscleCount]
		this.muscles = local14
		ulong local15 = 0

		System.Int32 muscleCount2 = UnityEngine.HumanTrait.MuscleCount
		RootMotion.BakerMuscle[] local17 = new RootMotion.BakerMuscle[muscleCount2]
		this.bakerMuscles = local17
		RootMotion.BakerMuscle[] bakerMuscles = this.bakerMuscles
		ulong local19 = 0

		while (local19 < bakerMuscles.Length)
		    RootMotion.BakerMuscle bakerMuscle = new RootMotion.BakerMuscle()

		    bakerMuscle..ctor(local19) //(Int32 muscleIndex)

		    if (bakerMuscle != 0)

		        if (bakerMuscle == 0)
                    goto INSN_1839B8D9B
                endif
		    endif
            
		    local19 += 4
		    bakerMuscle. = bakerMuscle
		    RootMotion.BakerMuscle[] bakerMuscles2 = this.bakerMuscles
		    local19 += 1
		endwhile
        
		goto INSN_1839B8BA0
        

		UnityEngine.Debug.LogError("HumanoidBaker GameObject does not have a Humanoid Animator component, can not bake.") //(Object message)
		ulong local25 = 0

		base.enabled = local25
		return

		INSN_1839B8BA0:
		RootMotion.BakerHumanoidQT bakerHumanoidQT = new RootMotion.BakerHumanoidQT()

		bakerHumanoidQT..ctor("Root") //(String name)
		this.rootQT = bakerHumanoidQT
		UnityEngine.Animator animator4 = this.animator
		System.Int32 5 = 5

		UnityEngine.Transform boneTransform = animator4.GetBoneTransform(5) //(HumanBodyBones humanBoneId)
		RootMotion.BakerHumanoidQT bakerHumanoidQT2 = new RootMotion.BakerHumanoidQT()
		ulong local32 = 0

		bakerHumanoidQT2..ctor(boneTransform, local32, "LeftFoot") //(Transform transform, AvatarIKGoal goal, String name)
		this.leftFootQT = bakerHumanoidQT2
		UnityEngine.Animator animator5 = this.animator
		System.Int32 6 = 6

		UnityEngine.Transform boneTransform2 = animator5.GetBoneTransform(6) //(HumanBodyBones humanBoneId)
		RootMotion.BakerHumanoidQT bakerHumanoidQT3 = new RootMotion.BakerHumanoidQT()

		bakerHumanoidQT3..ctor()
		this.rightFootQT = bakerHumanoidQT3
		UnityEngine.Animator animator6 = this.animator
		System.Int32 17 = 17

		UnityEngine.Transform boneTransform3 = animator6.GetBoneTransform(17) //(HumanBodyBones humanBoneId)
		RootMotion.BakerHumanoidQT bakerHumanoidQT4 = new RootMotion.BakerHumanoidQT()

		bakerHumanoidQT4..ctor()
		this.leftHandQT = bakerHumanoidQT4
		UnityEngine.Animator animator7 = this.animator
		System.Int32 18 = 18

		UnityEngine.Transform boneTransform4 = animator7.GetBoneTransform(18) //(HumanBodyBones humanBoneId)
		RootMotion.BakerHumanoidQT bakerHumanoidQT5 = new RootMotion.BakerHumanoidQT()

		bakerHumanoidQT5..ctor()
		this.rightHandQT = bakerHumanoidQT5
		UnityEngine.Animator animator8 = this.animator

		UnityEngine.Avatar avatar = animator8.avatar
		UnityEngine.Animator animator9 = this.animator

		UnityEngine.Transform transform = animator9.transform
		UnityEngine.HumanPoseHandler humanPoseHandler = new UnityEngine.HumanPoseHandler()

		humanPoseHandler..ctor(avatar, transform) //(Avatar avatar, Transform root)
		this.handler = humanPoseHandler
		throw new System.NullReferenceException()

		INSN_1839B8D9B:



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	UnityEngine.Transform GetCharacterRoot()
		UnityEngine.Animator animator = this.animator

		UnityEngine.Transform transform = animator.transform
		return transform
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void OnStartBaking()
		RootMotion.BakerHumanoidQT rootQT = this.rootQT

		rootQT.Reset()
		RootMotion.BakerHumanoidQT leftFootQT = this.leftFootQT

		leftFootQT.Reset()
		RootMotion.BakerHumanoidQT rightFootQT = this.rightFootQT

		rightFootQT.Reset()
		RootMotion.BakerHumanoidQT leftHandQT = this.leftHandQT

		leftHandQT.Reset()
		RootMotion.BakerHumanoidQT rightHandQT = this.rightHandQT

		rightHandQT.Reset()
		RootMotion.BakerMuscle[] bakerMuscles = this.bakerMuscles
		ulong local12 = 0

		while (local12 < bakerMuscles.Length)
		    RootMotion.BakerMuscle bakerMuscle = bakerMuscles[local12]

		    bakerMuscle.Reset()
		    RootMotion.BakerMuscle[] bakerMuscles2 = this.bakerMuscles
		    local12 += 1
		endwhile
        
		System.Int32 muscleFrameRateDiv = this.muscleFrameRateDiv
		this.mN = muscleFrameRateDiv

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.lastBodyRotation = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void OnSetLoopFrame(System.Single time)
		ulong local2 = 0
		RootMotion.BakerMuscle[] bakerMuscles = this.bakerMuscles

		while (local2 < bakerMuscles.Length)
		    RootMotion.BakerMuscle bakerMuscle = bakerMuscles[local2]

		    bakerMuscle.SetLoopFrame(time) //(Single time)
		    RootMotion.BakerMuscle[] bakerMuscles2 = this.bakerMuscles
		    local2 += 1
		endwhile
        
		RootMotion.BakerHumanoidQT rootQT = this.rootQT

		rootQT.MoveLastKeyframes(time) //(Single time)
		RootMotion.BakerHumanoidQT leftFootQT = this.leftFootQT

		leftFootQT.SetLoopFrame(time) //(Single time)
		RootMotion.BakerHumanoidQT rightFootQT = this.rightFootQT

		rightFootQT.SetLoopFrame(time) //(Single time)
		RootMotion.BakerHumanoidQT leftHandQT = this.leftHandQT

		leftHandQT.SetLoopFrame(time) //(Single time)
		RootMotion.BakerHumanoidQT rightHandQT = this.rightHandQT

		rightHandQT.SetLoopFrame(time) //(Single time)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void OnSetCurves(UnityEngine.AnimationClip& clip)
		RootMotion.BakerMuscle[] bakerMuscles = this.bakerMuscles
		RootMotion.BakerMuscle local3 = bakerMuscles[0]
		UnityEngine.AnimationCurve curve = local3.curve

		UnityEngine.Keyframe[] keys = curve.keys
		RootMotion.BakerMuscle[] bakerMuscles2 = this.bakerMuscles
		RootMotion.BakerMuscle local8 = bakerMuscles2[0]
		UnityEngine.AnimationCurve curve2 = local8.curve

		UnityEngine.Keyframe[] keys2 = curve2.keys
		System.Int32 length = keys2.Length
		System.Int64 local14 = length * 28
		local14 += 32
		local14 += keys

		[instruction error - managed method being called is null]

		if ( != 3)
		else
		endif
        
		RootMotion.BakerMuscle[] bakerMuscles3 = this.bakerMuscles
		ulong local17 = 0

		while (local17 < bakerMuscles3.Length)
		    RootMotion.BakerMuscle bakerMuscle = bakerMuscles3[local17]
		    System.Single keyReductionError = this.keyReductionError

		    bakerMuscle.SetCurves(clip, keyReductionError, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)
		    RootMotion.BakerMuscle[] bakerMuscles4 = this.bakerMuscles
		    local17 += 1
		endwhile
        
		RootMotion.BakerHumanoidQT rootQT = this.rootQT
		System.Single iKKeyReductionError = this.IKKeyReductionError

		rootQT.SetCurves(clip, iKKeyReductionError, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)
		RootMotion.BakerHumanoidQT leftFootQT = this.leftFootQT
		System.Single iKKeyReductionError2 = this.IKKeyReductionError

		leftFootQT.SetCurves(clip, iKKeyReductionError2, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)
		RootMotion.BakerHumanoidQT rightFootQT = this.rightFootQT
		System.Single iKKeyReductionError3 = this.IKKeyReductionError

		rightFootQT.SetCurves(clip, iKKeyReductionError3, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)

		if (this.bakeHandIK == local17)
            goto INSN_1839B8FF1
        endif
		RootMotion.BakerHumanoidQT leftHandQT = this.leftHandQT
		System.Single iKKeyReductionError4 = this.IKKeyReductionError

		leftHandQT.SetCurves(clip, iKKeyReductionError4, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)
		RootMotion.BakerHumanoidQT rightHandQT = this.rightHandQT
		System.Single iKKeyReductionError5 = this.IKKeyReductionError

		rightHandQT.SetCurves(clip, iKKeyReductionError5, 1) //(AnimationClip& clip, Single maxError, Single lengthMlp)

		INSN_1839B8FF1:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void OnSetKeyframes(System.Single time, System.Boolean lastFrame)
		System.Int32 int32 = this.mN
		ulong local4 = 0
		int32 += 1
		System.Int32 muscleFrameRateDiv = this.muscleFrameRateDiv
		this.mN = int32

		if (int32 < muscleFrameRateDiv)
		endif
        
		this.mN = local4
		UnityEngine.HumanPoseHandler handler = this.handler

		handler.GetHumanPose()
		  = this.
		this.bodyPosition.z = local4
		UnityEngine.Quaternion bodyRotation = this.pose.bodyRotation
		this.bodyRotation = bodyRotation

		UnityEngine.Quaternion quaternion = RootMotion.BakerUtilities.EnsureQuaternionContinuity()
		this.bodyRotation = constant6
		this.lastBodyRotation = constant7
		System.Single[] muscles = this.pose.muscles
		System.Int32 length = muscles.Length

		if (local4 >= length)
            goto INSN_1839B91BE
        endif
		System.Single[] muscles2 = this.muscles
		System.Single single = muscles[local4]
		local4 += 1
		muscles2[0] = single

		INSN_1839B91BE:

		if (1 == 0)
            goto INSN_1839B9232
        endif
		RootMotion.BakerMuscle[] bakerMuscles = this.bakerMuscles

		if (local4 < bakerMuscles.Length)
		    RootMotion.BakerMuscle bakerMuscle = bakerMuscles[local4]
		    System.Single[] muscles3 = this.muscles

		    bakerMuscle.SetKeyframe(time, muscles3) //(Single time, Single[] muscles)
		    RootMotion.BakerMuscle[] bakerMuscles2 = this.bakerMuscles
		    local4 += 1

		    if (bakerMuscles2 == 0)
		    endwhile
            
		    goto INSN_1839B9232
            
		else
		    RootMotion.BakerHumanoidQT rootQT = this.rootQT

		    rootQT.SetKeyframes()
		    UnityEngine.Animator animator = this.animator

		    System.Single humanScale = animator.humanScale
		    UnityEngine.Animator animator2 = this.animator
		    RootMotion.BakerHumanoidQT leftFootQT = this.leftFootQT

		    UnityEngine.Avatar avatar = animator2.avatar
		    UnityEngine.Animator animator3 = this.animator

		    System.Single humanScale2 = animator3.humanScale

		    leftFootQT.SetIKKeyframes()
		    UnityEngine.Animator animator4 = this.animator
		    RootMotion.BakerHumanoidQT rightFootQT = this.rightFootQT

		    UnityEngine.Avatar avatar2 = animator4.avatar
		    UnityEngine.Animator animator5 = this.animator

		    System.Single humanScale3 = animator5.humanScale
		    humanScale2 = humanScale3

		    rightFootQT.SetIKKeyframes()
		    UnityEngine.Animator animator6 = this.animator
		    RootMotion.BakerHumanoidQT leftHandQT = this.leftHandQT

		    UnityEngine.Avatar avatar3 = animator6.avatar
		    UnityEngine.Animator animator7 = this.animator

		    System.Single humanScale4 = animator7.humanScale
		    humanScale2 = humanScale4

		    leftHandQT.SetIKKeyframes()
		    UnityEngine.Animator animator8 = this.animator
		    RootMotion.BakerHumanoidQT rightHandQT = this.rightHandQT

		    UnityEngine.Avatar avatar4 = animator8.avatar
		    UnityEngine.Animator animator9 = this.animator

		    System.Single humanScale5 = animator9.humanScale
		    humanScale2 = humanScale5

		    rightHandQT.SetIKKeyframes()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void UpdateHumanPose()
		UnityEngine.HumanPoseHandler handler = this.handler

		handler.GetHumanPose()
		UnityEngine.Quaternion lastBodyRotation = this.lastBodyRotation
		  = this.
		this.bodyPosition.z = 
		UnityEngine.Quaternion bodyRotation = this.pose.bodyRotation
		this.bodyRotation = bodyRotation
		UnityEngine.Quaternion bodyRotation2 = this.pose.bodyRotation

		UnityEngine.Quaternion quaternion = RootMotion.BakerUtilities.EnsureQuaternionContinuity()
		ulong local8 = 0
		this.bodyRotation = constant7
		this.lastBodyRotation = constant8
		System.Single[] muscles = this.pose.muscles
		System.Int32 length = muscles.Length

		if (local8 < length)
		    System.Single[] muscles2 = this.muscles
		    System.Single single = muscles[local8]
		    local8 += 1
		    muscles2[0] = single
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.HumanoidBaker
	System.Void .ctor()
		this.bakeHandIK = True
		ulong local1 = 0
		this.muscleFrameRateDiv = 1
		System.Single[] local2 = new System.Single[local1]
		this.muscles = local2

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.bodyRotation = constant8

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.lastBodyRotation = constant9

		base..ctor()
		return


