Type: Script_Raven_Projectile_Channel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent spellType = this.SpellType

		System.Int32 guidHash = spellType.GuidHash
		ProjectM.Sequencer.SequenceField channelSequence = this.ChannelSequence

		ProjectM.SequenceGUID sequenceGUID = channelSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Raven_Projectile_Channel
	System.Void .ctor()

		base..ctor()
		return


