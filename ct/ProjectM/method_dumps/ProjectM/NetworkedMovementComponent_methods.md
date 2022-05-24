Type: NetworkedMovementComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedMovementComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedMovementComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.LastTranslation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.Velocity>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedMovementComponent
	System.Void .ctor()

		base..ctor()
		return


