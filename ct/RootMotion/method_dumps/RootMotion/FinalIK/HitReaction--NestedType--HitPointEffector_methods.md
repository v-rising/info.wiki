Type: HitPointEffector


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointEffector
	System.Single GetLength()
		UnityEngine.AnimationCurve offsetInForceDirection = this.offsetInForceDirection

		UnityEngine.Keyframe[] keys = offsetInForceDirection.keys
		ulong local4 = 0

		if (keys.Length != 0)
		    UnityEngine.AnimationCurve offsetInForceDirection2 = this.offsetInForceDirection

		    UnityEngine.Keyframe[] keys2 = offsetInForceDirection2.keys
		    UnityEngine.AnimationCurve offsetInForceDirection3 = this.offsetInForceDirection

		    System.Int32 length = offsetInForceDirection3.length
		    System.Int64 local12 = length * 28
		    local12 += 32
		    local12 += keys2

		    [instruction error - managed method being called is null]
		else
		    ulong local13 = 0
		endif
        
		UnityEngine.AnimationCurve offsetInUpDirection = this.offsetInUpDirection

		UnityEngine.Keyframe[] keys3 = offsetInUpDirection.keys

		if (keys3.Length == 0)
            goto INSN_18510381B
        endif
		UnityEngine.AnimationCurve offsetInUpDirection2 = this.offsetInUpDirection

		UnityEngine.Keyframe[] keys4 = offsetInUpDirection2.keys
		UnityEngine.AnimationCurve offsetInUpDirection3 = this.offsetInUpDirection

		System.Int32 length2 = offsetInUpDirection3.length
		System.Int64 local24 = length2 * 28
		local24 += 32
		local24 += keys4

		[instruction error - managed method being called is null]

		INSN_18510381B:

		System.Single single = UnityEngine.Mathf.Clamp(local13, local4, local13) //(Single value, Single min, Single max)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointEffector
	System.Void CrossFadeStart()
		RootMotion.FinalIK.HitReaction/HitPointEffector/EffectorLink[] effectorLinks = this.effectorLinks
		ulong local2 = 0
		System.Int32 length = effectorLinks.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReaction/HitPointEffector/EffectorLink effectorLink = effectorLinks[local2]

		    effectorLink.CrossFadeStart()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointEffector
	System.Void OnApply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight)
		ulong local3 = 0
		UnityEngine.Transform root = solver.root

		UnityEngine.Vector3 up = .up
		System.Single single = up.z
		System.Single single2 = this.<force>k__BackingField.z

		System.Single magnitude = .magnitude
		UnityEngine.AnimationCurve offsetInForceDirection = this.offsetInForceDirection
		System.Single timer = this.<timer>k__BackingField

		System.Single single3 = offsetInForceDirection.Evaluate(timer) //(Single time)
		System.Single single4 = this.<force>k__BackingField.z
		UnityEngine.AnimationCurve offsetInUpDirection = this.offsetInUpDirection
		System.Single timer2 = this.<timer>k__BackingField

		System.Single single5 = offsetInUpDirection.Evaluate(timer2) //(Single time)
		timer2 = single5
		weight = single5
		RootMotion.FinalIK.HitReaction/HitPointEffector/EffectorLink[] effectorLinks = this.effectorLinks
		ulong local21 = 0
		System.Int32 length = effectorLinks.Length

		if (local21 < length)
		    RootMotion.FinalIK.HitReaction/HitPointEffector/EffectorLink effectorLink = effectorLinks[local21]

		    effectorLink.Apply()
		    local21 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointEffector
	System.Void .ctor()
		this.crossFadeTime = 0.1

		base..ctor()
		return


