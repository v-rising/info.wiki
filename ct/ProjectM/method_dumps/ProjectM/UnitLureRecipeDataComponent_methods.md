Type: UnitLureRecipeDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLureRecipeDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> dynamicBuffer = .AddBuffer<ProjectM.RecipeRequirementBuffer>()
		ulong local5 = 0
		ProjectM.UnitLureRecipeDataComponent/LureRequirement[] requirements = this.Requirements

		while (local5 < requirements.Length)
		    System.Int32 2 = 2
		     += 2

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        ProjectM.UnitLureRecipeDataComponent/LureRequirement[] requirements2 = this.Requirements

		        ProjectM.PrefabGuidComponent component = .GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.UnitLureRecipeDataComponent/LureRequirement[] requirements3 = this.Requirements
		        local5 += local5

		        System.Int32 guidHash = component.GuidHash

		        System.Int32 int32 = .Add(guidHash) //(T elem)
		    endif
            
		    ProjectM.UnitLureRecipeDataComponent/LureRequirement[] requirements4 = this.Requirements
		    local5 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLureRecipeDataComponent
	System.Void .ctor()
		this.LureDuration = 1

		base..ctor()
		return


