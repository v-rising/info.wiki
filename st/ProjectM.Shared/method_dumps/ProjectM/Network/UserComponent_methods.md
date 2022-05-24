Type: UserComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Network.User>()

		System.Boolean boolean2 = .AddComponent<ProjectM.Network.UserClient>(entity) //(Entity entity)
		ulong local8 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.Controller>(entity, local8) //(Entity entity, T componentData)
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.

		System.Boolean boolean4 = .AddComponentData<ProjectM.EntityInput>()
		ulong local12 = 0

		System.Boolean boolean5 = .AddComponentData<ProjectM.Network.UserHeartCount>(entity, local12) //(Entity entity, T componentData)
		ulong local14 = 0

		System.Boolean boolean6 = .AddComponentData<ProjectM.Network.DisconnectedTimer>(entity, local14) //(Entity entity, T componentData)
		ulong local16 = 0

		System.Boolean boolean7 = .AddComponentData<ProjectM.Network.InputCommandDataProxy>(entity, local16) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement> dynamicBuffer = .AddBuffer<ProjectM.Network.InputCommandBufferElement>(entity) //(Entity entity)

		.EnsureCapacity(240) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandStateHistoryBufferElement> dynamicBuffer2 = .AddBuffer<ProjectM.Network.InputCommandStateHistoryBufferElement>()

		.EnsureCapacity(240) //(Int32 length)

		System.Boolean boolean8 = .AddComponentData<ProjectM.Terrain.CurrentWorldRegion>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserNetBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.Network.UserNetBuffer>(entity) //(Entity entity)

		.ResizeUninitialized(0x578) //(Int32 length)

		System.Boolean boolean9 = .AddComponent<ProjectM.Network.ServerNetworkState>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingNetBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.Network.IncomingNetBuffer>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingClientMessage> dynamicBuffer5 = .AddBuffer<ProjectM.Network.IncomingClientMessage>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> dynamicBuffer6 = .AddBuffer<ProjectM.Network.PriorityEntitiesToSerializeBuffer>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> dynamicBuffer7 = .AddBuffer<ProjectM.Network.PanicEntitiesToSerializeBuffer>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> dynamicBuffer8 = .AddBuffer<ProjectM.Network.UserEntityNetworkState>(entity) //(Entity entity)

		.ResizeUninitialized(0x40000) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Network.UserEntityNetworkState>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryElement> dynamicBuffer9 = .AddBuffer<ProjectM.Network.TileCollisionHistoryElement>()

		.ResizeUninitialized(0x493E0) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileGameplayHeightsHistoryElement> dynamicBuffer10 = .AddBuffer<ProjectM.Network.TileGameplayHeightsHistoryElement>()

		.ResizeUninitialized(0x493E0) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandStateHistoryBufferElement> dynamicBuffer11 = .AddBuffer<ProjectM.Network.InputCommandStateHistoryBufferElement>()

		.ResizeUninitialized(120) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryMetadataElement> dynamicBuffer12 = .AddBuffer<ProjectM.Network.TileCollisionHistoryMetadataElement>()

		.ResizeUninitialized(120) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileDisabledCollisionHistoryElement> dynamicBuffer13 = .AddBuffer<ProjectM.Network.TileDisabledCollisionHistoryElement>()

		.ResizeUninitialized(0x9C4) //(Int32 length)
		ProjectM.Network.ControllerType controller = this.Controller

		if (controller != 0)

		    if (controller == 1)
		        ulong local40 = 0

		        System.Boolean boolean10 = .AddComponentData<ProjectM.GamepadInput>(entity, local40) //(Entity entity, T componentData)
		    else
		        ulong local42 = 0

		        System.Boolean boolean11 = .AddComponentData<ProjectM.KeyboardInput>(entity, local42) //(Entity entity, T componentData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Network.User>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Controller>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Network.InputCommandDataProxy>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Network.UserHeartCount>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserComponent
	System.Void .ctor()

		base..ctor()
		return


