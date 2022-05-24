Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals_DataClient component = .GetComponent<ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals_DataClient>()
		  = component.

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		ProjectM.LifeTime component3 = game.GetComponent<ProjectM.LifeTime>()

		Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = game.GetBuffer<ProjectM.HitColliderCast>()

		T item = game.Item
		  = .

		System.Boolean boolean = game.TryGetComponents<Unity.Transforms.Translation, Unity.Transforms.Rotation>()

		if (boolean != False)
		    ulong local12 = 0

		    game.PlaySequence()

		    if (boolean == False)

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		    else

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		    endif
            

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		    Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString643.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals_DataClient>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals/Client
	System.Void .ctor()

		base..ctor()
		return


