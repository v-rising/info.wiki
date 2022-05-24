Type: TryParseNumberDelegate


	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate
	System.Boolean Invoke(System.String s, System.Globalization.NumberStyles numberStyle, System.IFormatProvider formatProvider, System.Object& value)
		System.Delegate[] delegates = this.delegates
		System.Int32 local6 = numberStyle.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        
		ulong local9 = 0

		if (local8 == 0)
            goto INSN_183DEC0C8
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_183DEBCAE
        endif
		throw new System.ExecutionEngineException()

		INSN_183DEBCAE:
		  = local12.

		if (local14 == 0)
            goto INSN_183DEBCE4
        endif

		if (local12 == 4)
            goto INSN_183DEC06A
        endif

		INSN_183DEBCE4:

		if (local13 == 4)
            goto INSN_183DEBE7A
        endif
		System.Int64 local16 = 0xFFFF

		if (local12.method_info == local16)
            goto INSN_183DEC06A
        endif

		if ( == 0)
            goto INSN_183DEC06A
        endif
		System.Reflection.MethodInfo method_info = local12.method_info

		if (local16 == 0)
            goto INSN_183DEBDD1
        endif

		if (local16 == 0)
            goto INSN_183DEBD9C
        endif
		ulong local18 = 0
		System.IntPtr invoke_impl = local12.invoke_impl

		if (local18 >= local20)
            goto INSN_183DEBD67
        endif
		local18 += local18

		if (local18 == local20)
            goto INSN_183DEBD7C
        endif
		local18 += 1

		INSN_183DEBD67:
		  = local18.

		INSN_183DEBD7C:
		invoke_impl += invoke_impl
		method_info += constant12
		  = method_info.

		INSN_183DEBD9C:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DEBDD1:

		if (constant14 == 0)
            goto INSN_183DEBE64
        endif
		ulong local22 = 0

		if (local22 >= local23)
            goto INSN_183DEBE18
        endif
		local22 += local22

		if (local22 == local23)
            goto INSN_183DEBE47
        endif
		local22 += 1

		INSN_183DEBE18:
		  = local22.

		INSN_183DEBE47:
		local6 += local6
		local22 += method_info

		INSN_183DEBE64:
		 += 312
		 += method_info

		INSN_183DEBE7A:

		if (method_info == 0)
            goto INSN_183DEC06A
        endif
		System.Int64 local24 = 0xFFFF

		if (local12.method_info == local24)
            goto INSN_183DEBCC7
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (method_info != 1)
            goto INSN_183DEBCC7
        endif

		if ( == 0)
            goto INSN_183DEBCC7
        endif

		if (constant20 == 0)
            goto INSN_183DEBF8A
        endif

		if (constant20 == 0)
            goto INSN_183DEBF77
        endif
		ulong local26 = 0

		if (local26 >= local28)
            goto INSN_183DEBF17
        endif
		local26 += local26

		if (local26 == local28)
            goto INSN_183DEBF5B
        endif
		local26 += 1

		INSN_183DEBF17:
		  = local26.

		INSN_183DEBF5B:
		s += s
		 += 312
		 += constant25

		INSN_183DEBF77:
		 += 20
		 += constant28
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DEBF8A:

		if (constant29 == 0)
            goto INSN_183DEC02F
        endif
		ulong local30 = 0

		if (local30 >= local31)
            goto INSN_183DEBFD9
        endif
		local30 += local30

		if (local30 == local31)
            goto INSN_183DEC012
        endif
		local30 += 1

		INSN_183DEBFD9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DEC012:
		local6 += local6
		 += constant33

		INSN_183DEC02F:
		 += 312
		 += constant33
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DEC06A:
		local9 += 1
		return constant33

		INSN_183DEC0C8:
		ulong local37 = 0
		return local37



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate
	System.IAsyncResult BeginInvoke(System.String s, System.Globalization.NumberStyles numberStyle, System.IFormatProvider formatProvider, System.Object& value, System.AsyncCallback callback, System.Object object)
		return constant9



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate
	System.Boolean EndInvoke(System.Object& value, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


