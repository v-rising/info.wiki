Type: Script_BloodKey_SenseCastle


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField sequence = this.Sequence

		ProjectM.SequenceGUID sequenceGUID = sequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField beamSequence = this.BeamSequence

		ProjectM.SequenceGUID sequenceGUID2 = beamSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		StunLocalization.LocalizationKey senseCastleKey = this.SenseCastleKey
		ulong local13 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_SharedData>(entity, local13) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry> dynamicBuffer2 = .AddBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry> dynamicBuffer3 = .AddBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle
	System.Void .ctor()
		this.TimeBetweenPulses = 5
		this.ProjectileSpeed = 5
		this.StopSequenceDistance = 10

		base..ctor()
		return


