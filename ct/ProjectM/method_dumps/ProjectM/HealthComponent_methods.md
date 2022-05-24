Type: HealthComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HealthComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.Sequencer.SequenceField lowHealthSequence = this.LowHealthSequence
		ProjectM.Sequencer.SequenceEditorObject sequence = lowHealthSequence.Sequence
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sequence, local9) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceField lowHealthSequence2 = this.LowHealthSequence

		    ProjectM.SequenceGUID sequenceGUID = lowHealthSequence2.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		    ulong local14 = 0
		    System.Single lowHealthFactor = this.LowHealthFactor

		    System.Boolean boolean2 = .AddComponentData<ProjectM.LowHealthEffect>()
		endif
        
		System.Single overrideMaxHealth = this.OverrideMaxHealth
		System.Single overrideMaxHealthFactor = this.OverrideMaxHealthFactor

		System.Boolean boolean3 = base.TryGetComponent<ProjectM.UnitLevelComponent>(local5) //(T& component)

		if (boolean3 == False)
            goto INSN_181FA13D4
        endif
		ProjectM.Unit_StatsSettings_Asset unitStatsAssetSettings = this.UnitStatsAssetSettings
		ulong local22 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(unitStatsAssetSettings, local22) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_181FA13E5
        endif
		ProjectM.Unit_StatsSettings_Asset unitStatsAssetSettings2 = this.UnitStatsAssetSettings
		System.Collections.Generic.List`1<ProjectM.Unit_StatsSettings_EditorData> statsEditorData = unitStatsAssetSettings2.statsEditorData

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_181FA136A
        endif
		  = local4.

		if (boolean5 != this.UnitBaseStatsType)
            goto INSN_181FA12B0
        endif
		System.Single local29 =  / 100
		  = local4.
		  = boolean5.

		System.Single single = .Evaluate(local29) //(Single time)
		ulong local33 = 0
		ulong local34 = 0

		System.Single single2 = Unity.Mathematics.math.clamp(single, local34, 1) //(Single x, Single a, Single b)
		  = local4.

		if (overrideMaxHealthFactor <= local33)
            goto INSN_181FA136A
        endif
		local5 += 1

		INSN_181FA136A:
		local5 += 1
		ulong local38 = 0

		.Dispose()

		if (local4 != 0)
            goto INSN_181FA150F
        endif

		if (local5 == 0)
            goto INSN_181FA13D4
        endif
		System.Int32 -1 = 4294967295

		if ( == 308)
            goto INSN_181FA13E5
        endif

		INSN_181FA13D4:
		ulong local39 = 0

		INSN_181FA13E5:
		ulong local40 = 0

		if (local34 <= local40)
            goto INSN_181FA13F5
        endif

		INSN_181FA13F5:

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat._Identifier

		System.Boolean boolean6 = .AddComponentData<ProjectM.Health>()

		System.Boolean boolean7 = .AddComponentData<ProjectM.HealthConstants>()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FA150F:



	Generated Pseudocode:

	Declaring Type: ProjectM.HealthComponent
	static System.Void RunTest(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.

		ProjectM.HealthComponent component = .GetComponent<ProjectM.HealthComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local4) //(Object x, Object y)

		if (boolean == False)
		      = context.

		    EntityCategoryComponent component2 = component.GetComponent<EntityCategoryComponent>()
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component2, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        ulong local11 = 0
		        System.Int32 17 = 17

		        ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(17, "Prefab has HealthComponent, but not EntityCategory. Prefabs with health, but without EntityCategory aren't hittable. Is this prefab supposed to be hittable, or does it not need health?", local11) //(IssueCategory category, String title, Object asset)

		        outIssues.Add(contentIssue) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HealthComponent
	System.Void .ctor()
		this.DestroyOnDeath = True
		this.LowHealthFactor = 0.4

		base..ctor()
		return


