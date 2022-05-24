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
            goto INSN_183DEC0C8
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_183DEBCAE
        endif
		throw new System.ExecutionEngineException()

		INSN_183DEBCAE:

		if (local10 == 0)
            goto INSN_183DEBCE4
        endif

		if (local7 == 4)
            goto INSN_183DEC06A
        endif

		INSN_183DEBCE4:

		if (local7 == 4)
            goto INSN_183DEBE7A
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_183DEC06A
        endif

		if ( == 0)
            goto INSN_183DEC06A
        endif

		if (local12 == 0)
            goto INSN_183DEBDD1
        endif

		if (local12 == 0)
            goto INSN_183DEBD9C
        endif
		ulong local13 = 0

		if (local13 >= local14)
            goto INSN_183DEBD67
        endif
		local13 += local13

		if (local13 == local14)
            goto INSN_183DEBD7C
        endif
		local13 += 1

		INSN_183DEBD67:
		  = local13.

		INSN_183DEBD7C:
		local13 += local13
		local13 += 312
		local13 += constant11
		  = local13.

		INSN_183DEBD9C:
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DEBDD1:

		if (constant13 == 0)
            goto INSN_183DEBE64
        endif
		ulong local16 = 0

		if (local16 >= local17)
            goto INSN_183DEBE18
        endif
		local16 += local16

		if (local16 == local17)
            goto INSN_183DEBE47
        endif
		local16 += 1

		INSN_183DEBE18:
		  = local16.

		INSN_183DEBE47:
		local5 += local5
		local16 += local16

		INSN_183DEBE64:
		 += 312
		 += s

		INSN_183DEBE7A:

		if ( == 0)
            goto INSN_183DEC06A
        endif
		System.Int64 local18 = 0xFFFF

		if ( == local18)
            goto INSN_183DEBCC7
        endif
		  = local18.

		if (s != 1)
            goto INSN_183DEBCC7
        endif

		if ( == 0)
            goto INSN_183DEBCC7
        endif

		if (local18 == 0)
            goto INSN_183DEBF8A
        endif

		if (local18 == 0)
            goto INSN_183DEBF77
        endif
		ulong local19 = 0

		if (local19 >= local20)
            goto INSN_183DEBF17
        endif
		local19 += local19

		if (local19 == local20)
            goto INSN_183DEBF5B
        endif
		local19 += 1

		INSN_183DEBF17:
		  = local19.

		INSN_183DEBF5B:
		s += s
		 += 312
		 += constant16

		INSN_183DEBF77:
		 += 20
		 += constant26

		INSN_183DEBF8A:

		if (constant26 == 0)
            goto INSN_183DEC02F
        endif
		ulong local22 = 0

		if (local22 >= local23)
            goto INSN_183DEBFD9
        endif
		local22 += local22

		if (local22 == local23)
            goto INSN_183DEC012
        endif
		local22 += 1

		INSN_183DEBFD9:

		INSN_183DEC012:
		local5 += local5
		 += constant29

		INSN_183DEC02F:
		 += 312
		 += constant29

		INSN_183DEC06A:
		local7 += 1
		return constant29

		INSN_183DEC0C8:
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


