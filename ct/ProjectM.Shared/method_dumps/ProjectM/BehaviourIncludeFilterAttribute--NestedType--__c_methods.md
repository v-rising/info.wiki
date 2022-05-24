Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourIncludeFilterAttribute/<>c
	static System.Void .cctor()
		ProjectM.BehaviourIncludeFilterAttribute/<>c enumeratorInstance = new ProjectM.BehaviourIncludeFilterAttribute/<>c()

		enumeratorInstance..ctor()
		ProjectM.BehaviourIncludeFilterAttribute/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourIncludeFilterAttribute/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourIncludeFilterAttribute/<>c
	System.Type <.ctor>b__2_0(System.String x)
		ulong local3 = 0

		System.Boolean boolean = System.Object.ReferenceEquals("ReflectionType '", local3) //(Object objA, Object objB)

		if (boolean != False)

		    System.String string = System.String.Concat("ReflectionType '", x, "' bound in BehaviourIncludeFilterAttribute could not be found. Please verify the path.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return "ReflectionType '"



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourIncludeFilterAttribute/<>c
	System.Boolean <.ctor>b__2_1(System.Type x)
		ulong local3 = 0

		System.Boolean boolean = System.Type.op_Inequality(x, local3) //(Type left, Type right)
		return boolean


