Type: Script_PlaySequenceInSun


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField buffSequence = this.BuffSequence

		ProjectM.SequenceGUID sequenceGUID = buffSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun_DataShared>(entity, local7) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun
	System.Void .ctor()

		base..ctor()
		return


