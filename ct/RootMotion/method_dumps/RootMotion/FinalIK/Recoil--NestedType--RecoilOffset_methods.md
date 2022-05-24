Type: RecoilOffset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil/RecoilOffset
	System.Void Start()
		System.Single additivity = this.additivity
		ulong local2 = 0

		if (local2 < additivity)
		    System.Single single = this.lastOffset.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ClampMagnitude()
		    System.Single single2 = vector3.z
		    this.additiveOffset.z = single2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil/RecoilOffset
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, UnityEngine.Quaternion rotation, System.Single masterWeight, System.Single length, System.Single timeLeft)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		System.Single single2 = UnityEngine.Mathf.Clamp01()
		this.additiveOffset.z = single

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector32.z
		RootMotion.FinalIK.Recoil/RecoilOffset/EffectorLink[] effectorLinks = this.effectorLinks
		ulong local21 = 0
		single2 = masterWeight
		this.lastOffset.z = single3
		System.Int32 length = effectorLinks.Length

		if (local21 < length)
		    RootMotion.FinalIK.Recoil/RecoilOffset/EffectorLink effectorLink = effectorLinks[local21]
		    RootMotion.FinalIK.FullBodyBipedEffector effector = effectorLink.effector

		    RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)
		    single2 = masterWeight
		    local21 += 1
		    effector2.positionOffset.z = effector2
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Recoil/RecoilOffset
	System.Void .ctor()
		this.additivity = 1
		this.maxAdditiveOffsetMag = 0.2

		base..ctor()
		return


