Type: TryParseNumberDelegate`1


	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate`1
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate`1
	System.Boolean Invoke(System.String s, System.Globalization.NumberStyles numberStyle, System.IFormatProvider formatProvider, T& value)
		  = this.
		System.Int32 local5 = numberStyle.value__

		if ( != 0)
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184567708
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1845672EE
        endif
		throw new System.ExecutionEngineException()

		INSN_1845672EE:

		if (local10 == 0)
            goto INSN_184567324
        endif

		if (local7 == 4)
            goto INSN_1845676AA
        endif

		INSN_184567324:

		if (local7 == 4)
            goto INSN_1845674BA
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_1845676AA
        endif

		if ( == 0)
            goto INSN_1845676AA
        endif

		if (local12 == 0)
            goto INSN_184567411
        endif

		if (local12 == 0)
            goto INSN_1845673DC
        endif
		ulong local13 = 0

		if (local13 >= local14)
            goto INSN_1845673A7
        endif
		local13 += local13

		if (local13 == local14)
            goto INSN_1845673BC
        endif
		local13 += 1

		INSN_1845673A7:
		  = local13.

		INSN_1845673BC:
		local13 += local13
		local13 += 312
		local13 += constant11
		  = local13.

		INSN_1845673DC:
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184567411:

		if (constant13 == 0)
            goto INSN_1845674A4
        endif
		ulong local16 = 0

		if (local16 >= local17)
            goto INSN_184567458
        endif
		local16 += local16

		if (local16 == local17)
            goto INSN_184567487
        endif
		local16 += 1

		INSN_184567458:
		  = local16.

		INSN_184567487:
		local5 += local5
		local16 += local16

		INSN_1845674A4:
		 += 312
		 += s

		INSN_1845674BA:

		if ( == 0)
            goto INSN_1845676AA
        endif
		System.Int64 local18 = 0xFFFF

		if ( == local18)
            goto INSN_184567307
        endif
		  = local18.

		if (s != 1)
            goto INSN_184567307
        endif

		if ( == 0)
            goto INSN_184567307
        endif

		if (local18 == 0)
            goto INSN_1845675CA
        endif

		if (local18 == 0)
            goto INSN_1845675B7
        endif
		ulong local19 = 0

		if (local19 >= local20)
            goto INSN_184567557
        endif
		local19 += local19

		if (local19 == local20)
            goto INSN_18456759B
        endif
		local19 += 1

		INSN_184567557:
		  = local19.

		INSN_18456759B:
		s += s
		 += 312
		 += constant16

		INSN_1845675B7:
		 += 20
		 += constant26

		INSN_1845675CA:

		if (constant26 == 0)
            goto INSN_18456766F
        endif
		ulong local22 = 0

		if (local22 >= local23)
            goto INSN_184567619
        endif
		local22 += local22

		if (local22 == local23)
            goto INSN_184567652
        endif
		local22 += 1

		INSN_184567619:

		INSN_184567652:
		local5 += local5
		 += constant29

		INSN_18456766F:
		 += 312
		 += constant29

		INSN_1845676AA:
		local7 += 1
		return constant29

		INSN_184567708:
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate`1
	System.IAsyncResult BeginInvoke(System.String s, System.Globalization.NumberStyles numberStyle, System.IFormatProvider formatProvider, T& value, System.AsyncCallback callback, System.Object object)
		return NumberStyles



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseNumberDelegate`1
	System.Boolean EndInvoke(T& value, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


