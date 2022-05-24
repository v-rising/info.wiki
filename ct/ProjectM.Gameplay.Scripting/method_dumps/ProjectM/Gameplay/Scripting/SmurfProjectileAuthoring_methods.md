Type: SmurfProjectileAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.SmurfProjectile_DataServer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SmurfProjectile_HitListServer> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.SmurfProjectile_HitListServer>()
		ProjectM.Sequencer.SequenceField updateSequence = this.UpdateSequence

		ProjectM.SequenceGUID sequenceGUID = updateSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local12 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.SmurfProjectile_DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring
	System.Void .ctor()
		this.Damage = 10
		this.Radius = 5

		base..ctor()
		return


