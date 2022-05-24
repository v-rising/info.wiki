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
            goto INSN_18077FD1F
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18077FC1E
        endif
		throw new System.ExecutionEngineException()

		INSN_18077FC1E:

		if (local9 == 0)
            goto INSN_18077FC4B
        endif

		if ( != 2)
            goto INSN_18077FC38
        endif

		INSN_18077FC38:

		INSN_18077FC4B:

		if ( == 0)
            goto INSN_18077FCE8
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_18077FC38
        endif
		  = local10.

		if (game != 1)
            goto INSN_18077FC38
        endif

		if ( == 0)
            goto INSN_18077FC38
        endif

		if (local10 == 0)
            goto INSN_18077FCAD
        endif

		if (local10 == 0)
            goto INSN_18077FCA6
        endif

		INSN_18077FCA6:

		INSN_18077FCAD:

		if (local10 == 0)
            goto INSN_18077FCD5
        endif

		INSN_18077FCD5:

		INSN_18077FCE8:
		local6 += 1

		INSN_18077FD1F:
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


