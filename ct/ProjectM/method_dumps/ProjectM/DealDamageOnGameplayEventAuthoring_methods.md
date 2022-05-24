Type: DealDamageOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 124 = 124
		ulong local5 = 0

		base.ConvertEventIds()
		ProjectM.DamageModifierSettings damageModifierSettings = this.DamageModifierSettings
		ulong local8 = 0
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(damageModifierSettings, local9) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.DamageModifierSettings damageModifierSettings2 = this.DamageModifierSettings
		    ProjectM.EntityTypeModifiers modifiers = damageModifierSettings2.Modifiers
		    System.Single beast = damageModifierSettings2.Modifiers.Beast
		else

		    ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		    System.Single beast2 = default.Beast
		endif
        
		System.Single mainFactor = this.MainFactor
		System.Single resourceModify = this.ResourceModify
		ProjectM.MainDamageType mainType = this.MainType
		System.Single resourceFactor = this.ResourceFactor
		System.Single siegeFactor = this.SiegeFactor
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, local8) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean2 = conditional.HasComponent<ProjectM.DealDamageOnGameplayEvent>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_182AE7FAB
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DealDamageOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.DealDamageOnGameplayEvent>(entity) //(Entity entity)

		INSN_182AE7FAB:

		Unity.Entities.DynamicBuffer`1<ProjectM.DealDamageOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.DealDamageOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int322 = .Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageOnGameplayEventAuthoring
	System.Void .ctor()
		this.ResourceModify = 1
		this.ShowSCT = True

		base..ctor()
		return


