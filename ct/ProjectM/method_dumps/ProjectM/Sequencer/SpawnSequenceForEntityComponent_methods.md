Type: SpawnSequenceForEntityComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntityComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequenceField = this.SequenceField

		ProjectM.SequenceGUID sequenceGUID = sequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local10 = 0
		  = sequenceGUID.

		[instruction error - managed method being called is null]
		ulong local11 = 0

		[instruction error - managed method being called is null]
		  = sequenceGUID.

		System.Boolean boolean = local10.AddComponentData<ProjectM.Sequencer.SpawnSequenceForEntity>(entity, local11) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntityComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Sequencer.SpawnSequenceForEntity>(this) //(StunlockBehaviour componentSource)

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.BuffComponent component = gameObject.GetComponent<ProjectM.BuffComponent>()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local6) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntityComponent
	System.Void .ctor()

		base..ctor()
		return


