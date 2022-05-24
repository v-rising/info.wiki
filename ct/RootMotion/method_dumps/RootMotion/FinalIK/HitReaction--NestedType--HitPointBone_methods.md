Type: HitPointBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointBone
	System.Single GetLength()
		UnityEngine.AnimationCurve aroundCenterOfMass = this.aroundCenterOfMass

		UnityEngine.Keyframe[] keys = aroundCenterOfMass.keys

		if (keys.Length != 0)
		    UnityEngine.AnimationCurve aroundCenterOfMass2 = this.aroundCenterOfMass

		    UnityEngine.Keyframe[] keys2 = aroundCenterOfMass2.keys
		    UnityEngine.AnimationCurve aroundCenterOfMass3 = this.aroundCenterOfMass

		    System.Int32 length = aroundCenterOfMass3.length
		    System.Int64 local11 = length * 28
		    local11 += 32
		    local11 += keys2

		    [instruction error - managed method being called is null]
		    return 
		endif
        
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointBone
	System.Void CrossFadeStart()
		RootMotion.FinalIK.HitReaction/HitPointBone/BoneLink[] boneLinks = this.boneLinks
		ulong local2 = 0
		System.Int32 length = boneLinks.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReaction/HitPointBone/BoneLink boneLink = boneLinks[local2]

		    boneLink.CrossFadeStart()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointBone
	System.Void OnApply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight)
		UnityEngine.Rigidbody rigidbody = this.rigidbody
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(rigidbody, local5) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Collider collider = this.collider

		    UnityEngine.Rigidbody component = collider.GetComponent<UnityEngine.Rigidbody>()
		    this.rigidbody = component
		endif
        
		UnityEngine.Rigidbody rigidbody2 = this.rigidbody
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(rigidbody2, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_185103661
        endif
		UnityEngine.Rigidbody rigidbody3 = this.rigidbody

		UnityEngine.Vector3 worldCenterOfMass = rigidbody2.worldCenterOfMass

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		UnityEngine.AnimationCurve aroundCenterOfMass = this.aroundCenterOfMass
		System.Single timer = this.<timer>k__BackingField
		ulong local24 = 0

		System.Single single = aroundCenterOfMass.Evaluate(timer) //(Single time)
		timer = single

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()
		RootMotion.FinalIK.HitReaction/HitPointBone/BoneLink[] boneLinks = this.boneLinks
		ulong local29 = 0
		System.Int32 length = boneLinks.Length

		if (local29 >= length)
            goto INSN_185103661
        endif
		RootMotion.FinalIK.HitReaction/HitPointBone/BoneLink boneLink = boneLinks[local29]
		System.Single crossFader = this.<crossFader>k__BackingField

		boneLink.Apply(solver, local24, crossFader) //(IKSolverFullBodyBiped solver, Quaternion offset, Single crossFader)
		local29 += 1

		INSN_185103661:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPointBone
	System.Void .ctor()
		this.crossFadeTime = 0.1

		base..ctor()
		return


