Type: ConstraintRotation


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotation
	System.Void UpdateConstraint()
		ulong local1 = 0

		if (local1 < )
		    UnityEngine.Transform transform = this.transform
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local4) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform transform2 = this.transform

		        UnityEngine.Quaternion rotation = .rotation
		        UnityEngine.Quaternion rotation2 = this.rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()

		        transform2.set_rotation()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotation
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotation
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.transform = transform


