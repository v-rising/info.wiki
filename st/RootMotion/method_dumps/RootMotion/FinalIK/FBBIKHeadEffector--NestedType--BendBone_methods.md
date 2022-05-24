Type: BendBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector/BendBone
	System.Void .ctor()
		this.weight = 0.5

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.defaultLocalRotation = constant2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector/BendBone
	System.Void .ctor(UnityEngine.Transform transform, System.Single weight)
		this.weight = 0.5

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.defaultLocalRotation = constant2

		base..ctor()
		this.transform = transform
		this.weight = weight
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector/BendBone
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotation = constant3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBBIKHeadEffector/BendBone
	System.Void FixTransforms()
		UnityEngine.Transform transform = this.transform
		UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		transform.localRotation = defaultLocalRotation
		return
		throw new System.NullReferenceException()


