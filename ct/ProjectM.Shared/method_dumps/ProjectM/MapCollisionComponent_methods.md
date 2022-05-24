Type: MapCollisionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single radius = this.Radius
		ulong local5 = 0
		ProjectM.Tiles.MapCollisionFlags collidesAgainstMapFlags = this.CollidesAgainstMapFlags
		ulong local8 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = .AddComponentData<ProjectM.MapCollision>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.MapCollision>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LastTranslation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionComponent
	System.Void .ctor()
		this.Radius = 0.7
		this.CollidesAgainstMapFlags = 3

		base..ctor()
		return


