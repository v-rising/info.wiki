Type: DefaultCurveDelegate


	Generated Pseudocode:

	Declaring Type: StunShared.UI.DefaultCurveDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: StunShared.UI.DefaultCurveDelegate
	System.Double Invoke(System.Double t, System.Double b, System.Double c, System.Double d)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_182422791
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_18242252E
        endif
		throw new System.ExecutionEngineException()

		INSN_18242252E:

		if (local12 == 0)
            goto INSN_18242255E
        endif

		if ( != 4)
            goto INSN_182422746
        endif
		b = c
		t = b

		INSN_18242255E:

		if (local11 == 0)
            goto INSN_182422746
        endif

		if (local10.method_info == local9)
            goto INSN_182422746
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_182422746
        endif

		if ( == 0)
            goto INSN_182422746
        endif

		if (constant8 == 0)
            goto INSN_182422669
        endif

		if (constant8 == 0)
            goto INSN_182422656
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_1824225F7
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_18242263A
        endif
		local14 += 1

		INSN_1824225F7:
		  = local14.
		System.Int64 local17 = 0xFFFF

		INSN_18242263A:
		 += constant15
		local17 += 312
		local17 += constant13

		INSN_182422656:
		local17 += 20
		local17 += local17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182422669:

		if (constant16 == 0)
            goto INSN_18242270B
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1824226B9
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1824226EE
        endif
		local18 += 1

		INSN_1824226B9:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local20 = 0xFFFF

		INSN_1824226EE:
		local20 += 312
		local20 += constant18

		INSN_18242270B:

		INSN_182422746:
		local8 += 1

		INSN_182422791:
		ulong local22 = 0
		return local22



	Generated Pseudocode:

	Declaring Type: StunShared.UI.DefaultCurveDelegate
	System.IAsyncResult BeginInvoke(System.Double t, System.Double b, System.Double c, System.Double d, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: StunShared.UI.DefaultCurveDelegate
	System.Double EndInvoke(System.IAsyncResult result)
		return 
		throw new System.NullReferenceException()


