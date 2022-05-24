Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport_DataServer>()

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		    game.PlaySequenceOnPosition()

		    ProjectM.AggroConsumer component4 = game.GetComponent<ProjectM.AggroConsumer>()

		    System.Boolean boolean2 = game.TryGetSyncedEntity()

		    if (boolean2 != False)

		        Unity.Transforms.Translation component5 = .GetComponent<Unity.Transforms.Translation>()
		          = component5.

		        UnityEngine.Vector3 normalized = .normalized
		        System.Single single = normalized.z

		        [instruction error - managed method being called is null]
		          = single.
		          =  * .

		        [instruction error - managed method being called is null]
		          = single.

		        game.AddComponentData<ProjectM.Dash>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport_DataServer>()

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()
		    ulong local8 = 0

		    game.PlaySequenceOnPosition()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UndeadLeader_Teleport/Server
	System.Void .ctor()

		base..ctor()
		return


