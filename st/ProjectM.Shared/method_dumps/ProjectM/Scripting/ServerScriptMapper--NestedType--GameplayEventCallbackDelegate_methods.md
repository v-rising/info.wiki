Type: GameplayEventCallbackDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1804C18E1
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1804C16AE
        endif
		throw new System.ExecutionEngineException()

		INSN_1804C16AE:

		if (local10 == 0)
            goto INSN_1804C16E0
        endif

		if ( != 3)
            goto INSN_1804C16C8
        endif

		INSN_1804C16C8:

		INSN_1804C16E0:

		if ( == 0)
            goto INSN_1804C18A5
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1804C16C8
        endif
		  = local11.

		if (game != 1)
            goto INSN_1804C16C8
        endif

		if ( == 0)
            goto INSN_1804C16C8
        endif

		if (local11 == 0)
            goto INSN_1804C17E2
        endif

		if (local11 == 0)
            goto INSN_1804C17CF
        endif
		ulong local12 = 0

		if (local12 >= self)
            goto INSN_1804C1777
        endif
		local12 += local12

		if (constant12 == )
            goto INSN_1804C17B3
        endif
		local12 += 1

		INSN_1804C1777:
		  = local12.

		INSN_1804C17B3:
		game += game
		 += 312
		 += 

		INSN_1804C17CF:
		 += 20
		 += constant14

		INSN_1804C17E2:

		if (constant14 == 0)
            goto INSN_1804C1872
        endif
		ulong local13 = 0

		if (local13 >= constant13)
            goto INSN_1804C1829
        endif
		local13 += local13

		if (constant16 == constant14)
            goto INSN_1804C1856
        endif
		local13 += 1

		INSN_1804C1829:

		INSN_1804C1856:
		self += self
		 += 312
		 += 

		INSN_1804C1872:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1804C18A5:
		local7 += 1

		INSN_1804C18E1:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent, System.AsyncCallback callback, System.Object object)

		if (constant1 == 0)
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent, System.IAsyncResult result)
		return


