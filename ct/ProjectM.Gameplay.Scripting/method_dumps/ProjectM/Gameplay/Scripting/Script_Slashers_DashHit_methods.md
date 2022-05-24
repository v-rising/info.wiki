Type: Script_Slashers_DashHit


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.DealDamageParameters dealDamageParameters = .Convert()
		ProjectM.Sequencer.SequenceField impactSequence = this.ImpactSequence
		System.Single radius = this.Radius
		System.Single siegeFactor = dealDamageParameters.SiegeFactor
		System.Single mechanical = dealDamageParameters.MaterialModifiers.Mechanical
		System.Single basicStructure = dealDamageParameters.MaterialModifiers.BasicStructure
		System.Single siegeAltar = dealDamageParameters.MaterialModifiers.SiegeAltar
		System.Single lightArmor = dealDamageParameters.MaterialModifiers.LightArmor
		System.Single massiveResource = dealDamageParameters.MaterialModifiers.MassiveResource

		ProjectM.SequenceGUID sequenceGUID = impactSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Scripting.HitFilter hitFilter = this.HitFilter

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer>()

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit
	System.Void .ctor()
		this.Radius = 1

		base..ctor()
		return


