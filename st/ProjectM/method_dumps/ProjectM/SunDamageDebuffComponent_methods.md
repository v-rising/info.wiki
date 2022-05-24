Type: SunDamageDebuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SunDamageDebuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField buffActiveSequence = this.BuffActiveSequence

		ProjectM.SequenceGUID sequenceGUID = buffActiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Single cooldownTime = this.CooldownTime
		ulong local11 = 0
		cooldownTime = local9
		cooldownTime = local10

		System.Boolean boolean = .AddComponentData<ProjectM.SunDamageDebuff>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SunDamageDebuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SunDamageDebuffComponent
	System.Void .ctor()

		base..ctor()
		return


