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
            goto INSN_181C13518
        endif
		System.Int64 local6 = 0xFFFF
		System.Delegate local7 = delegates[1]
		System.Delegate local8 = delegates[0]

		if (local7.method_info != local6)
            goto INSN_181C12D6E
        endif
		throw new System.ExecutionEngineException()

		INSN_181C12D6E:

		if (local9 == 0)
            goto INSN_181C12EAB
        endif
		  = launchParams.

		if ( != 1)
            goto INSN_181C12E1A
        endif
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.

		INSN_181C12E1A:
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.
		  = launchParams.

		INSN_181C12EAB:

		if (local8 == 0)
            goto INSN_181C134E6
        endif
		System.Int64 local22 = 0xFFFF

		if (local7.method_info == local22)
            goto INSN_181C13449
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local8 != 1)
            goto INSN_181C13449
        endif

		if ( == 0)
            goto INSN_181C13449
        endif
		  = launchParams.

		if (constant15 == 0)
            goto INSN_181C131F4
        endif

		if (constant15 == 0)
            goto INSN_181C130B3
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
            goto INSN_181C12FCE
        endif
		local26 += local26

		if (local26 == local25)
            goto INSN_181C13094
        endif
		local26 += 1

		INSN_181C12FCE:
		  = local26.

		INSN_181C13094:
		 += constant27
		method_info += constant21

		INSN_181C130B3:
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

		INSN_181C131F4:

		if (constant30 == 0)
            goto INSN_181C133A3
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
            goto INSN_181C132CD
        endif
		local29 += local29

		if (local29 == local30)
            goto INSN_181C13384
        endif
		local29 += 1

		INSN_181C132CD:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181C13384:
		method_info3 += method_info3
		method_info3 += constant36

		INSN_181C133A3:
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

		INSN_181C13449:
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

		INSN_181C134E6:
		local5 += 1

		INSN_181C13518:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Auth.SteamPlatformSystem/CommandLineData launchParams, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate
	System.Void EndInvoke(System.IAsyncResult result)


