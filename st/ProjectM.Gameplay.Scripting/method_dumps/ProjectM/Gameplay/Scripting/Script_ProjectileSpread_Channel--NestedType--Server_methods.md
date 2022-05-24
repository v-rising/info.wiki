Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		if (boolean != False)

		    if ( == local3)

		        System.Boolean boolean2 = game.TryGetComponent<ProjectM.LifeTime>()

		        if (boolean2 == False)
                    goto INSN_181CE9D08
                endif
		    else
		    endif
            
		    System.Int32 -1 = 4294967295

		    if (local2 <= 0)
                goto INSN_181CE9DA0
            endif
		    ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		    ulong local8 = 0

		    scheduledFunctionDelegate..ctor(local8, {'SpawnProjectile' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    game.ScheduleFunction()
		    local3 += 1

		    INSN_181CE9DA0:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		if (boolean != False)

		    if (local2 < local2)

		        ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server.SpawnProjectile(game, self) //(ServerGameManager& game, SelfServer& self)
		        local2 += 1
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server
	static System.Void SpawnProjectile(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		    if (local2 != 0)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		        if (local2 != 0)

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()

		            if (local2 != 0)

		                System.Boolean boolean = game.TryGetAimDirectionPlane()

		                if (boolean == False)
		                else
		                endif
                        

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                System.Single single = ProjectM.Scripting.Game/Curves.Evaluate()
		                System.Single local15 = local2 * 0.5

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.math.mul()

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>(entity, local2) //(Entity entity, T component)

		                if (entity == 0)
                            goto INSN_181CE83EC
                        endif

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                INSN_181CE83EC:

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server
	System.Void .ctor()

		base..ctor()
		return


