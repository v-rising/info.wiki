Type: ScheduledFunctionDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_181CE85CF
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_181CE84CE
        endif
		throw new System.ExecutionEngineException()

		INSN_181CE84CE:

		if (local9 == 0)
            goto INSN_181CE84FB
        endif

		if ( != 2)
            goto INSN_181CE84E8
        endif

		INSN_181CE84E8:

		INSN_181CE84FB:

		if ( == 0)
            goto INSN_181CE8598
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_181CE84E8
        endif
		  = local10.

		if (game != 1)
            goto INSN_181CE84E8
        endif

		if ( == 0)
            goto INSN_181CE84E8
        endif

		if (local10 == 0)
            goto INSN_181CE855D
        endif

		if (local10 == 0)
            goto INSN_181CE8556
        endif

		INSN_181CE8556:

		INSN_181CE855D:

		if (local10 == 0)
            goto INSN_181CE8585
        endif

		INSN_181CE8585:

		INSN_181CE8598:
		local6 += 1

		INSN_181CE85CF:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


