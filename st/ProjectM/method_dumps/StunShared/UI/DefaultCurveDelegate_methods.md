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
            goto INSN_1849C2351
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1849C20EE
        endif
		throw new System.ExecutionEngineException()

		INSN_1849C20EE:

		if (local12 == 0)
            goto INSN_1849C211E
        endif

		if ( != 4)
            goto INSN_1849C2306
        endif
		b = c
		t = b

		INSN_1849C211E:

		if (local11 == 0)
            goto INSN_1849C2306
        endif

		if (local10.method_info == local9)
            goto INSN_1849C2306
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_1849C2306
        endif

		if ( == 0)
            goto INSN_1849C2306
        endif

		if (constant8 == 0)
            goto INSN_1849C2229
        endif

		if (constant8 == 0)
            goto INSN_1849C2216
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_1849C21B7
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_1849C21FA
        endif
		local14 += 1

		INSN_1849C21B7:
		  = local14.
		System.Int64 local17 = 0xFFFF

		INSN_1849C21FA:
		 += constant15
		local17 += 312
		local17 += constant13

		INSN_1849C2216:
		local17 += 20
		local17 += local17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1849C2229:

		if (constant16 == 0)
            goto INSN_1849C22CB
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1849C2279
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1849C22AE
        endif
		local18 += 1

		INSN_1849C2279:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local20 = 0xFFFF

		INSN_1849C22AE:
		local20 += 312
		local20 += constant18

		INSN_1849C22CB:

		INSN_1849C2306:
		local8 += 1

		INSN_1849C2351:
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


