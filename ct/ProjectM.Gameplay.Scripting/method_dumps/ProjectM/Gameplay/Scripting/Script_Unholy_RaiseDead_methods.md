Type: Script_Unholy_RaiseDead


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent unitType = this.UnitType
		System.Single healthPerSpellPower = this.HealthPerSpellPower
		System.Single physicalPowerPerSpellPower = this.PhysicalPowerPerSpellPower

		System.Int32 guidHash = unitType.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead
	System.Void .ctor()
		this.HealthPerSpellPower = 1
		this.PhysicalPowerPerSpellPower = 1

		base..ctor()
		return


