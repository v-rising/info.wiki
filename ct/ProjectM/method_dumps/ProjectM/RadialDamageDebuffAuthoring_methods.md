Type: RadialDamageDebuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RadialDamageDebuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single damageIncrements = this.DamageIncrements
		ProjectM.MainDamageType damageType = this.DamageType
		System.Single outerDamagePerSecond = this.OuterDamagePerSecond
		outerDamagePerSecond = local8
		outerDamagePerSecond = local9
		outerDamagePerSecond = local10

		System.Boolean boolean = .AddComponentData<ProjectM.RadialDamageDebuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RadialDamageDebuffAuthoring
	System.Void .ctor()
		this.OuterDamagePerSecond = 1
		this.InnerDamagePerSecond = 1
		this.OuterRadius = 5
		this.InnerRadius = 1
		this.DamageIncrements = 5

		base..ctor()
		return


