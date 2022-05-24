Type: Map


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser/Map
	System.Void .ctor(UnityEngine.Transform bone, UnityEngine.Transform target)

		base..ctor()
		this.bone = bone
		this.target = target
		UnityEngine.Transform bone = this.bone

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform bone2 = this.bone
		System.Single single = localPosition.z
		this.defaultLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotation = constant9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser/Map
	System.Void StoreDefaultState()
		UnityEngine.Transform bone = this.bone

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform bone2 = this.bone
		System.Single single = localPosition.z
		this.defaultLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotation = constant5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser/Map
	System.Void FixTransform()
		UnityEngine.Transform bone = this.bone
		System.Single single = this.defaultLocalPosition.z

		bone.set_localPosition()
		UnityEngine.Transform bone2 = this.bone
		UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		bone2.localRotation = defaultLocalRotation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser/Map
	System.Void Update(System.Single localRotationWeight, System.Single localPositionWeight)
		UnityEngine.Transform bone = this.bone

		UnityEngine.Quaternion localRotation = this.localRotation
		UnityEngine.Transform target = this.target

		UnityEngine.Quaternion localRotation2 = this.localRotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()

		bone.set_localRotation()
		UnityEngine.Transform bone2 = this.bone

		UnityEngine.Vector3 localPosition = bone.localPosition
		UnityEngine.Transform target2 = this.target

		UnityEngine.Vector3 localPosition2 = bone.localPosition
		ulong local19 = 0
		System.Single single = localPosition2.z

		System.Single single2 = UnityEngine.Mathf.Clamp01(localPositionWeight) //(Single value)
		localPositionWeight = localRotationWeight

		bone2.localPosition = local19
		return
		throw new System.NullReferenceException()


