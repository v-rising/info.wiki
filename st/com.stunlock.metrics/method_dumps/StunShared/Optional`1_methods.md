Type: Optional`1


	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	System.Boolean get_HasValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	T get_Value()

		if ("{il2cpp array field il2cppMethodInfo->}" != 0)
		    this.hasValue = 
		    this. = constant3
		    this. = 
		    return this
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	System.Void .ctor(T value)
		  = .
		this. = constant1
		  = .
		this. = 
		this. = constant1



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	static StunShared.Optional`1<T> Empty()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	static StunShared.Optional`1<T> Create(T value)
		ulong local1 = 0

		if ( == 1)
		endif
        
		value. = local3
		value. = 0
		value. = 0
		value. = 0
		return value



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	static StunShared.Optional`1<T> op_Implicit(T value)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184E4C96F
        endif

		INSN_184E4C96F:
		value. = constant1
		value. = 
		value. = constant1
		value. = 
		return value



	Generated Pseudocode:

	Declaring Type: StunShared.Optional`1
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append("[HasValue: ") //(String value)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append()

		if (constant11 != 0)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(" ,") //(String value)
		      = this.
		      = this.
		      = this.

		    System.Text.StringBuilder stringBuilder5 = stringBuilder.Append()
		endif
        

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append("]") //(String value)

		stringBuilder.GetObjectData()
		return constant23
		throw new System.NullReferenceException()


