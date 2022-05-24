Type: OnQueryLeaderboardDefinitionsCompleteCallback


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void Invoke(Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfo data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_180D2E68B
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_180D2E3AE
        endif
		throw new System.ExecutionEngineException()

		INSN_180D2E3AE:

		if (local8 == 0)
            goto INSN_180D2E3D7
        endif

		if (this == 1)
            goto INSN_180D2E65E
        endif

		INSN_180D2E3D7:

		if (this == 1)
            goto INSN_180D2E492
        endif

		if ( == local7)
            goto INSN_180D2E65E
        endif

		if ( == 0)
            goto INSN_180D2E65E
        endif

		if (local8 == 0)
            goto INSN_180D2E44C
        endif

		if (local8 == 0)
            goto INSN_180D2E421
        endif

		INSN_180D2E421:
		this += this
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D2E44C:

		if (constant11 == 0)
            goto INSN_180D2E46F
        endif

		INSN_180D2E46F:
		 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D2E492:

		if ( == 0)
            goto INSN_180D2E65E
        endif

		if ( == local7)
            goto INSN_180D2E3C7
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_180D2E3C7
        endif

		if ( == 0)
            goto INSN_180D2E3C7
        endif

		if (constant11 == 0)
            goto INSN_180D2E5A9
        endif

		if (constant11 == 0)
            goto INSN_180D2E577
        endif
		ulong local9 = 0

		if (local9 >= constant13)
            goto INSN_180D2E527
        endif
		local9 += local9

		if ( == null)
            goto INSN_180D2E55B
        endif
		local9 += 1

		INSN_180D2E527:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_180D2E55B:
		data += data
		local10 += 312
		local10 += 

		INSN_180D2E577:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_180D2E5A9:

		if (local10 == 0)
            goto INSN_180D2E637
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_180D2E5F9
        endif
		local12 += local12
		local12 += 1

		INSN_180D2E5F9:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_180D2E637:
		local13 += local13

		INSN_180D2E65E:
		local5 += 1

		INSN_180D2E68B:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfo data, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void EndInvoke(System.IAsyncResult result)


