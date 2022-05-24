Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>()

		ProjectM.Buff component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>()

		if (component2 == 0)
		else

		    ProjectM.Buff component3 = .GetComponent<ProjectM.Buff>()
		endif
        
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local10 = 0

		statChangeCallbackDelegate..ctor(local10, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    ulong local3 = 0

		    if (local3 > statChangeEvent.Change)

		        ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>()

		        if (component != 0)
		            Unity.Entities.Entity entity = statChangeEvent.Entity

		            ProjectM.EntityCategory component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>(entity) //(Entity entity)

		            if (component2 == 0)
                        goto INSN_18344A60A
                    endif
		            Unity.Entities.Entity entity2 = statChangeEvent.Entity

		            ProjectM.EntityCategory component3 = game.GetComponent<ProjectM.EntityCategory>(entity2) //(Entity entity)

		            if (component3 != )
                        goto INSN_18344A60A
                    endif
		        endif
                

		        if (constant19 == 0)
                    goto INSN_18344A52D
                endif
		        Unity.Entities.Entity entity3 = statChangeEvent.Entity

		        ProjectM.EntityCategory component4 = game.GetComponent<ProjectM.EntityCategory>(entity3) //(Entity entity)

		        if (component4 == 0)
                    goto INSN_18344A602
                endif
		        Unity.Entities.Entity entity4 = statChangeEvent.Entity

		        ProjectM.EntityCategory component5 = game.GetComponent<ProjectM.EntityCategory>(entity4) //(Entity entity)

		        if (component5 != constant19)
                    goto INSN_18344A602
                endif

		        INSN_18344A52D:

		        ProjectM.EntityOwner component6 = game.GetComponent<ProjectM.EntityCategory>()

		        if (component6 == 0)
                    goto INSN_18344A562
                endif

		        ProjectM.EntityOwner component7 = game.GetComponent<ProjectM.EntityOwner>()

		        INSN_18344A562:

		        Unity.Transforms.Translation component8 = .GetComponent<Unity.Transforms.Translation>()
		          = component8.

		        Unity.Transforms.Rotation component9 = .GetComponent<Unity.Transforms.Rotation>()

		        game.CreateGameplayEvent()

		        INSN_18344A602:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt/Server
	System.Void .ctor()

		base..ctor()
		return


