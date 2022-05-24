Type: DebuffAreaAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DebuffAreaAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent debuff = this.Debuff
		ulong local5 = 0

		System.Int32 guidHash = debuff.GuidHash
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional
		System.Boolean removeDebuffUponExitArea = this.RemoveDebuffUponExitArea

		System.Int32 int32 = conditional.Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.DebuffArea>()

		Unity.Entities.DynamicBuffer`1<ProjectM.DebuffAreaTarget> dynamicBuffer = .AddBuffer<ProjectM.DebuffAreaTarget>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebuffAreaAuthoring
	System.Void .ctor()
		this.RemoveDebuffUponExitArea = True

		base..ctor()
		return


