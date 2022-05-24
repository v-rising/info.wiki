Type: ConstraintPosition


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPosition
	System.Void UpdateConstraint()
		ulong local1 = 0

		if (local1 < )
		    UnityEngine.Transform transform = this.transform
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local4) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform transform2 = this.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = this.position.z
		        System.Single weight = this.weight
		        System.Single single2 = position.z

		        System.Single single3 = UnityEngine.Mathf.Clamp01(weight) //(Single value)

		        transform2.set_position()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPosition
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPosition
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.transform = transform


