Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_Harvest/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Unholy_Harvest_DataServer,ProjectM.Buff> components = .GetComponents<ProjectM.Gameplay.Scripting.Script_Unholy_Harvest_DataServer, ProjectM.Buff>()
		T2 item2 = components.Item2
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		ulong local6 = 0

		triggerCallbackDelegate..ctor(local6, {'OnTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local7 = 0

		ProjectM.Scripting.TriggerId triggerId = ProjectM.Scripting.Game/Physics.CreateSphereTrigger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_Harvest/Server
	static System.Void OnTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		ulong local3 = 0

		ProjectM.SpellTarget component = .GetComponent<ProjectM.SpellTarget>()

		System.Boolean boolean = .TryGetComponent<ProjectM.PrefabGUID>()
		System.Int32 m_Length = hits.m_Length

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    game.SetComponentImmediate<ProjectM.SpellTarget>()

		    if (m_Length != 0)

		        [instruction error - managed method being called is null]

		        if (m_Length != 0)

		            System.Boolean boolean2 = game.HasBuff()

		            if (boolean2 == False)
                        goto INSN_18378973E
                    endif
		        endif
                
		        local3 += 1
		         += 20

		        INSN_18378973E:

		        Unity.Entities.Entity owner = game.GetOwner()

		        Unity.Entities.Entity owner2 = game.GetOwner()
		        ulong local15 = 0

		        System.Boolean boolean3 = game.TryInstantiateBuffEntityImmediate()

		        if (boolean3 == False)
                    goto INSN_1837897DC
                endif

		        ProjectM.SpellTarget component2 = game.GetComponent<ProjectM.SpellTarget>()

		        game.SetComponentImmediate<ProjectM.SpellTarget>()

		        game.Destroy()

		        INSN_1837897DC:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_Harvest/Server
	System.Void .ctor()

		base..ctor()
		return


