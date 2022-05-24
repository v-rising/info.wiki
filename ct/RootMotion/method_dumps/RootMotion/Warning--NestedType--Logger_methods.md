Type: Logger


	Generated Pseudocode:

	Declaring Type: RootMotion.Warning/Logger
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: RootMotion.Warning/Logger
	System.Void Invoke(System.String message)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_1810FA933
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_1810FA55E
        endif
		throw new System.ExecutionEngineException()

		INSN_1810FA55E:

		if (local8 == 0)
            goto INSN_1810FA587
        endif

		if (local7 == 1)
            goto INSN_1810FA906
        endif

		INSN_1810FA587:

		if (local7 == 1)
            goto INSN_1810FA722
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_1810FA906
        endif

		if ( == 0)
            goto INSN_1810FA906
        endif

		if (local9 == 0)
            goto INSN_1810FA666
        endif

		if (local9 == 0)
            goto INSN_1810FA63C
        endif

		if (local5 >= local10)
            goto INSN_1810FA607
        endif
		local5 += local5

		if (local5 == local10)
            goto INSN_1810FA61C
        endif
		local5 += 1

		INSN_1810FA607:
		  = local5.

		INSN_1810FA61C:
		local5 += local5
		local5 += 312
		local5 += constant11
		  = local5.

		INSN_1810FA63C:
		 += constant14
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1810FA666:

		if (constant13 == 0)
            goto INSN_1810FA6FF
        endif

		if (local5 >= local11)
            goto INSN_1810FA6B9
        endif
		local5 += local5

		if (local5 == local11)
            goto INSN_1810FA6D6
        endif
		local5 += 1

		INSN_1810FA6B9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1810FA6D6:
		 += 312
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1810FA6FF:
		 += 312
		 += message
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1810FA722:

		if ( == 0)
            goto INSN_1810FA906
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_1810FA577
        endif
		  = local12.

		if (message != 1)
            goto INSN_1810FA577
        endif

		if ( == 0)
            goto INSN_1810FA577
        endif

		if (local12 == 0)
            goto INSN_1810FA843
        endif

		if (local12 == 0)
            goto INSN_1810FA814
        endif
		ulong local13 = 0

		if (local13 >= local14)
            goto INSN_1810FA7C7
        endif
		local13 += local13

		if (local13 == local14)
            goto INSN_1810FA7F8
        endif
		local13 += 1

		INSN_1810FA7C7:
		  = local13.
		ulong local15 = 0

		INSN_1810FA7F8:
		message += message
		local15 += 312
		local15 += constant16

		INSN_1810FA814:
		local15 += 20
		local15 += local15
		ulong local16 = 0

		INSN_1810FA843:

		if (local15 == 0)
            goto INSN_1810FA8E2
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_1810FA899
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_1810FA8B8
        endif
		local17 += 1

		INSN_1810FA899:
		  = local15.
		ulong local19 = 0

		INSN_1810FA8B8:
		local16 += local16
		local19 += 312
		local19 += constant16
		  = local19.
		ulong local20 = 0

		INSN_1810FA8E2:
		local20 += local20

		INSN_1810FA906:
		local5 += 1

		INSN_1810FA933:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Warning/Logger
	System.IAsyncResult BeginInvoke(System.String message, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.Warning/Logger
	System.Void EndInvoke(System.IAsyncResult result)


