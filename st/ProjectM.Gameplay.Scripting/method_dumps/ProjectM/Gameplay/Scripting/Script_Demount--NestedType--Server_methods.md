Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Gameplay.Scripting.Script_Demount_DataServer component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnDamageTaken' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()

		ProjectM.Health component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()

		if (component3 == 0)

		    game.Destroy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		ProjectM.Gameplay.Scripting.Script_Demount_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()

		if (statChangeEvent.StatType == 0)
		    ulong local5 = 0
		    System.Single change = statChangeEvent.Change

		    if (local5 > change)
		        Unity.Entities.Entity source = statChangeEvent.Source
		        System.Int32 16 = 16

		        System.Boolean boolean = .HasFlag(16) //(StatChangeFlag flag)

		        if (boolean == False)

		            ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		            ProjectM.Health component3 = .GetComponent<ProjectM.Health>()

		            [instruction error - managed method being called is null]
		            ulong local17 = 0
		            ulong local18 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (component3 != 0)

		                ProjectM.SunDamageDebuff component4 = game.GetComponent<ProjectM.Health>()
		            endif
                    

		            if (local18 != 0)
                        goto INSN_181901C2D
                    endif

		            ProjectM.Gameplay.Scripting.Script_Demount/Server.TriggerDemount()

		            INSN_181901C2D:
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Demount_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()

		[instruction error - managed method being called is null]

		if (component != 0)

		    game.RemoveListener()
		    ulong local8 = 0
		endif
        

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	static System.Void TriggerDemount(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity& statschangeEntity)
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Gameplay.Scripting.Script_Demount_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Demount_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		if (boolean != False)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (boolean != False)

		        game.SetComponentImmediate<ProjectM.EntityOwner>()
		    endif
            

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (boolean != False)
                goto INSN_18190A9FC
            endif

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (boolean == False)
                goto INSN_18190A9E9
            endif

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (boolean == False)
                goto INSN_18190A9E9
            endif

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (boolean == False)
                goto INSN_18190A9E9
            endif

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (boolean == False)
                goto INSN_18190A9E9
            endif
		    ulong local10 = 0

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		    System.Single single = float3.z

		    if (boolean == False)
                goto INSN_18190A9E1
            endif

		    if (boolean == False)
                goto INSN_18190A9E1
            endif

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    INSN_18190A9E1:
		endif
        
		return

		INSN_18190A9FC:

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (boolean == False)
            goto INSN_18190A9E9
        endif

		game.SetComponentImmediate<Unity.Transforms.Rotation>()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Demount/Server
	System.Void .ctor()

		base..ctor()
		return


