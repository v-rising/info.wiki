Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer>()

		ProjectM.Buff component2 = game.GetComponent<ProjectM.Buff>()

		ProjectM.Follower component3 = game.GetComponent<ProjectM.Follower>()
		  = component3.
		System.Double lastOffsetUpdateTime = component3.LastOffsetUpdateTime
		  = component3.
		System.UInt16 _Identifier = component3.ModeModifiable._Identifier

		System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.Follower>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		ProjectM.Follower component3 = .GetComponent<ProjectM.Follower>()
		  = component3.

		Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		  = component4.

		[instruction error - managed method being called is null]

		Unity.Transforms.Translation component5 = .GetComponent<Unity.Transforms.Translation>()
		  = component5.
		  =  * .

		if (constant13 > constant13)
		    EntityCommandBufferSafe commandBuffer = game.CommandBuffer

		    Unity.Entities.Entity entity = ProjectM.KillUtility.Kill()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		ProjectM.Follower component3 = .GetComponent<ProjectM.Follower>()
		System.Single local8 = component.KillDistance
		  = component3.
		System.Double lastOffsetUpdateTime = component3.LastOffsetUpdateTime
		System.UInt16 _Identifier = component3.ModeModifiable._Identifier

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_FollowerStationaryBuff/Server
	System.Void .ctor()

		base..ctor()
		return


