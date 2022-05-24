Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Script_Interact_Inspect/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.SpellTarget>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.Buff>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.HasComponent<ProjectM.Network.LocalCharacter>(local2) //(Entity entity)

		        if (boolean3 != False)

		            System.Boolean boolean4 = game.TryGetComponent<ProjectM.Gameplay.Script_InspectTarget_Data>(local2, local2) //(Entity entity, T& component)

		            if (boolean4 != False)
		                Unity.Entities.EntityManager _EntityManager = game._EntityManager

		                ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()

		                System.String string = StunLocalization.Localization.Get()
		                System.Int32 6 = 6

		                ProjectM.ClientSystemChatUtils.AddLocalMessage(_EntityManager, string, 6) //(EntityManager entityManager, String message, ServerChatMessageType messageType)
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Script_Interact_Inspect/Client
	System.Void .ctor()

		base..ctor()
		return


