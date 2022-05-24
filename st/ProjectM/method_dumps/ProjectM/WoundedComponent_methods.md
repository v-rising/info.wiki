Type: WoundedComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.WoundedComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.KnockbackResistanceSettings knockbackResistanceSettings = UnityEngine.Resources.Load<ProjectM.KnockbackResistanceSettings>("Settings/KnockbackResistanceSettings") //(String path)
		ProjectM.KnockbackResistanceCategory woundedKnockbackResistance = this.WoundedKnockbackResistance

		System.Boolean boolean = knockbackResistanceSettings.TryGetKnockbackResistance(woundedKnockbackResistance, local5) //(KnockbackResistanceCategory knockbackResistanceCategory, Int32& knockbackResistanceIndex)
		ProjectM.KnockbackPowerAsset knockbackPowerAsset = this.KnockbackPowerAsset
		System.Single healthFactor = this.HealthFactor
		System.Boolean triggerKnockbackOnWounded = this.TriggerKnockbackOnWounded

		ProjectM.KnockbackPower knockbackPower = .Convert()
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		ProjectM.Sequencer.SequenceField woundedTriggerSequence = this.WoundedTriggerSequence

		ProjectM.SequenceGUID sequenceGUID = woundedTriggerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField woundedSequence = this.WoundedSequence

		ProjectM.SequenceGUID sequenceGUID2 = woundedSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Single knockbackRange = this.KnockbackRange
		System.Single knockbackDuration = this.KnockbackDuration

		System.Boolean boolean2 = .AddComponentData<ProjectM.WoundedConstants>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WoundedComponent
	System.Void .ctor()

		base..ctor()
		return


