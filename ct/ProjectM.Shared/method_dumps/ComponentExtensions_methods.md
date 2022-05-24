Type: ComponentExtensions


	Generated Pseudocode:

	Declaring Type: ComponentExtensions
	static System.String GetHierarchicalPath(UnityEngine.Transform transform)
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local2) //(Object x, Object y)

		if (boolean == False)

		    System.String name = transform.name

		    UnityEngine.Transform parent = transform.parent
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, local9) //(Object x, Object y)

		    if (boolean2 != False)

		        System.String name2 = parent.name

		        System.String string = System.String.Concat(name2, ">", name) //(String str0, String str1, String str2)
		    endif
            

		    System.String string2 = System.String.Concat("'", name, "'") //(String str0, String str1, String str2)
		    return string2
		endif
        
		return "null"
		throw new System.NullReferenceException()


