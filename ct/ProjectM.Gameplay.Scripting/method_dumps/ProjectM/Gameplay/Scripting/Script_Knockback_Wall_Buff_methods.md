Type: Script_Knockback_Wall_Buff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffType = this.BuffType
		ulong local5 = 0
		System.Single buffDuration = this.BuffDuration

		System.Int32 guidHash = buffType.GuidHash
		ProjectM.Sequencer.SequenceField triggerSequence = this.TriggerSequence

		ProjectM.SequenceGUID sequenceGUID = triggerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		System.Single hitRadius = this.HitRadius
		System.Single single = this.HitOffset.z
		ulong local14 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff
	System.Void .ctor()
		this.HitOffset.z = local2
		this.HitRadius = 1
		this.BuffDuration = 1

		base..ctor()
		return


