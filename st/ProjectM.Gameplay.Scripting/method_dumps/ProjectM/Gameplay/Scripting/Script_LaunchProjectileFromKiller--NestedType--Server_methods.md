Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileFromKiller/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate onDeathDelegate = new ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate()
		ulong local5 = 0

		onDeathDelegate..ctor(local5, {'OnTargetDeath' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddOnDeathListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileFromKiller/Server
	static System.Void OnTargetDeath(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Dead component = .GetComponent<ProjectM.Dead>()

		ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer component2 = .GetComponent<ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer>()
		  = component2.

		Unity.Transforms.Translation component3 = game.GetComponent<ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer>()

		if (component3 != 0)

		    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (entity != 0)

		        game.SetComponentImmediate<ProjectM.EntityOwner>()
		    endif
            

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (entity == 0)
                goto INSN_181902CE2
            endif

		    game.SetComponentImmediate<ProjectM.EntityOwner>()

		    if (entity == 0)
                goto INSN_181902CE2
            endif

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (entity == 0)
                goto INSN_181902CE2
            endif

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		    System.Single single = float3.z

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (float3 == 0)
                goto INSN_181902CDA
            endif

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotationSafe()

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    INSN_181902CDA:

		    INSN_181902CE2:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileFromKiller/Server
	System.Void .ctor()

		base..ctor()
		return


