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
            goto INSN_181BC068B
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_181BC033E
        endif
		throw new System.ExecutionEngineException()

		INSN_181BC033E:

		if (local8 == 0)
            goto INSN_181BC0367
        endif

		if (this == 1)
            goto INSN_181BC065E
        endif

		INSN_181BC0367:

		if (this == 1)
            goto INSN_181BC0488
        endif

		if ( == local7)
            goto INSN_181BC065E
        endif

		if ( == 0)
            goto INSN_181BC065E
        endif

		if (local8 == 0)
            goto INSN_181BC0446
        endif

		if (local8 == 0)
            goto INSN_181BC041C
        endif
		ulong local9 = 0

		if (local9 >= local10)
            goto INSN_181BC03E7
        endif
		local9 += local9

		if (local9 == local10)
            goto INSN_181BC03FC
        endif
		local9 += 1

		INSN_181BC03E7:
		  = local9.

		INSN_181BC03FC:
		local9 += local9
		local9 += 312
		local9 += constant11
		  = local9.

		INSN_181BC041C:
		context += context
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181BC0446:

		if (constant13 == 0)
            goto INSN_181BC0465
        endif

		INSN_181BC0465:
		 += 312
		 += context
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181BC0488:

		if ( == 0)
            goto INSN_181BC065E
        endif

		if ( == local7)
            goto INSN_181BC0357
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (context != 1)
            goto INSN_181BC0357
        endif

		if ( == 0)
            goto INSN_181BC0357
        endif

		if (constant13 == 0)
            goto INSN_181BC05A9
        endif

		if (constant13 == 0)
            goto INSN_181BC0577
        endif
		ulong local11 = 0

		if (local11 >= local12)
            goto INSN_181BC0527
        endif
		local11 += local11

		if (local11 == local12)
            goto INSN_181BC055B
        endif
		local11 += 1

		INSN_181BC0527:
		  = local11.
		System.Int64 local13 = 0xFFFF

		INSN_181BC055B:
		context += context
		local13 += 312
		local13 += constant11

		INSN_181BC0577:
		local13 += 20
		local13 += local13
		System.Int64 local14 = 0xFFFF

		INSN_181BC05A9:

		if (local13 == 0)
            goto INSN_181BC0637
        endif
		ulong local15 = 0

		if (local15 >= local16)
            goto INSN_181BC05F9
        endif
		local15 += local15

		if (local15 == local16)
            goto INSN_181BC061B
        endif
		local15 += 1

		INSN_181BC05F9:
		  = local13.
		System.Int64 local17 = 0xFFFF

		INSN_181BC061B:
		local14 += local14
		local17 += 312
		local17 += constant11

		INSN_181BC0637:
		local17 += local17

		INSN_181BC065E:
		local5 += 1

		INSN_181BC068B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.IAsyncResult BeginInvoke(System.Net.HttpListenerContext context, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpServiceReceiveThread/RequestHandler
	System.Void EndInvoke(System.IAsyncResult result)


