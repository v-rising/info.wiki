Type: DestroyAfterDurationOnInventoryChangeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyAfterDurationOnInventoryChangeAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.BasicRespawnSettings durationSettings = this.DurationSettings
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(durationSettings, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.BasicRespawnSettings durationSettings2 = this.DurationSettings

		    System.Boolean boolean2 = .AddComponentData<ProjectM.DestroyAfterTimeOnInventoryChange>()
		    return
		endif
        

		System.String name = base.name

		System.String string = System.String.Concat("Duration Settings not set on: ", name) //(String str0, String str1)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyAfterDurationOnInventoryChangeAuthoring
	System.Void .ctor()

		base..ctor()
		return


