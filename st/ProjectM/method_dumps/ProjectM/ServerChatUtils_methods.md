Type: ServerChatUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerChatUtils
	static System.Void SendSystemMessageToAllClients(Unity.Entities.EntityManager entityManager, System.String messageText)

		Unity.Entities.Entity entity = .CreateEntity()

		..ctor(messageText) //(String source)

		System.Boolean boolean = .AddComponentData<ProjectM.ServerSystemChatMessage>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerChatUtils
	static System.Void SendSystemMessageToAllClients(Unity.Entities.EntityCommandBuffer commandBuffer, System.String messageText)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		..ctor(messageText) //(String source)

		commandBuffer.AddComponent<ProjectM.ServerSystemChatMessage>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerChatUtils
	static System.Void SendSystemMessageToClient(Unity.Entities.EntityManager entityManager, ProjectM.Network.User user, System.String messageText)

		Unity.Entities.Entity entity = .CreateEntity()
		ProjectM.NetworkedEntity localCharacter = user.LocalCharacter
		System.UInt64 platformId = user.PlatformId
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		..ctor(messageText) //(String source)

		System.Boolean boolean = .AddComponentData<ProjectM.ServerSystemChatMessage>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerChatUtils
	static System.Void SendSystemMessageToClient(Unity.Entities.EntityCommandBuffer commandBuffer, ProjectM.Network.User user, System.String messageText)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()
		ProjectM.NetworkedEntity localCharacter = user.LocalCharacter
		System.UInt64 platformId = user.PlatformId
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		..ctor(messageText) //(String source)

		commandBuffer.AddComponent<ProjectM.ServerSystemChatMessage>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerChatUtils
	static System.Void SendChatMessage(EntityCommandBufferSafe commandBuffer, ProjectM.Network.User& toUser, Unity.Collections.FixedString512& messageText, ProjectM.Network.NetworkId& fromUser, ProjectM.Network.ServerChatMessageType messageType, System.Int64 timeUTC)
		ulong local6 = 0
		  = messageText.

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ChatMessageServerEvent>()
		return


