Type: RotationOffset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/RotationOffset
	System.Single GetLength(UnityEngine.AnimationCurve[] curves)
		System.Int32 curveIndex = this.curveIndex
		UnityEngine.AnimationCurve animationCurve = curves[curveIndex]

		UnityEngine.Keyframe[] keys = animationCurve.keys

		if (keys.Length != 0)
		    System.Int32 curveIndex2 = this.curveIndex
		    UnityEngine.AnimationCurve animationCurve2 = curves[curveIndex2]

		    UnityEngine.Keyframe[] keys2 = animationCurve2.keys
		    System.Int32 curveIndex3 = this.curveIndex
		    UnityEngine.AnimationCurve animationCurve3 = curves[curveIndex3]

		    System.Int32 length = animationCurve3.length
		    System.Int64 local15 = length * 28
		    local15 += 32
		    local15 += keys2

		    [instruction error - managed method being called is null]
		    return 
		endif
        
		ulong local16 = 0
		return local16
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/RotationOffset
	System.Void CrossFadeStart()
		RootMotion.FinalIK.HitReactionVRIK/RotationOffset/RotationOffsetLink[] offsetLinks = this.offsetLinks
		ulong local2 = 0
		System.Int32 length = offsetLinks.Length

		if (local2 < length)
		    RootMotion.FinalIK.HitReactionVRIK/RotationOffset/RotationOffsetLink rotationOffsetLink = offsetLinks[local2]

		    rotationOffsetLink.CrossFadeStart()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/RotationOffset
	System.Void OnApply(RootMotion.FinalIK.VRIK ik, UnityEngine.AnimationCurve[] curves, System.Single weight)
		UnityEngine.Collider collider = this.collider
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(collider, local6) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Rigidbody rigidbody = this.rigidbody
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(rigidbody, local10) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Collider collider2 = this.collider

		        UnityEngine.Rigidbody component = collider2.GetComponent<UnityEngine.Rigidbody>()
		        this.rigidbody = component
		    endif
            
		    UnityEngine.Rigidbody rigidbody2 = this.rigidbody
		    ulong local16 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(rigidbody2, local16) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1839F9886
            endif
		    UnityEngine.Rigidbody rigidbody3 = this.rigidbody

		    UnityEngine.Vector3 worldCenterOfMass = rigidbody2.worldCenterOfMass

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    System.Int32 curveIndex = this.curveIndex
		    UnityEngine.AnimationCurve animationCurve = curves[curveIndex]
		    System.Single timer = this.<timer>k__BackingField
		    ulong local30 = 0

		    System.Single single = animationCurve.Evaluate(timer) //(Single time)
		    timer = single

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()
		    RootMotion.FinalIK.HitReactionVRIK/RotationOffset/RotationOffsetLink[] offsetLinks = this.offsetLinks
		    ulong local35 = 0
		    System.Int32 length = offsetLinks.Length

		    if (local35 >= length)
                goto INSN_1839F9886
            endif
		    RootMotion.FinalIK.HitReactionVRIK/RotationOffset/RotationOffsetLink rotationOffsetLink = offsetLinks[local35]
		    System.Single crossFader = this.<crossFader>k__BackingField

		    rotationOffsetLink.Apply(ik, local30, crossFader) //(VRIK ik, Quaternion offset, Single crossFader)
		    local35 += 1
		endif
        

		UnityEngine.Debug.LogError("No collider assigned for a HitPointBone in the HitReaction component.") //(Object message)

		INSN_1839F9886:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/RotationOffset
	System.Void .ctor()
		this.crossFadeTime = 0.1

		base..ctor()
		return


