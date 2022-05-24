Type: LookAtBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.transform = transform



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
	System.Void Initiate(UnityEngine.Transform root)
		UnityEngine.Transform transform = this.transform
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local4) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Quaternion rotation = .rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 forward = .forward
		    System.Single single = forward.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single2 = vector3.z
		    this.axis.z = single2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
	System.Void LookAt(UnityEngine.Vector3 direction, System.Single weight)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = this.rotation
		System.Single single = this.axis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = direction.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation2 = single2.rotation
		UnityEngine.Transform transform3 = this.transform

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		transform3.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
	UnityEngine.Vector3 get_forward()

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()


