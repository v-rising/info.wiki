Type: SalvageableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single salvageTimer = this.SalvageTimer
		ulong local6 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Shared.Salvageable>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> dynamicBuffer = .AddBuffer<ProjectM.RecipeRequirementBuffer>()
		ProjectM.SharedItemRequirementAsset overridedSalvageResult = this.OverridedSalvageResult
		ulong local12 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(overridedSalvageResult, local12) //(Object x, Object y)

		if (boolean2 != False)
		    ProjectM.SharedItemRequirementAsset overridedSalvageResult2 = this.OverridedSalvageResult
		    ulong local15 = 0
		    System.Int32 32 = 32
		    System.Collections.Generic.List`1<ProjectM.ItemCost> requirements = overridedSalvageResult2.Requirements

		    if (local15 < )
		        System.Collections.Generic.List`1<ProjectM.ItemCost> requirements2 = overridedSalvageResult2.Requirements
		        ulong local18 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = requirements2._items

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add()
		        ProjectM.SharedItemRequirementAsset overridedSalvageResult3 = this.OverridedSalvageResult
		        local15 += 1
		         += 16
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageableComponent
	System.Void .ctor()
		this.SalvageFactor = 0.25
		this.SalvageTimer = 8

		base..ctor()
		return


