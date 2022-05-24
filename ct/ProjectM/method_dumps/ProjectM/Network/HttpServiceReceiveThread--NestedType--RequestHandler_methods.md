Type: RequestHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.Void Invoke(System.Net.HttpListenerContext context)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_180CC8E5B
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_180CC8B0E
        endif
		throw new System.ExecutionEngineException()

		INSN_180CC8B0E:

		if (local8 == 0)
            goto INSN_180CC8B37
        endif

		if (this == 1)
            goto INSN_180CC8E2E
        endif

		INSN_180CC8B37:

		if (this == 1)
            goto INSN_180CC8C58
        endif

		if ( == local7)
            goto INSN_180CC8E2E
        endif

		if ( == 0)
            goto INSN_180CC8E2E
        endif

		if (local8 == 0)
            goto INSN_180CC8C16
        endif

		if (local8 == 0)
            goto INSN_180CC8BEC
        endif
		ulong local9 = 0

		if (local9 >= local10)
            goto INSN_180CC8BB7
        endif
		local9 += local9

		if (local9 == local10)
            goto INSN_180CC8BCC
        endif
		local9 += 1

		INSN_180CC8BB7:
		  = local9.

		INSN_180CC8BCC:
		local9 += local9
		local9 += 312
		local9 += constant11
		  = local9.

		INSN_180CC8BEC:
		context += context
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180CC8C16:

		if (constant13 == 0)
            goto INSN_180CC8C35
        endif

		INSN_180CC8C35:
		 += 312
		 += context
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180CC8C58:

		if ( == 0)
            goto INSN_180CC8E2E
        endif

		if ( == local7)
            goto INSN_180CC8B27
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (context != 1)
            goto INSN_180CC8B27
        endif

		if ( == 0)
            goto INSN_180CC8B27
        endif

		if (constant13 == 0)
            goto INSN_180CC8D79
        endif

		if (constant13 == 0)
            goto INSN_180CC8D47
        endif
		ulong local11 = 0

		if (local11 >= local12)
            goto INSN_180CC8CF7
        endif
		local11 += local11

		if (local11 == local12)
            goto INSN_180CC8D2B
        endif
		local11 += 1

		INSN_180CC8CF7:
		  = local11.
		System.Int64 local13 = 0xFFFF

		INSN_180CC8D2B:
		context += context
		local13 += 312
		local13 += constant11

		INSN_180CC8D47:
		local13 += 20
		local13 += local13
		System.Int64 local14 = 0xFFFF

		INSN_180CC8D79:

		if (local13 == 0)
            goto INSN_180CC8E07
        endif
		ulong local15 = 0

		if (local15 >= local16)
            goto INSN_180CC8DC9
        endif
		local15 += local15

		if (local15 == local16)
            goto INSN_180CC8DEB
        endif
		local15 += 1

		INSN_180CC8DC9:
		  = local13.
		System.Int64 local17 = 0xFFFF

		INSN_180CC8DEB:
		local14 += local14
		local17 += 312
		local17 += constant11

		INSN_180CC8E07:
		local17 += local17

		INSN_180CC8E2E:
		local5 += 1

		INSN_180CC8E5B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.IAsyncResult BeginInvoke(System.Net.HttpListenerContext context, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.Void EndInvoke(System.IAsyncResult result)


