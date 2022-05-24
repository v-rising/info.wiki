Type: Script_ApplyBuffUnderHealthThreshhold


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab
		ulong local5 = 0

		System.Int32 guidHash = buffPrefab.GuidHash
		ProjectM.Sequencer.SequenceField triggerSequence = this.TriggerSequence
		System.Single healthFactor = this.HealthFactor
		ulong local10 = 0
		System.Boolean dontTriggerOnDots = this.DontTriggerOnDots
		System.Boolean dontTriggerInFlight = this.DontTriggerInFlight

		ProjectM.SequenceGUID sequenceGUID = triggerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold
	System.Void .ctor()

		base..ctor()
		return


