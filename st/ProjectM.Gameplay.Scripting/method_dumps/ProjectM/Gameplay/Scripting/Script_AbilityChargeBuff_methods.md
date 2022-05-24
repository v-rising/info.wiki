Type: Script_AbilityChargeBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent chargeAbilityGroup = this.ChargeAbilityGroup

		System.Int32 guidHash = chargeAbilityGroup.GuidHash

		System.Boolean boolean = chargeAbilityGroup.AddComponentData<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataServer>()

		System.Boolean boolean2 = chargeAbilityGroup.AddComponentData<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()
		ProjectM.Sequencer.SequenceField chargedSequence = this.ChargedSequence

		ProjectM.SequenceGUID sequenceGUID = chargedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence

		ProjectM.SequenceGUID sequenceGUID2 = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean3 = activeSequence.AddComponentData<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff
	System.Void .ctor()
		this.WeaponChargeAbilityPriority = 2

		base..ctor()
		return


