Type: Script_PlaySequenceWhenHasBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        
		ProjectM.PrefabGuidComponent buffType = this.BuffType

		System.Int32 guidHash = buffType.GuidHash
		ProjectM.Sequencer.SequenceField buffSequence = this.BuffSequence

		ProjectM.SequenceGUID sequenceGUID = buffSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local10 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff_DataShared>(entity, local10) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff
	System.Void .ctor()

		base..ctor()
		return


