Type: GenericEventDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1808B788B
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1808B776E
        endif
		throw new System.ExecutionEngineException()

		INSN_1808B776E:

		if (local10 == 0)
            goto INSN_1808B77A0
        endif

		if ( != 3)
            goto INSN_1808B7788
        endif

		INSN_1808B7788:

		INSN_1808B77A0:

		if ( == 0)
            goto INSN_1808B7851
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1808B7788
        endif
		  = local11.

		if (game != 1)
            goto INSN_1808B7788
        endif

		if (constant9 == 0)
            goto INSN_1808B780C
        endif

		if (constant9 == 0)
            goto INSN_1808B7805
        endif

		INSN_1808B7805:

		INSN_1808B780C:

		if (constant9 == 0)
            goto INSN_1808B7839
        endif

		INSN_1808B7839:

		INSN_1808B7851:
		local7 += 1

		INSN_1808B788B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


