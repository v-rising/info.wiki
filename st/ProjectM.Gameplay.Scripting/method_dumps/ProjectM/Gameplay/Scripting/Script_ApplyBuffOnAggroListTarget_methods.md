Type: Script_ApplyBuffOnAggroListTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab
		ulong local5 = 0

		System.Int32 guidHash = buffPrefab.GuidHash
		System.Single maxDistance = this.MaxDistance
		ProjectM.PrefabGuidComponent lowPrioBuffPrefab = this.LowPrioBuffPrefab
		System.Boolean randomTarget = this.RandomTarget
		System.Boolean excludeBuffTarget = this.ExcludeBuffTarget
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(lowPrioBuffPrefab, local13) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent lowPrioBuffPrefab2 = this.LowPrioBuffPrefab

		    System.Int32 guidHash2 = lowPrioBuffPrefab2.GuidHash
		else
		    ulong local18 = 0

		    [instruction error - managed method being called is null]
		endif
        

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget
	System.Void .ctor()
		this.MaxDistance = 15

		base..ctor()
		return


