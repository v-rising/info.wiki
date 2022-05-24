Type: Script_Siphon_Blood_Buff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField immaterialSequence = this.ImmaterialSequence
		ulong local5 = 0
		System.Single immaterialDuration = this.ImmaterialDuration
		System.Boolean hUD_IsRevive = this.HUD_IsRevive
		System.Boolean hUD_ShowAbortText = this.HUD_ShowAbortText

		ProjectM.SequenceGUID sequenceGUID = immaterialSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local11 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		ulong local14 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>(entity, local14) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff
	System.Void .ctor()

		base..ctor()
		return


