Type: ConstraintPositionOffset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPositionOffset
	System.Void UpdateConstraint()
		ulong local1 = 0

		if (local1 < )
		    UnityEngine.Transform transform = this.transform
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local4) //(Object x, Object y)

		    if (boolean != False)

		        if (this.initiated == False)
		            UnityEngine.Transform transform2 = this.transform

		            UnityEngine.Vector3 localPosition = transform.localPosition
		            UnityEngine.Transform transform3 = this.transform
		            System.Single single = localPosition.z
		            this.defaultLocalPosition.z = single

		            UnityEngine.Vector3 localPosition2 = transform.localPosition
		            System.Single single2 = localPosition2.z
		            this.lastLocalPosition.z = single2
		            this.initiated = True
		        endif
                
		        UnityEngine.Transform transform4 = this.transform

		        UnityEngine.Vector3 localPosition3 = transform.localPosition
		        System.Single single3 = this.lastLocalPosition.z

		        System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()

		        if (boolean2 == False)
                    goto INSN_183A4A333
                endif
		        UnityEngine.Transform transform5 = this.transform

		        UnityEngine.Vector3 localPosition4 = single3.localPosition
		        System.Single single4 = localPosition4.z
		        this.defaultLocalPosition.z = single4

		        INSN_183A4A333:
		        UnityEngine.Transform transform6 = this.transform

		        transform6.set_localPosition()
		        UnityEngine.Transform transform7 = this.transform

		        UnityEngine.Vector3 position = transform6.position

		        transform7.set_position()
		        UnityEngine.Transform transform8 = this.transform

		        UnityEngine.Vector3 localPosition5 = transform7.localPosition
		        System.Single single5 = localPosition5.z
		        this.lastLocalPosition.z = single5
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPositionOffset
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPositionOffset
	System.Void .ctor(UnityEngine.Transform transform)

		base..ctor()
		this.transform = transform



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ConstraintPositionOffset
	System.Boolean get_positionChanged()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = this.lastLocalPosition.z
		System.Single single2 = localPosition.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()
		return boolean
		throw new System.NullReferenceException()


