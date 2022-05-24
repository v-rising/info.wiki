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
            goto INSN_184567708
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1845672EE
        endif
		throw new System.ExecutionEngineException()

		INSN_1845672EE:
		  = local12.

		if (local14 == 0)
            goto INSN_184567324
        endif

		if (local12 == 4)
            goto INSN_1845676AA
        endif

		INSN_184567324:

		if (local13 == 4)
            goto INSN_1845674BA
        endif
		System.Int64 local16 = 0xFFFF

		if (local12.method_info == local16)
            goto INSN_1845676AA
        endif

		if ( == 0)
            goto INSN_1845676AA
        endif
		System.Reflection.MethodInfo method_info = local12.method_info

		if (local16 == 0)
            goto INSN_184567411
        endif

		if (local16 == 0)
            goto INSN_1845673DC
        endif
		ulong local18 = 0
		System.IntPtr invoke_impl = local12.invoke_impl

		if (local18 >= local20)
            goto INSN_1845673A7
        endif
		local18 += local18

		if (local18 == local20)
            goto INSN_1845673BC
        endif
		local18 += 1

		INSN_1845673A7:
		  = local18.

		INSN_1845673BC:
		invoke_impl += invoke_impl
		method_info += constant12
		  = method_info.

		INSN_1845673DC:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184567411:

		if (constant14 == 0)
            goto INSN_1845674A4
        endif
		ulong local22 = 0

		if (local22 >= local23)
            goto INSN_184567458
        endif
		local22 += local22

		if (local22 == local23)
            goto INSN_184567487
        endif
		local22 += 1

		INSN_184567458:
		  = local22.

		INSN_184567487:
		local6 += local6
		local22 += method_info

		INSN_1845674A4:
		 += 312
		 += method_info

		INSN_1845674BA:

		if (method_info == 0)
            goto INSN_1845676AA
        endif
		System.Int64 local24 = 0xFFFF

		if (local12.method_info == local24)
            goto INSN_184567307
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (method_info != 1)
            goto INSN_184567307
        endif

		if ( == 0)
            goto INSN_184567307
        endif

		if (constant20 == 0)
            goto INSN_1845675CA
        endif

		if (constant20 == 0)
            goto INSN_1845675B7
        endif
		ulong local26 = 0

		if (local26 >= local28)
            goto INSN_184567557
        endif
		local26 += local26

		if (local26 == local28)
            goto INSN_18456759B
        endif
		local26 += 1

		INSN_184567557:
		  = local26.

		INSN_18456759B:
		s += s
		 += 312
		 += constant25

		INSN_1845675B7:
		 += 20
		 += constant28
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1845675CA:

		if (constant29 == 0)
            goto INSN_18456766F
        endif
		ulong local30 = 0

		if (local30 >= local31)
            goto INSN_184567619
        endif
		local30 += local30

		if (local30 == local31)
            goto INSN_184567652
        endif
		local30 += 1

		INSN_184567619:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184567652:
		local6 += local6
		 += constant33

		INSN_18456766F:
		 += 312
		 += constant33
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1845676AA:
		local9 += 1
		return constant33

		INSN_184567708:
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


