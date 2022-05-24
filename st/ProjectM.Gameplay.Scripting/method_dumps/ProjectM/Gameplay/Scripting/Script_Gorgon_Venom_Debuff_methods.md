Type: Script_Gorgon_Venom_Debuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Venom_Debuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.DealDamageParameters dealDamageParameters = .Convert()
		System.Single siegeFactor = dealDamageParameters.SiegeFactor
		System.Single mechanical = dealDamageParameters.MaterialModifiers.Mechanical
		System.Single basicStructure = dealDamageParameters.MaterialModifiers.BasicStructure
		System.Single siegeAltar = dealDamageParameters.MaterialModifiers.SiegeAltar
		System.Single lightArmor = dealDamageParameters.MaterialModifiers.LightArmor
		System.Single massiveResource = dealDamageParameters.MaterialModifiers.MassiveResource

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Gorgon_Venom_Debuff_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Venom_Debuff
	System.Void .ctor()

		base..ctor()
		return


