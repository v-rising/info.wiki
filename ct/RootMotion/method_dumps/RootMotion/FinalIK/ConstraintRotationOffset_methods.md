Type: ConstraintRotationOffset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotationOffset
	System.Void UpdateConstraint()
		ulong local1 = 0

		if (local1 < )
		    UnityEngine.Transform transform = this.transform
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local4) //(Object x, Object y)

		    if (boolean != False)

		        if (this.initiated == False)
		            UnityEngine.Transform transform2 = this.transform

		            UnityEngine.Quaternion localRotation = .localRotation
		            UnityEngine.Transform transform3 = this.transform
		            this.defaultLocalRotation = constant13

		            UnityEngine.Quaternion localRotation2 = .localRotation
		            this.initiated = True
		            this.lastLocalRotation = constant16
		        endif
                
		        UnityEngine.Transform transform4 = this.transform

		        UnityEngine.Quaternion localRotation3 = .localRotation
		        UnityEngine.Quaternion lastLocalRotation = this.lastLocalRotation

		        System.Boolean boolean2 = UnityEngine.Quaternion.op_Inequality()

		        if (boolean2 == False)
                    goto INSN_185177DBC
                endif
		        UnityEngine.Transform transform5 = this.transform

		        UnityEngine.Quaternion localRotation4 = .localRotation
		        this.defaultLocalRotation = constant25

		        INSN_185177DBC:
		        UnityEngine.Transform transform6 = this.transform
		        UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		        transform6.localRotation = defaultLocalRotation
		        UnityEngine.Transform transform7 = this.transform

		        UnityEngine.Quaternion rotation = .rotation
		        UnityEngine.Quaternion offset = this.offset

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()

		        transform7.set_rotation()
		        UnityEngine.Transform transform8 = this.transform

		        UnityEngine.Quaternion localRotation5 = .localRotation
		        this.lastLocalRotation = constant38
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotationOffset
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotationOffset
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.transform = transform



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintRotationOffset
	System.Boolean get_rotationChanged()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion localRotation = .localRotation
		UnityEngine.Quaternion lastLocalRotation = this.lastLocalRotation

		System.Boolean boolean = UnityEngine.Quaternion.op_Inequality()
		return boolean
		throw new System.NullReferenceException()


