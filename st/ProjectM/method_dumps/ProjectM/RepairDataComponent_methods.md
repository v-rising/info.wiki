Type: RepairDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		System.Single repairDuration = this.RepairDuration

		System.Boolean boolean = .AddComponentData<ProjectM.RepairData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> dynamicBuffer = .AddBuffer<ProjectM.RepairRequirementBuffer>()
		ulong local11 = 0
		ProjectM.RepairDataComponent/RepairRequirement[] requirements = this.Requirements

		while (local11 < requirements.Length)
		    System.Int32 2 = 2
		     += 2

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		        ProjectM.RepairDataComponent/RepairRequirement[] requirements2 = this.Requirements

		        ProjectM.PrefabGuidComponent component2 = .GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.RepairDataComponent/RepairRequirement[] requirements3 = this.Requirements
		        local11 += local11

		        System.Int32 guidHash2 = component2.GuidHash

		        System.Int32 int32 = .Add(guidHash2) //(T elem)
		    endif
            
		    ProjectM.RepairDataComponent/RepairRequirement[] requirements4 = this.Requirements
		    local11 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairDataComponent
	System.Void .ctor()
		this.RepairDuration = 1

		base..ctor()
		return


