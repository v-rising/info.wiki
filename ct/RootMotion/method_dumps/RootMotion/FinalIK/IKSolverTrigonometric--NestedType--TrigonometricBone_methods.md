Type: TrigonometricBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
	System.Void Initiate(UnityEngine.Vector3 childPosition, UnityEngine.Vector3 bendNormal)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = this.position

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.RotationToLocalSpace()
		UnityEngine.Transform transform3 = this.transform
		this.targetToLocalSpace = constant5

		UnityEngine.Quaternion rotation2 = this.rotation

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()
		System.Single single = bendNormal.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this.defaultLocalBendNormal.z = single2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
	UnityEngine.Quaternion GetRotation(UnityEngine.Vector3 direction, UnityEngine.Vector3 bendNormal)
		System.Single single = bendNormal.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		  = direction.

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		this. = constant9
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
	UnityEngine.Vector3 GetBendNormalFromCurrentRotation()

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
	System.Void .ctor()

		base..ctor()
		return


