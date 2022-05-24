Type: SpawnBuffIfPlayerInRangeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buff = this.Buff
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(buff, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent buff2 = this.Buff

		    System.Int32 guidHash = buff2.GuidHash

		    System.Boolean boolean2 = .AddComponentData<ProjectM.SpawnBuffIfPlayerInRange>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeAuthoring
	System.Void .ctor()

		base..ctor()
		return


