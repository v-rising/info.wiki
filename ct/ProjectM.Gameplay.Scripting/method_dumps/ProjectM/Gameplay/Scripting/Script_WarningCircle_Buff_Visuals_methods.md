Type: Script_WarningCircle_Buff_Visuals


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField fuseSequence = this.FuseSequence

		ProjectM.SequenceGUID sequenceGUID = fuseSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals_DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_WarningCircle_Buff_Visuals
	System.Void .ctor()

		base..ctor()
		return


