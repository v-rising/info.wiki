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
            goto INSN_1840BE011
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1840BDC6E
        endif
		throw new System.ExecutionEngineException()

		INSN_1840BDC6E:

		if (local9 == 0)
            goto INSN_1840BDC9A
        endif

		if (local8 == 2)
            goto INSN_1840BDFCC
        endif

		INSN_1840BDC9A:

		if (local8 == 2)
            goto INSN_1840BDE5A
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_1840BDFCC
        endif

		if ( == 0)
            goto INSN_1840BDFCC
        endif

		if (local10 == 0)
            goto INSN_1840BDDA1
        endif

		if (local10 == 0)
            goto INSN_1840BDD73
        endif

		if (local4 >= local11)
            goto INSN_1840BDD27
        endif
		local4 += local4

		if (local4 == local11)
            goto INSN_1840BDD56
        endif
		local4 += 1

		INSN_1840BDD27:
		  = local4.

		INSN_1840BDD56:
		scriptToRun += scriptToRun
		local4 += 312
		local4 += constant11

		INSN_1840BDD73:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1840BDDA1:

		if (constant14 == 0)
            goto INSN_1840BDE35
        endif

		if (local4 >= local12)
            goto INSN_1840BDDE9
        endif
		local4 += local4

		if (local4 == local12)
            goto INSN_1840BDE09
        endif
		local4 += 1

		INSN_1840BDDE9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1840BDE09:
		local4 += local4
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1840BDE35:
		 += constant18

		[instruction error - managed method being called is null]

		INSN_1840BDE5A:

		if ( == 0)
            goto INSN_1840BDFCC
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_1840BDC87
        endif
		  = local13.

		if (keybindingString != 1)
            goto INSN_1840BDC87
        endif

		if ( == 0)
            goto INSN_1840BDC87
        endif

		if (local13 == 0)
            goto INSN_1840BDF7A
        endif

		if (local13 == 0)
            goto INSN_1840BDF49
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_1840BDEF7
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_1840BDF2C
        endif
		local14 += 1

		INSN_1840BDEF7:
		  = local14.
		ulong local16 = 0

		INSN_1840BDF2C:
		keybindingString += keybindingString
		local16 += 312
		local16 += constant17

		INSN_1840BDF49:
		local16 += 20
		local16 += local16

		INSN_1840BDF7A:

		if (local16 == 0)
            goto INSN_1840BDFA2
        endif
		ulong local18 = 0

		INSN_1840BDFA2:
		local18 += 312
		 += local18
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local19 = 0

		INSN_1840BDFCC:
		local4 += 1
		return local16

		INSN_1840BE011:
		return local19



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	System.IAsyncResult BeginInvoke(System.String keybindingString, System.String scriptToRun, System.AsyncCallback callback, System.Object object)
		return callback



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.CreateKeybindingDelegate
	Engine.Console.GameEngineImplementation.IKeybinding EndInvoke(System.IAsyncResult result)


