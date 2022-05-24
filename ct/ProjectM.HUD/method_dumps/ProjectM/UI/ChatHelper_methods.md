Type: ChatHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ChatHelper
	static System.Void ToggleChat(Unity.Entities.World clientWorld, Unity.Entities.Entity whisperUser)

		Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Network.NetworkId>(whisperUser) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = clientWorld.EntityManager

		    ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(whisperUser) //(Entity entity)

		    ProjectM.UI.ChatHelper.ToggleChat(clientWorld, componentData) //(World clientWorld, NetworkId whisperUser)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ChatHelper
	static System.Void ToggleChat(Unity.Entities.World clientWorld)
		ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		ProjectM.UI.ChatHelper.ToggleChat(clientWorld, empty) //(World clientWorld, NetworkId whisperUser)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ChatHelper
	static System.Void ToggleChat(Unity.Entities.World clientWorld, ProjectM.Network.NetworkId whisperUser)

		Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.UI.ToggleChatEvent>()
		return
		throw new System.NullReferenceException()


