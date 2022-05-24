Type: OnNewLaunchParamsReceivedDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.Void Invoke(ProjectM.Auth.SteamPlatformSystem/CommandLineData launchParams)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_181B926B8
        endif
		System.Int64 local6 = 0xFFFF
		System.Delegate local7 = delegates[1]
		System.Delegate local8 = delegates[0]

		if (local7.method_info != local6)
            goto INSN_181B91F0E
        endif
		throw new System.ExecutionEngineException()

		INSN_181B91F0E:

		if (local9 == 0)
            goto INSN_181B9204B
        endif
		  = launchParams.

		if ( != 1)
            goto INSN_181B91FBA
        endif
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.

		INSN_181B91FBA:
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.

		INSN_181B9204B:

		if (local8 == 0)
            goto INSN_181B92686
        endif
		System.Int64 local22 = 0xFFFF

		if (local7.method_info == local22)
            goto INSN_181B925E9
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local8 != 1)
            goto INSN_181B925E9
        endif

		if ( == 0)
            goto INSN_181B925E9
        endif
		  = launchParams.

		if (constant15 == 0)
            goto INSN_181B92394
        endif

		if (constant15 == 0)
            goto INSN_181B92253
        endif
		System.Reflection.MethodInfo method_info = local7.method_info
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local26 = 0

		if (local26 >= local25)
            goto INSN_181B9216E
        endif
		local26 += local26

		if (local26 == local25)
            goto INSN_181B92234
        endif
		local26 += 1

		INSN_181B9216E:
		  = local26.

		INSN_181B92234:
		 += constant27
		method_info += constant21

		INSN_181B92253:
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = method_info.
		  = method_info.
		  = method_info.
		  = method_info.
		  = method_info.
		  = method_info.
		System.Reflection.MethodInfo method_info2 = local7.method_info
		method_info2 += method_info2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181B92394:

		if (constant30 == 0)
            goto INSN_181B92543
        endif
		System.Reflection.MethodInfo method_info3 = local7.method_info
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local29 = 0

		if (local29 >= local30)
            goto INSN_181B9246D
        endif
		local29 += local29

		if (local29 == local30)
            goto INSN_181B92524
        endif
		local29 += 1

		INSN_181B9246D:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181B92524:
		method_info3 += method_info3
		method_info3 += constant36

		INSN_181B92543:
		System.Reflection.MethodInfo method_info4 = local7.method_info
		  = launchParams.
		  = launchParams.
		  = method_info4.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.

		INSN_181B925E9:
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.
		  = method_info3.

		INSN_181B92686:
		local5 += 1

		INSN_181B926B8:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Auth.SteamPlatformSystem/CommandLineData launchParams, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.Void EndInvoke(System.IAsyncResult result)


