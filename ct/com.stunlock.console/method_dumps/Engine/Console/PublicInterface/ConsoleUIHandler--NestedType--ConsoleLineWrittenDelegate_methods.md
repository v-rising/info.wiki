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
            goto INSN_1856C7BC4
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1856C782E
        endif
		throw new System.ExecutionEngineException()

		INSN_1856C782E:

		if (local9 == 0)
            goto INSN_1856C785A
        endif

		if (local8 == 2)
            goto INSN_1856C7B8C
        endif

		INSN_1856C785A:

		if (local8 == 2)
            goto INSN_1856C7A1A
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_1856C7B8C
        endif

		if ( == 0)
            goto INSN_1856C7B8C
        endif

		if (local10 == 0)
            goto INSN_1856C7961
        endif

		if (local10 == 0)
            goto INSN_1856C7933
        endif

		if (local6 >= local11)
            goto INSN_1856C78E7
        endif
		local6 += local6

		if (local6 == local11)
            goto INSN_1856C7916
        endif
		local6 += 1

		INSN_1856C78E7:
		  = local6.

		INSN_1856C7916:
		unformattedConsoleLine += unformattedConsoleLine
		local6 += 312
		local6 += constant11

		INSN_1856C7933:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856C7961:

		if (constant14 == 0)
            goto INSN_1856C79F5
        endif

		if (local6 >= local12)
            goto INSN_1856C79A9
        endif
		local6 += local6

		if (local6 == local12)
            goto INSN_1856C79C9
        endif
		local6 += 1

		INSN_1856C79A9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856C79C9:
		local6 += local6
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856C79F5:
		 += constant18

		[instruction error - managed method being called is null]

		INSN_1856C7A1A:

		if ( == 0)
            goto INSN_1856C7B8C
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_1856C7847
        endif
		  = local13.

		if (consoleLine != 1)
            goto INSN_1856C7847
        endif

		if ( == 0)
            goto INSN_1856C7847
        endif

		if (local13 == 0)
            goto INSN_1856C7B3A
        endif

		if (local13 == 0)
            goto INSN_1856C7B09
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_1856C7AB7
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_1856C7AEC
        endif
		local14 += 1

		INSN_1856C7AB7:
		  = local14.
		ulong local16 = 0

		INSN_1856C7AEC:
		consoleLine += consoleLine
		local16 += 312
		local16 += constant17

		INSN_1856C7B09:
		local16 += 20
		local16 += local16

		INSN_1856C7B3A:

		if (local16 == 0)
            goto INSN_1856C7B62
        endif
		ulong local18 = 0

		INSN_1856C7B62:
		local18 += 312
		 += local18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856C7B8C:
		local6 += 1

		INSN_1856C7BC4:
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.IAsyncResult BeginInvoke(System.String consoleLine, System.String unformattedConsoleLine, System.AsyncCallback callback, System.Object object)
		return callback



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
	System.Void EndInvoke(System.IAsyncResult result)


