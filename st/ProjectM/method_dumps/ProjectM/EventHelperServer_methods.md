Type: EventHelperServer


	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelperServer
	static System.Void SendEventResponse(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, System.Boolean boolean, ProjectM.Network.ResponseEventType trueResponse, ProjectM.Network.ResponseEventType falseResponse)

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>(userEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.UInt64 platformId = componentData.PlatformId
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClientActionResponseEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelperServer
	static System.Void SendEventResponse(Unity.Entities.EntityManager entityManager, ProjectM.Network.User user, System.Boolean boolean, ProjectM.Network.ResponseEventType trueResponse, ProjectM.Network.ResponseEventType falseResponse)
		ProjectM.NetworkedEntity localCharacter = user.LocalCharacter
		System.UInt64 platformId = user.PlatformId
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = user.CharacterName.bytes.offset0032.byte0002
		  = user.

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClientActionResponseEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelperServer
	static System.Void SendEventResponse(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity, ProjectM.Network.ResponseEventType responseType)

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>(userEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.UInt64 platformId = componentData.PlatformId
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClientActionResponseEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelperServer
	static System.Void SendEventResponse(Unity.Entities.EntityManager entityManager, ProjectM.Network.User user, ProjectM.Network.ResponseEventType responseType)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClientActionResponseEvent>()
		return


