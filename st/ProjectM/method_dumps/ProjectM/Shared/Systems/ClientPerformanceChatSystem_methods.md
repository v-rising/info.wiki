Type: ClientPerformanceChatSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ClientPerformanceChatSystem
	System.Void OnCreate()
		this._NextMessageTime = 0x40B5180000000000

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ClientPerformanceChatSystem
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Core.TimeData time = base.Time

		Unity.Core.TimeData time2 = base.Time

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity generalGameplayCollection = _PrefabCollectionSystem.GeneralGameplayCollection

		ProjectM.GeneralGameplayCollection componentData = .GetComponentData<ProjectM.GeneralGameplayCollection>()
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		System.String string = StunLocalization.Localization.Get()

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(local1, string) //(EntityCommandBufferSafe commandBuffer, String message)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ClientPerformanceChatSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ClientPerformanceChatSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


