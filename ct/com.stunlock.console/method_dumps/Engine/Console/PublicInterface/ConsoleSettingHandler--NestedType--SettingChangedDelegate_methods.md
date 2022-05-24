Type: SettingChangedDelegate


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
	System.Void Invoke(Engine.Console.Settings.ConsoleSetting setting, System.Object newValue)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_180D10381
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_180D0FF8E
        endif
		throw new System.ExecutionEngineException()

		INSN_180D0FF8E:

		if (local9 == 0)
            goto INSN_180D0FFBA
        endif

		if (local8 == 2)
            goto INSN_180D1034F
        endif

		INSN_180D0FFBA:

		if (local8 == 2)
            goto INSN_180D10179
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_180D1034F
        endif

		if ( == 0)
            goto INSN_180D1034F
        endif

		if (local10 == 0)
            goto INSN_180D100BF
        endif

		if (local10 == 0)
            goto INSN_180D10092
        endif

		if (local6 >= local11)
            goto INSN_180D10047
        endif
		local6 += local6

		if (local6 == local11)
            goto INSN_180D10076
        endif
		local6 += 1

		INSN_180D10047:
		  = local6.

		INSN_180D10076:
		newValue += newValue
		local6 += 312
		local6 += constant11

		INSN_180D10092:
		setting += setting
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D100BF:

		if (constant14 == 0)
            goto INSN_180D10154
        endif

		if (local6 >= local12)
            goto INSN_180D10109
        endif
		local6 += local6

		if (local6 == local12)
            goto INSN_180D10129
        endif
		local6 += 1

		INSN_180D10109:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D10129:
		local6 += local6
		 += 312
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D10154:
		 += constant17

		[instruction error - managed method being called is null]

		INSN_180D10179:

		if ( == 0)
            goto INSN_180D1034F
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_180D0FFA7
        endif
		  = local13.

		if (setting != 1)
            goto INSN_180D0FFA7
        endif

		if ( == 0)
            goto INSN_180D0FFA7
        endif

		if (local13 == 0)
            goto INSN_180D10299
        endif

		if (local13 == 0)
            goto INSN_180D10267
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_180D10217
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_180D1024B
        endif
		local14 += 1

		INSN_180D10217:
		  = local14.
		ulong local16 = 0

		INSN_180D1024B:
		setting += setting
		local16 += 312
		local16 += constant16

		INSN_180D10267:
		local16 += 20
		local16 += local16

		INSN_180D10299:

		if (local16 == 0)
            goto INSN_180D10327
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_180D102E9
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_180D1030B
        endif
		local18 += 1

		INSN_180D102E9:
		  = local16.
		ulong local20 = 0

		INSN_180D1030B:
		newValue += newValue
		local20 += 312
		local20 += constant16

		INSN_180D10327:
		local20 += 312
		local19 += local20
		  = local19.

		INSN_180D1034F:
		local6 += 1

		INSN_180D10381:
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
	System.IAsyncResult BeginInvoke(Engine.Console.Settings.ConsoleSetting setting, System.Object newValue, System.AsyncCallback callback, System.Object object)
		return callback



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleSettingHandler/SettingChangedDelegate
	System.Void EndInvoke(System.IAsyncResult result)


