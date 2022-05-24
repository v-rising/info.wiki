Type: Script_SilverDebuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.DealDamageParameters dealDamageParameters = .Convert()
		System.Single siegeFactor = dealDamageParameters.SiegeFactor
		System.Single mechanical = dealDamageParameters.MaterialModifiers.Mechanical
		System.Single basicStructure = dealDamageParameters.MaterialModifiers.BasicStructure
		System.Single siegeAltar = dealDamageParameters.MaterialModifiers.SiegeAltar
		System.Single lightArmor = dealDamageParameters.MaterialModifiers.LightArmor
		System.Single massiveResource = dealDamageParameters.MaterialModifiers.MassiveResource

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataServer>()
		ProjectM.Sequencer.SequenceField silverBuffSequence = this.SilverBuffSequence

		ProjectM.SequenceGUID sequenceGUID = silverBuffSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local18 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff
	System.Void .ctor()

		base..ctor()
		return


