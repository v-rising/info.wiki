Type: ApplyKnockbackOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyKnockbackOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		ProjectM.KnockbackPowerAsset knockbackPowerAsset = this.KnockbackPowerAsset
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(knockbackPowerAsset, local9) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.KnockbackPowerAsset knockbackPowerAsset2 = this.KnockbackPowerAsset
		    System.Collections.Generic.List`1<ProjectM.KnockbackPowerEditorData> knockbacks = knockbackPowerAsset2.Knockbacks
		    ulong local16 = 0
		    System.Int32 32 = 32
		    System.Collections.Generic.List`1<ProjectM.KnockbackPowerEditorData> knockbacks2 = knockbackPowerAsset2.Knockbacks

		    if (local16 < )
		        System.Collections.Generic.List`1<ProjectM.KnockbackPowerEditorData> knockbacks3 = knockbackPowerAsset2.Knockbacks
		        ulong local19 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local19.
		        local16 += 1
		        ProjectM.KnockbackPowerAsset knockbackPowerAsset3 = this.KnockbackPowerAsset
		         += 8
		          = local19.
		          = local19.
		         += 1
		          = local19.
		          = local19.
		         += 4
		    endif
            
		    ulong local22 = 0

		    base.ConvertEventIds()
		    System.Single range = this.Range
		    System.Single duration = this.Duration
		    System.Single rotationAngleOffset = this.RotationAngleOffset
		    ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		    System.Int32 int32 = conditional.Convert(entity, local16) //(Entity entity, EntityManager entityManager)
		    ProjectM.PrefabGuidComponent customKnockbackBuff = this.CustomKnockbackBuff
		    ulong local37 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(customKnockbackBuff, local37) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1822CEAA8
            endif
		    ProjectM.PrefabGuidComponent customKnockbackBuff2 = this.CustomKnockbackBuff

		    System.Int32 count = customKnockbackBuff2.Count

		    INSN_1822CEAA8:

		    System.Boolean boolean3 = customKnockbackBuff2.HasComponent<ProjectM.ApplyKnockbackOnGameplayEvent>(entity) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_1822CEAE2
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.ApplyKnockbackOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.ApplyKnockbackOnGameplayEvent>(entity) //(Entity entity)

		    INSN_1822CEAE2:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ApplyKnockbackOnGameplayEvent> buffer = .GetBuffer<ProjectM.ApplyKnockbackOnGameplayEvent>(entity) //(Entity entity)

		    System.Int32 int322 = .Add(entity) //(T elem)
		endif
        
		return

		System.String string = System.String.Format("Too many knockback resistance categories ({0} is max atm)", local47) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyKnockbackOnGameplayEventAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyKnockbackOnGameplayEventAuthoring
	System.String GetHeaderName()
		return "Apply Knockback"



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyKnockbackOnGameplayEventAuthoring
	System.Void .ctor()
		this.MaxRangeToTarget = 2
		this.CloseRange = 4
		this.FarRange = 2

		base..ctor()
		return


