Type: NetworkInterpolatedComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolatedComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Network.NetworkInterpolated_Shared>()
		System.Int32 112 = 112

		System.Boolean boolean2 = .AddComponentData<ProjectM.Network.NetworkInterpolated_Client>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolatedComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Network.NetworkInterpolated_Shared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.LastTranslation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolatedComponent
	System.Void .ctor()

		base..ctor()
		return


