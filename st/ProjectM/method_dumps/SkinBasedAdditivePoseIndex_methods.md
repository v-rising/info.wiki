Type: SkinBasedAdditivePoseIndex


	Generated Pseudocode:

	Declaring Type: SkinBasedAdditivePoseIndex
	System.Void OnEnable()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local3) //(Object x, Object y)

		if (boolean != False)

		    component.SetFloat("float_additivePoseIndex", local2) //(String name, Single value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SkinBasedAdditivePoseIndex
	System.Void .ctor()

		base..ctor()
		return


