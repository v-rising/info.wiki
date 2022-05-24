Type: GetArgumentSuggestionsDelegate


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
	Engine.Console.ISuggestionCollection Invoke(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1856C966D
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_1856C92CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1856C92CE:

		if (local11 == 0)
            goto INSN_1856C932F
        endif

		if ( != 3)
            goto INSN_1856C9304
        endif

		INSN_1856C9304:

		INSN_1856C932F:

		if (local10 == 0)
            goto INSN_1856C961E
        endif
		System.Int64 local14 = 0xFFFF

		if (local9.method_info == local14)
            goto INSN_1856C95E3
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_1856C95E3
        endif

		if (constant10 == 0)
            goto INSN_1856C94C7
        endif

		if (constant10 == 0)
            goto INSN_1856C945A
        endif
		ulong local15 = 0
		System.Reflection.MethodInfo method_info = local9.method_info
		System.String currentArgumentInput = input.CurrentArgumentInput

		if (local15 >= local20)
            goto INSN_1856C93E9
        endif
		local15 += local15

		if (local15 == local20)
            goto INSN_1856C943E
        endif
		local15 += 1

		INSN_1856C93E9:
		  = local15.

		INSN_1856C943E:
		local9 += local9
		method_info += constant17

		INSN_1856C945A:
		System.Reflection.MethodInfo method_info2 = local9.method_info
		method_info2 += method_info2
		System.String currentArgumentInput2 = input.CurrentArgumentInput
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856C94C7:

		if (constant20 == 0)
            goto INSN_1856C959C
        endif
		System.Reflection.MethodInfo method_info3 = local9.method_info
		System.String currentArgumentInput3 = input.CurrentArgumentInput
		ulong local26 = 0

		if (local26 >= local27)
            goto INSN_1856C9537
        endif
		local26 += local26

		if (local26 == local27)
            goto INSN_1856C9580
        endif
		local26 += 1

		INSN_1856C9537:
		  = local26.

		INSN_1856C9580:
		 += constant20
		method_info3 += constant22

		INSN_1856C959C:
		System.Reflection.MethodInfo method_info4 = local9.method_info
		  = method_info4.

		INSN_1856C95E3:

		INSN_1856C961E:
		local5 += 1
		return method_info3

		INSN_1856C966D:
		return argumentSuggestionOffset



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
	System.IAsyncResult BeginInvoke(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return constant7



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate
	Engine.Console.ISuggestionCollection EndInvoke(System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset, System.IAsyncResult result)
		return 


