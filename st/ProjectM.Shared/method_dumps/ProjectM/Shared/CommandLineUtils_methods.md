Type: CommandLineUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterString(System.String[] commandLineArgs, System.String parameterName, System.String& parameterValue, System.String defaultValue)

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]
		        parameterValue. = string
		    else
		        parameterValue. = defaultValue
		        ulong local8 = 0
		    endif
            
		    return local8
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterBool(System.String[] commandLineArgs, System.String parameterName, System.Boolean& parameterValue, System.Boolean defaultValue)

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]

		        System.Boolean boolean2 = System.Boolean.TryParse()

		        if (boolean2 != False)
		            parameterValue.m_value = local4
		        else
		            parameterValue.m_value = defaultValue
		            ulong local11 = 0
		        endif
                
		        return local11
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterInt(System.String[] commandLineArgs, System.String parameterName, System.Int32& parameterValue, System.Int32 defaultValue)

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]

		        System.Boolean boolean2 = System.Int32.TryParse()

		        if (boolean2 != False)
		            parameterValue.m_value = local4
		        else
		            parameterValue.m_value = defaultValue
		            ulong local11 = 0
		        endif
                
		        return local11
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterULong(System.String[] commandLineArgs, System.String parameterName, System.UInt64& parameterValue, System.UInt64 defaultValue)

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]

		        System.Boolean boolean2 = System.UInt64.TryParse(string, local4) //(String s, UInt64& result)

		        if (boolean2 != False)
		            parameterValue.m_value = local4
		        else
		            parameterValue.m_value = defaultValue
		            ulong local11 = 0
		        endif
                
		        return local11
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterUInt(System.String[] commandLineArgs, System.String parameterName, System.UInt32& parameterValue, System.UInt32 defaultValue)

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]

		        System.Boolean boolean2 = System.UInt32.TryParse()

		        if (boolean2 != False)
		            parameterValue.m_value = local4
		        else
		            parameterValue.m_value = defaultValue
		            ulong local11 = 0
		        endif
                
		        return local11
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.CommandLineUtils
	static System.Boolean TryGetParameterUShort(System.String[] commandLineArgs, System.String parameterName, System.UInt16& parameterValue, System.UInt16 defaultValue)
		ulong local4 = 0

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, parameterName) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = System.Array.IndexOf<System.String>()
		    int32 += 1

		    if (int32 < commandLineArgs.Length)
		        System.String string = commandLineArgs[int32]

		        System.Boolean boolean2 = System.UInt16.TryParse(string, local4) //(String s, UInt16& result)

		        if (boolean2 != False)
		            parameterValue.m_value = local4
		        else
		            parameterValue.m_value = defaultValue
		            ulong local11 = 0
		        endif
                
		        return local11
		        throw new System.IndexOutOfRangeException()


