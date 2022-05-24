Type: ConsoleLineWrittenDelegate


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.Void Invoke(System.String consoleLine, System.String unformattedConsoleLine)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_183DE0ED4
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_183DE0B3E
        endif
		throw new System.ExecutionEngineException()

		INSN_183DE0B3E:

		if (local9 == 0)
            goto INSN_183DE0B6A
        endif

		if (local8 == 2)
            goto INSN_183DE0E9C
        endif

		INSN_183DE0B6A:

		if (local8 == 2)
            goto INSN_183DE0D2A
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_183DE0E9C
        endif

		if ( == 0)
            goto INSN_183DE0E9C
        endif

		if (local10 == 0)
            goto INSN_183DE0C71
        endif

		if (local10 == 0)
            goto INSN_183DE0C43
        endif

		if (local6 >= local11)
            goto INSN_183DE0BF7
        endif
		local6 += local6

		if (local6 == local11)
            goto INSN_183DE0C26
        endif
		local6 += 1

		INSN_183DE0BF7:
		  = local6.

		INSN_183DE0C26:
		unformattedConsoleLine += unformattedConsoleLine
		local6 += 312
		local6 += constant11

		INSN_183DE0C43:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE0C71:

		if (constant14 == 0)
            goto INSN_183DE0D05
        endif

		if (local6 >= local12)
            goto INSN_183DE0CB9
        endif
		local6 += local6

		if (local6 == local12)
            goto INSN_183DE0CD9
        endif
		local6 += 1

		INSN_183DE0CB9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE0CD9:
		local6 += local6
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE0D05:
		 += constant18

		[instruction error - managed method being called is null]

		INSN_183DE0D2A:

		if ( == 0)
            goto INSN_183DE0E9C
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_183DE0B57
        endif
		  = local13.

		if (consoleLine != 1)
            goto INSN_183DE0B57
        endif

		if ( == 0)
            goto INSN_183DE0B57
        endif

		if (local13 == 0)
            goto INSN_183DE0E4A
        endif

		if (local13 == 0)
            goto INSN_183DE0E19
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_183DE0DC7
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_183DE0DFC
        endif
		local14 += 1

		INSN_183DE0DC7:
		  = local14.
		ulong local16 = 0

		INSN_183DE0DFC:
		consoleLine += consoleLine
		local16 += 312
		local16 += constant17

		INSN_183DE0E19:
		local16 += 20
		local16 += local16

		INSN_183DE0E4A:

		if (local16 == 0)
            goto INSN_183DE0E72
        endif
		ulong local18 = 0

		INSN_183DE0E72:
		local18 += 312
		 += local18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE0E9C:
		local6 += 1

		INSN_183DE0ED4:
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.IAsyncResult BeginInvoke(System.String consoleLine, System.String unformattedConsoleLine, System.AsyncCallback callback, System.Object object)
		return callback



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.Void EndInvoke(System.IAsyncResult result)


