Type: Child


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Child
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.t = transform
		UnityEngine.Transform transform = this.t

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform transform2 = this.t
		System.Single single = localPosition.z
		this.localPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.localRotation = constant8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Child
	System.Void FixTransform(System.Single weight)
		ulong local2 = 0

		if (local2 < weight)
		    UnityEngine.Transform transform = this.t

		    if (weight >= 1)
                goto INSN_185E5AE73
            endif

		    UnityEngine.Vector3 localPosition = this.localPosition
		    System.Single single = this.localPosition.z
		    ulong local7 = 0

		    System.Single single2 = UnityEngine.Mathf.Clamp01(weight) //(Single value)

		    transform.localPosition = local7
		    UnityEngine.Transform transform2 = this.t

		    UnityEngine.Quaternion localRotation = transform.localRotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()

		    transform2.set_localRotation()
		endif
        
		return

		INSN_185E5AE73:

		this.set_localPosition(null) //(Vector3 value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/Child
	System.Void StoreLocalState()
		UnityEngine.Transform transform = this.t

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform transform2 = this.t
		System.Single single = localPosition.z
		this.localPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.localRotation = constant5
		return
		throw new System.NullReferenceException()


