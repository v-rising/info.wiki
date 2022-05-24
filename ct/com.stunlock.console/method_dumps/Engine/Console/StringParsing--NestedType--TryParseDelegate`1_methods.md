Type: TryParseDelegate`1


	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseDelegate`1
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseDelegate`1
	System.Boolean Invoke(System.String s, T& value)
		  = this.

		if ( != 0)
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_180EDB63F
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_180EDB23E
        endif
		throw new System.ExecutionEngineException()

		INSN_180EDB23E:

		if (local7 == 0)
            goto INSN_180EDB26A
        endif

		if (local6 == 2)
            goto INSN_180EDB5FF
        endif

		INSN_180EDB26A:

		if (local6 == 2)
            goto INSN_180EDB428
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_180EDB5FF
        endif

		if ( == 0)
            goto INSN_180EDB5FF
        endif

		if (local8 == 0)
            goto INSN_180EDB36F
        endif

		if (local8 == 0)
            goto INSN_180EDB342
        endif

		if (local4 >= local9)
            goto INSN_180EDB2F7
        endif
		local4 += local4

		if (local4 == local9)
            goto INSN_180EDB326
        endif
		local4 += 1

		INSN_180EDB2F7:
		  = local4.

		INSN_180EDB326:
		value += value
		local4 += 312
		local4 += constant10

		INSN_180EDB342:
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180EDB36F:

		if (constant13 == 0)
            goto INSN_180EDB402
        endif

		if (local4 >= local10)
            goto INSN_180EDB3B7
        endif
		local4 += local4

		if (local4 == local10)
            goto INSN_180EDB3D7
        endif
		local4 += 1

		INSN_180EDB3B7:
		  = local4.

		INSN_180EDB3D7:
		value += value
		local4 += 312
		local4 += constant16
		  = local4.

		INSN_180EDB402:
		 += 312
		 += s
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180EDB428:

		if ( == 0)
            goto INSN_180EDB5FF
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_180EDB257
        endif
		  = local11.

		if (s != 1)
            goto INSN_180EDB257
        endif

		if ( == 0)
            goto INSN_180EDB257
        endif

		if (local11 == 0)
            goto INSN_180EDB549
        endif

		if (local11 == 0)
            goto INSN_180EDB517
        endif
		ulong local12 = 0

		if (local12 >= local13)
            goto INSN_180EDB4C7
        endif
		local12 += local12

		if (local12 == local13)
            goto INSN_180EDB4FB
        endif
		local12 += 1

		INSN_180EDB4C7:
		  = local12.
		ulong local14 = 0

		INSN_180EDB4FB:
		s += s
		local14 += 312
		local14 += constant16

		INSN_180EDB517:
		local14 += 20
		local14 += local14

		INSN_180EDB549:

		if (local14 == 0)
            goto INSN_180EDB5D7
        endif
		ulong local16 = 0

		if (local16 >= local17)
            goto INSN_180EDB599
        endif
		local16 += local16

		if (local16 == local17)
            goto INSN_180EDB5BB
        endif
		local16 += 1

		INSN_180EDB599:
		  = local14.
		ulong local18 = 0

		INSN_180EDB5BB:
		value += value
		local18 += 312
		local18 += constant16

		INSN_180EDB5D7:
		local18 += 312
		local17 += local18
		  = local17.

		INSN_180EDB5FF:
		local4 += 1
		return local18

		INSN_180EDB63F:
		ulong local21 = 0
		return local21



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseDelegate`1
	System.IAsyncResult BeginInvoke(System.String s, T& value, System.AsyncCallback callback, System.Object object)
		return Nullable`1



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/TryParseDelegate`1
	System.Boolean EndInvoke(T& value, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


