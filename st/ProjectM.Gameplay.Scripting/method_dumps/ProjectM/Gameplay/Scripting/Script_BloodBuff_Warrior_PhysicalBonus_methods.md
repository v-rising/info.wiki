Type: Script_BloodBuff_Warrior_PhysicalBonus


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_PhysicalBonus
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single siegeFactor = this.BonusDamageType.SiegeFactor
		ProjectM.DealDamageParameters bonusDamageType = this.BonusDamageType
		System.Single basicStructure = this.BonusDamageType.MaterialModifiers.BasicStructure
		System.Single mechanical = this.BonusDamageType.MaterialModifiers.Mechanical
		System.Single lightArmor = this.BonusDamageType.MaterialModifiers.LightArmor
		System.Single siegeAltar = this.BonusDamageType.MaterialModifiers.SiegeAltar
		local7 = local8
		local7 = local9

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_PhysicalBonus
	System.Void .ctor()

		base..ctor()
		return


