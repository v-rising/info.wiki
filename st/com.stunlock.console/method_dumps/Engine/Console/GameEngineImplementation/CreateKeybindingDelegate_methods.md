Type: CreateKeybindingDelegate


	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	Engine.Console.GameEngineImplementation.IKeybinding Invoke(System.String keybindingString, System.String scriptToRun)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        

		if (local6 == 0)
            goto INSN_182880F61
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_182880BBE
        endif
		throw new System.ExecutionEngineException()

		INSN_182880BBE:

		if (local9 == 0)
            goto INSN_182880BEA
        endif

		if (local8 == 2)
            goto INSN_182880F1C
        endif

		INSN_182880BEA:

		if (local8 == 2)
            goto INSN_182880DAA
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_182880F1C
        endif

		if ( == 0)
            goto INSN_182880F1C
        endif

		if (local10 == 0)
            goto INSN_182880CF1
        endif

		if (local10 == 0)
            goto INSN_182880CC3
        endif

		if (local4 >= local11)
            goto INSN_182880C77
        endif
		local4 += local4

		if (local4 == local11)
            goto INSN_182880CA6
        endif
		local4 += 1

		INSN_182880C77:
		  = local4.

		INSN_182880CA6:
		scriptToRun += scriptToRun
		local4 += 312
		local4 += constant11

		INSN_182880CC3:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182880CF1:

		if (constant14 == 0)
            goto INSN_182880D85
        endif

		if (local4 >= local12)
            goto INSN_182880D39
        endif
		local4 += local4

		if (local4 == local12)
            goto INSN_182880D59
        endif
		local4 += 1

		INSN_182880D39:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182880D59:
		local4 += local4
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182880D85:
		 += constant18

		[instruction error - managed method being called is null]

		INSN_182880DAA:

		if ( == 0)
            goto INSN_182880F1C
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_182880BD7
        endif
		  = local13.

		if (keybindingString != 1)
            goto INSN_182880BD7
        endif

		if ( == 0)
            goto INSN_182880BD7
        endif

		if (local13 == 0)
            goto INSN_182880ECA
        endif

		if (local13 == 0)
            goto INSN_182880E99
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_182880E47
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_182880E7C
        endif
		local14 += 1

		INSN_182880E47:
		  = local14.
		ulong local16 = 0

		INSN_182880E7C:
		keybindingString += keybindingString
		local16 += 312
		local16 += constant17

		INSN_182880E99:
		local16 += 20
		local16 += local16

		INSN_182880ECA:

		if (local16 == 0)
            goto INSN_182880EF2
        endif
		ulong local18 = 0

		INSN_182880EF2:
		local18 += 312
		 += local18
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local19 = 0

		INSN_182880F1C:
		local4 += 1
		return local16

		INSN_182880F61:
		return local19



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	System.IAsyncResult BeginInvoke(System.String keybindingString, System.String scriptToRun, System.AsyncCallback callback, System.Object object)
		return callback



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	Engine.Console.GameEngineImplementation.IKeybinding EndInvoke(System.IAsyncResult result)


