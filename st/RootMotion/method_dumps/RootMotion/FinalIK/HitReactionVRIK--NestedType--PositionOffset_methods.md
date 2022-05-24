Type: PositionOffset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/PositionOffset
	System.Single GetLength(UnityEngine.AnimationCurve[] curves)
		System.Int32 forceDirCurveIndex = this.forceDirCurveIndex
		UnityEngine.AnimationCurve animationCurve = curves[forceDirCurveIndex]

		UnityEngine.Keyframe[] keys = animationCurve.keys
		ulong local6 = 0

		if (keys.Length != 0)
		    System.Int32 forceDirCurveIndex2 = this.forceDirCurveIndex
		    UnityEngine.AnimationCurve animationCurve2 = curves[forceDirCurveIndex2]

		    UnityEngine.Keyframe[] keys2 = animationCurve2.keys
		    System.Int32 forceDirCurveIndex3 = this.forceDirCurveIndex
		    UnityEngine.AnimationCurve animationCurve3 = curves[forceDirCurveIndex3]

		    System.Int32 length = animationCurve3.length
		    System.Int64 local16 = length * 28
		    local16 += 32
		    local16 += keys2

		    [instruction error - managed method being called is null]
		else
		    ulong local17 = 0
		endif
        
		System.Int32 upDirCurveIndex = this.upDirCurveIndex
		UnityEngine.AnimationCurve animationCurve4 = curves[upDirCurveIndex]

		UnityEngine.Keyframe[] keys3 = animationCurve4.keys

		if (keys3.Length == 0)
            goto INSN_1839F90FC
        endif
		System.Int32 upDirCurveIndex2 = this.upDirCurveIndex
		UnityEngine.AnimationCurve animationCurve5 = curves[upDirCurveIndex2]

		UnityEngine.Keyframe[] keys4 = animationCurve5.keys
		System.Int32 upDirCurveIndex3 = this.upDirCurveIndex
		UnityEngine.AnimationCurve animationCurve6 = curves[upDirCurveIndex3]

		System.Int32 length2 = animationCurve6.length
		System.Int64 local31 = length2 * 28
		local31 += 32
		local31 += keys4

		[instruction error - managed method being called is null]

		INSN_1839F90FC:

		System.Single single = UnityEngine.Mathf.Clamp(local17, local6, local17) //(Single value, Single min, Single max)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/PositionOffset
	System.Void CrossFadeStart()
		RootMotion.FinalIK.HitReactionVRIK/PositionOffset/PositionOffsetLink[] offsetLinks = this.offsetLinks
		ulong local2 = 0
		System.Int32 length = offsetLinks.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReactionVRIK/PositionOffset/PositionOffsetLink positionOffsetLink = offsetLinks[local2]

		    positionOffsetLink.CrossFadeStart()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/PositionOffset
	System.Void OnApply(RootMotion.FinalIK.VRIK ik, UnityEngine.AnimationCurve[] curves, System.Single weight)
		ulong local4 = 0

		UnityEngine.Transform transform = ik.transform

		UnityEngine.Vector3 up = .up
		System.Single single = up.z
		System.Single single2 = this.<force>k__BackingField.z

		System.Single magnitude = .magnitude
		System.Int32 forceDirCurveIndex = this.forceDirCurveIndex
		UnityEngine.AnimationCurve animationCurve = curves[forceDirCurveIndex]
		System.Single timer = this.<timer>k__BackingField

		System.Single single3 = animationCurve.Evaluate(timer) //(Single time)
		System.Single single4 = this.<force>k__BackingField.z
		System.Int32 upDirCurveIndex = this.upDirCurveIndex
		UnityEngine.AnimationCurve animationCurve2 = curves[upDirCurveIndex]
		System.Single timer2 = this.<timer>k__BackingField

		System.Single single5 = animationCurve2.Evaluate(timer2) //(Single time)
		timer2 = single5
		RootMotion.FinalIK.HitReactionVRIK/PositionOffset/PositionOffsetLink[] offsetLinks = this.offsetLinks
		ulong local25 = 0
		System.Int32 length = offsetLinks.Length

		if (local25 < length)
		    RootMotion.FinalIK.HitReactionVRIK/PositionOffset/PositionOffsetLink positionOffsetLink = offsetLinks[local25]

		    positionOffsetLink.Apply()
		    local25 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/PositionOffset
	System.Void .ctor()
		this.upDirCurveIndex = 1
		this.crossFadeTime = 0.1

		base..ctor()
		return


