Type: Script_Gorgon_Rush_Consume


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.DealDamageParameters dealDamageParameters = .Convert()
		System.Single siegeFactor = dealDamageParameters.SiegeFactor
		System.Single mechanical = dealDamageParameters.MaterialModifiers.Mechanical
		System.Single basicStructure = dealDamageParameters.MaterialModifiers.BasicStructure
		System.Single siegeAltar = dealDamageParameters.MaterialModifiers.SiegeAltar
		System.Single lightArmor = dealDamageParameters.MaterialModifiers.LightArmor

		ProjectM.DealDamageParameters dealDamageParameters2 = .Convert()
		ProjectM.PrefabGuidComponent buffType = this.BuffType
		System.Single radius = this.Radius
		System.Single massiveResource = dealDamageParameters2.MaterialModifiers.MassiveResource

		System.Int32 guidHash = buffType.GuidHash
		ProjectM.Sequencer.SequenceField consumeSequence = this.ConsumeSequence

		ProjectM.SequenceGUID sequenceGUID = consumeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = radius
		this.AreaDamage.RawDamageValue = massiveResource
		this.AreaDamage.RawDamageValue = sequenceGUID
		this.AreaDamage.RawDamageValue = sequenceGUID

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume
	System.Void .ctor()
		this.Radius = 2

		base..ctor()
		return


