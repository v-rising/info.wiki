Type: ClientSystemChatUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.Void AddLocalSystemMessage(EntityCommandBufferSafe commandBuffer, System.String message)
		ulong local3 = 0

		System.DateTimeOffset utcNow = System.DateTimeOffset.UtcNow

		System.Int64 int64 = .ToUnixTimeSeconds()

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local12 = 0

		..ctor(message) //(String source)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		.AddComponent<ProjectM.Network.ReceiveNetworkEventTag>(entity) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.Void AddLocalSystemMessage(Unity.Entities.EntityManager entityManager, System.String message)
		ulong local2 = 0

		System.DateTimeOffset utcNow = System.DateTimeOffset.UtcNow

		System.Int64 int64 = .ToUnixTimeSeconds()

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local11 = 0

		..ctor(message) //(String source)

		System.Boolean boolean = .AddComponentData<ProjectM.Network.ChatMessageServerEvent>()

		System.Boolean boolean2 = .AddComponent<ProjectM.Network.ReceiveNetworkEventTag>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.Void AddLocalMessage(EntityCommandBufferSafe commandBuffer, System.String message, ProjectM.Network.ServerChatMessageType messageType)
		System.Int32 local3 = messageType.value__
		ulong local4 = 0

		System.DateTimeOffset utcNow = System.DateTimeOffset.UtcNow

		System.Int64 int64 = .ToUnixTimeSeconds()

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()
		ulong local12 = 0

		..ctor(message) //(String source)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		commandBuffer.AddComponent<ProjectM.Network.ReceiveNetworkEventTag>(entity) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.Void AddLocalMessage(Unity.Entities.EntityManager entityManager, System.String message, ProjectM.Network.ServerChatMessageType messageType)
		System.Int32 local3 = messageType.value__
		ulong local4 = 0

		System.DateTimeOffset utcNow = System.DateTimeOffset.UtcNow

		System.Int64 int64 = .ToUnixTimeSeconds()

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local12 = 0

		..ctor(message) //(String source)

		System.Boolean boolean = .AddComponentData<ProjectM.Network.ChatMessageServerEvent>()

		System.Boolean boolean2 = .AddComponent<ProjectM.Network.ReceiveNetworkEventTag>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.String GetNameWithColor(System.String name)

		System.String string = System.String.Concat("<color=#589ae6><noparse>", name, "</noparse></color>") //(String str0, String str1, String str2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.String GetNameWithColor(Unity.Collections.FixedString64 name)

		System.String string = name.ToString()

		System.String string2 = System.String.Concat("<color=#589ae6><noparse>", string, "</noparse></color>") //(String str0, String str1, String str2)
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSystemChatUtils
	static System.Void AddLocalMessage(Unity.Entities.EntityManager entityManager, System.String message, ProjectM.Network.ServerChatMessageType messageType, ProjectM.Network.NetworkId fromUser, ProjectM.Network.NetworkId toUser)
		System.Int32 local5 = messageType.value__
		ulong local6 = 0

		System.DateTimeOffset utcNow = System.DateTimeOffset.UtcNow

		System.Int64 int64 = .ToUnixTimeSeconds()

		Unity.Entities.Entity entity = .CreateEntity()

		..ctor(message) //(String source)

		if (local5 == 4)

		    if (local5 != 4)
                goto INSN_182470B60
            endif

		    System.Boolean boolean = .AddComponentData<ProjectM.Network.ChatMessageServerEvent>()

		    System.Boolean boolean2 = .AddComponent<ProjectM.Network.ReceiveNetworkEventTag>(entity) //(Entity entity)
		    return


