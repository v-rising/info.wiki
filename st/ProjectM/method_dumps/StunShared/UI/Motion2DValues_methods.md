Type: Motion2DValues


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DValues
	static StunShared.UI.Motion2DValues Default()
		ulong local0 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		UnityEngine.Color white = UnityEngine.Color.white
		ulong local4 = 0

		UnityEngine.Vector2 one = UnityEngine.Vector2.one
		ulong local6 = 0

		UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = zero2
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DValues
	static System.Boolean op_Equality(StunShared.UI.Motion2DValues a, StunShared.UI.Motion2DValues b)

		System.Boolean boolean = UnityEngine.Color.op_Equality()

		if (boolean != False)
		    UnityEngine.Vector2 scale = a.Scale
		else
		    ulong local17 = 0
		endif
        
		return local17



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DValues
	static System.Boolean op_Inequality(StunShared.UI.Motion2DValues a, StunShared.UI.Motion2DValues b)
		System.Single single = b.Size.y
		System.Single single2 = b.Color.g
		UnityEngine.Vector2 scale = b.Scale
		System.Single single3 = a.Color.g

		System.Boolean boolean = StunShared.UI.Motion2DValues.op_Equality()
		System.Boolean local12 = boolean == False
		return local12



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DValues
	System.Int32 GetHashCode()
		System.Single single = this.Size.y
		System.Single single2 = this.Color.g
		UnityEngine.Vector2 scale = this.Scale

		System.Int32 hashCode = single.GetHashCode()
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DValues
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        System.Single single = this.Size.y
		        System.Single single2 = this.Color.g
		        UnityEngine.Vector2 scale = this.Scale
		        local8 = obj
		        local9 = obj
		        local10 = obj
		        local11 = obj

		        System.Boolean boolean = StunShared.UI.Motion2DValues.op_Equality()
		        return boolean
		    endif
            
		    ulong local13 = 0
		    return local13


