Type: Script_RingAoE


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField ringSequence = this.RingSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = ringSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		System.Single timeBetweenHits = this.TimeBetweenHits
		System.Single startRadius = this.StartRadius
		ProjectM.Scripting.HitFilter hitFilter = this.HitFilter
		startRadius = local13

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.RingAoE_DataShared>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.HitList> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.HitList>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE
	System.Void .ctor()

		base..ctor()
		return


