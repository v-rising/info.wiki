Type: ApplyBuffOnConsumeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyBuffOnConsumeAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffComponent = this.BuffComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(buffComponent, local6) //(Object x, Object y)

		if (boolean != False)
		else
		    ProjectM.PrefabGuidComponent buffComponent2 = this.BuffComponent

		    System.Int32 guidHash = buffComponent2.GuidHash
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.ApplyBuffOnConsume>(entity, guidHash) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyBuffOnConsumeAuthoring
	System.Void .ctor()

		base..ctor()
		return


