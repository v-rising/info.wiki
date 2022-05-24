Type: Script_EtherialState


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent etherealBuffPrefab = this.EtherealBuffPrefab
		ulong local5 = 0

		System.Int32 guidHash = etherealBuffPrefab.GuidHash
		ProjectM.PrefabGuidComponent vulnerableBuffPrefab = this.VulnerableBuffPrefab

		System.Int32 guidHash2 = vulnerableBuffPrefab.GuidHash
		System.Single damageReductionFactor = this.DamageReductionFactor
		ulong local12 = 0

		[instruction error - managed method being called is null]
		damageReductionFactor = local13

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.EtherialState_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EtherialState
	System.Void .ctor()
		this.DamageReductionFactor = 0.5
		this.VulnerabilityTime = 1.5

		base..ctor()
		return


