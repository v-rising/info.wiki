Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer>()

		if (component != 0)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		    if (boolean == False)
                goto INSN_180D4AA02
            endif
		endif
        
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local11 = 0

		statChangeCallbackDelegate..ctor(local11, {'StatChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer>()

		INSN_180D4AA02:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold/Server
	static System.Void StatChange(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0
		ulong local4 = 0

		game.SetComponentImmediate<ProjectM.VampireDownedBuff>()

		if (local3 != 0)

		    game.SetComponentImmediate<ProjectM.VampireDownedBuff>()

		    if (local3 != 0)
		        System.Int32 16 = 16

		        System.Boolean boolean = game.HasFlag(16) //(StatChangeFlag flag)

		        if (boolean != False)

		            if (local3 != 0)
                        goto INSN_180D4B290
                    endif
		        endif
                

		        if (statChangeEvent.StatType != local4)
                    goto INSN_180D4B290
                endif

		        [instruction error - managed method being called is null]
		        System.Single change = statChangeEvent.Change
		        ulong local10 = 0

		        if (local10 <= change)
                    goto INSN_180D4B232
                endif

		        if ( != local4)
                    goto INSN_180D4B232
                endif

		        if (local3 == 0)
                    goto INSN_180D4B197
                endif

		        game.SetComponentImmediate<ProjectM.VampireDownedBuff>()

		        if (local3 == 0)
                    goto INSN_180D4B197
                endif

		        System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean2 != False)
                    goto INSN_180D4B232
                endif

		        INSN_180D4B197:

		        System.Boolean boolean3 = game.TryInstantiateBuffEntityImmediate()

		        if (boolean3 == False)
                    goto INSN_180D4B276
                endif

		        game.SetComponentImmediate<ProjectM.VampireDownedBuff>()

		        if (boolean3 == False)
                    goto INSN_180D4B200
                endif

		        game.SetComponentImmediate<ProjectM.VampireDownedBuff>()

		        INSN_180D4B200:

		        [instruction error - managed method being called is null]

		        if (boolean3 != False)
                    goto INSN_180D4B232
                endif

		        game.PlaySequenceOnTarget()

		        INSN_180D4B232:

		        if (change <= local10)
                    goto INSN_180D4B245
                endif

		        INSN_180D4B245:

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer>()

		        INSN_180D4B276:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold/Server
	System.Void .ctor()

		base..ctor()
		return


