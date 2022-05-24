Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Gameplay.Scripting.Script_Wounded_DataShared component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnDamageTaken' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		ProjectM.Health component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		if (component3 != 0)

		    ProjectM.WoundedConstants component4 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		    if (component4 != 0)

		        ProjectM.HealthConstants component5 = .GetComponent<ProjectM.HealthConstants>()
		        ulong local15 = 0
		    endif
            
		endif
        

		game.Destroy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void AlterKnockbackResistance(ProjectM.Scripting.ServerGameManager game, ProjectM.Scripting.SelfServer self, ProjectM.Buff buff, ProjectM.Gameplay.Scripting.Script_Wounded_DataShared dataShared)
		ulong local4 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		if (local4 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		    if (local4 != 0)

		        System.Int32 int32 = .ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		          = int32.
		        dataShared.KnockbackModification = int32

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		        game.SetComponentImmediate<ProjectM.Buffable>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)

		    ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		    ProjectM.Gameplay.Scripting.Script_Wounded_DataShared component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		    ProjectM.Health component3 = .GetComponent<ProjectM.Health>()
		    ulong local9 = 0
		    ProjectM.ModifiableFloat maxHealth = component3.MaxHealth

		    if (local9 > statChangeEvent.Change)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		        if (component3 == 0)
                    goto INSN_183787D45
                endif

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (component3 != 0)

		            ProjectM.Gameplay.Scripting.Script_Wounded/Server.TriggerWounded()
		        endif
                
		        System.Single change = statChangeEvent.Change

		        if (change <= local9)
                    goto INSN_183787D45
                endif

		        if (constant28 == 0)
                    goto INSN_183787D45
                endif

		        [instruction error - managed method being called is null]

		        ProjectM.Gameplay.Scripting.Script_Wounded/Server.RemoveKnockbackModification()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		        INSN_183787D45:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Wounded_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		[instruction error - managed method being called is null]

		if (component2 != 0)

		    game.RemoveListener()
		    ulong local9 = 0
		endif
        

		ProjectM.Gameplay.Scripting.Script_Wounded/Server.RemoveKnockbackModification()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void RemoveKnockbackModification(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer self, ProjectM.Gameplay.Scripting.Script_Wounded_DataShared& dataShared, ProjectM.Buff buff)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)

		    game.SetComponentImmediate<ProjectM.Buffable>()

		    if (local4 != 0)

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableInt>()

		        game.SetComponentImmediate<ProjectM.Buffable>()
		        ulong local12 = 0
		        dataShared.KnockbackModification = local12
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	static System.Void TriggerWounded(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity& statschangeEntity)

		ProjectM.Gameplay.Scripting.Script_Wounded_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		if (component == 0)

		    ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		    System.Boolean boolean = game.TryGetComponent<ProjectM.WoundedConstants>()

		    if (boolean != False)
		        ulong local9 = 0
		        ulong local11 = 0

		        .SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		        if (local9 != 0)

		            .SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		            if (local9 != 0)

		                System.Int32 int32 = .ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		                  = int32.

		                .SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		                .SetComponentImmediate<ProjectM.Buffable>()
		            endif
                    

		            game.PlaySequenceOnTarget()

		            ProjectM.Health component3 = game.GetComponent<ProjectM.Health>()
		            ulong local16 = 0

		            Unity.Transforms.Translation component4 = game.GetComponent<ProjectM.Health>()

		            if (component4 == 0)
                        goto INSN_18378EC6B
                    endif

		            Unity.Transforms.Translation component5 = game.GetComponent<Unity.Transforms.Translation>()
		              = component5.

		            INSN_18378EC6B:

		            ProjectM.EntityOwner component6 = game.GetComponent<Unity.Transforms.Translation>()

		            if (component6 == 0)
                        goto INSN_18378ECD3
                    endif

		            ProjectM.EntityOwner component7 = game.GetComponent<ProjectM.EntityOwner>()

		            Unity.Transforms.Translation component8 = game.GetComponent<ProjectM.EntityOwner>()

		            if (component8 == 0)
                        goto INSN_18378ECD3
                    endif

		            Unity.Transforms.Translation component9 = game.GetComponent<Unity.Transforms.Translation>()
		              = component9.

		            INSN_18378ECD3:

		            if (component9 == 0)
                        goto INSN_18378EE2A
                    endif

		            if (component9 == 0)
                        goto INSN_18378EE22
                    endif

		            if (component9 == 0)
                        goto INSN_18378EE19
                    endif

		            Unity.Transforms.Translation component10 = game.GetComponent<Unity.Transforms.Translation>()
		              = component10.
		            ulong local26 = 0

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		            System.Single single = float3.z

		            if (component9 == 0)
                        goto INSN_18378EE19
                    endif

		            if (component9 == 0)
                        goto INSN_18378EE19
                    endif

		            game.CreateKnockback()

		            INSN_18378EE19:

		            INSN_18378EE22:

		            INSN_18378EE2A:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Server
	System.Void .ctor()

		base..ctor()
		return


