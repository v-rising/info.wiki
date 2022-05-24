Type: Script_Buff_Spellblock


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent spellblockBuffType = this.SpellblockBuffType

		System.Int32 guidHash = spellblockBuffType.GuidHash
		ProjectM.Sequencer.SequenceField triggerSequence = this.TriggerSequence
		System.Single triggerBuffDuration = this.TriggerBuffDuration
		ProjectM.AbilityTypeFlag ignoreSpellBlockFlags = this.IgnoreSpellBlockFlags

		ProjectM.SequenceGUID sequenceGUID = triggerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_Spellblock_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock
	System.Void .ctor()
		this.TriggerBuffDuration = 2.5

		base..ctor()
		return


