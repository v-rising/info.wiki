Type: Script_AbilityThrowMultipleWithSpreadOnTick


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityThrowMultipleWithSpreadOnTick
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent throwComponent = this.ThrowComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(throwComponent, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent throwComponent2 = this.ThrowComponent

		    System.Int32 guidHash = throwComponent2.GuidHash
		    System.Int32 count = this.Count

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.AbilityThrowMultipleWithSpreadOnTick_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityThrowMultipleWithSpreadOnTick
	System.Void .ctor()
		this.Count = 1
		this.RandomHitRadius = 3

		base..ctor()
		return


