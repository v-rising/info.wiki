Type: TriggerCallbackDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1808B7CAE
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1808B7A1E
        endif
		throw new System.ExecutionEngineException()

		INSN_1808B7A1E:

		if (local10 == 0)
            goto INSN_1808B7A45
        endif

		if ( != 3)
            goto INSN_1808B7C4D
        endif

		INSN_1808B7A45:

		if ( == 0)
            goto INSN_1808B7C64
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_1808B7C44
        endif
		  = local12.

		if (game != 1)
            goto INSN_1808B7C44
        endif

		if ( == 0)
            goto INSN_1808B7C44
        endif

		if (local12 == 0)
            goto INSN_1808B7B60
        endif

		if (local12 == 0)
            goto INSN_1808B7B4D
        endif
		ulong local13 = 0

		if (local13 >= self)
            goto INSN_1808B7AE7
        endif
		local13 += local13

		if (constant13 == )
            goto INSN_1808B7B31
        endif
		local13 += 1

		INSN_1808B7AE7:
		  = local13.

		INSN_1808B7B31:
		game += game
		 += 312
		 += 

		INSN_1808B7B4D:
		 += 20
		 += constant17

		INSN_1808B7B60:

		if (constant17 == 0)
            goto INSN_1808B7C03
        endif
		ulong local15 = 0

		if (local15 >= constant16)
            goto INSN_1808B7BA9
        endif
		local15 += local15
		local15 += 1

		INSN_1808B7BA9:
		self += self
		 += 312
		 += 

		INSN_1808B7C03:
		 += 312
		 += constant22
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1808B7C44:

		INSN_1808B7C4D:

		INSN_1808B7C64:
		local7 += 1

		INSN_1808B7CAE:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


