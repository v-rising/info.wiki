Type: <>c__DisplayClass14_0


	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds/<>c__DisplayClass14_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds/<>c__DisplayClass14_0
	System.Boolean <GetTypesDerivedFrom>b__0(System.Type t)
		System.Type type = this.type

		System.Boolean boolean = System.Type.op_Inequality(t, type) //(Type left, Type right)

		if (boolean == False)
		    return boolean
		endif
        
		System.Type type2 = this.type

		System.Reflection.Module module = type2.Module
		return module
		throw new System.NullReferenceException()


