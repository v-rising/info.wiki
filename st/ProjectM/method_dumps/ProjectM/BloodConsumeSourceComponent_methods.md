Type: BloodConsumeSourceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeSourceComponent
	System.Boolean get_IsVBlood()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>> vBloodAbilityRewards = this.VBloodAbilityRewards
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.UI.VBloodPassiveDataAuthoring>> vBloodPassiveRewards = this.VBloodPassiveRewards
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>> vBloodShapeshiftRewards = this.VBloodShapeshiftRewards
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.TechDataAsset>> vBloodTechRewards = this.VBloodTechRewards
		System.Boolean local5 =  > 0
		return local5
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeSourceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.UI.UnitBloodType unitBloodType = this.UnitBloodType
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(unitBloodType, local8) //(Object x, Object y)

		if (boolean != False)
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		else
		    ProjectM.UI.UnitBloodType unitBloodType2 = this.UnitBloodType

		    System.Int32 guidHash = unitBloodType2.GuidHash
		endif
        
		ProjectM.CurveReference bloodQualityCruve = this.BloodQualityCruve

		System.Boolean boolean2 = .AddComponentData<ProjectM.BloodConsumeSource>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RandomBloodTypeBuffer> dynamicBuffer = .AddBuffer<ProjectM.RandomBloodTypeBuffer>()
		System.Collections.Generic.List`1<ProjectM.UI.UnitBloodType> randomizedBloodType = this.RandomizedBloodType

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1847B95E8
        endif

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(boolean3) //(T elem)

		INSN_1847B95E8:
		ulong local28 = 0

		.Dispose()

		if (local27 != 0)
            goto INSN_1847B9B44
        endif

		System.Boolean boolean4 = .AddComponentData<ProjectM.TravelToTargetRadius>()
		System.Boolean local30 = "{il2cpp field on {'get_Count' (constant value of type Cpp2IL.Core.Analysis.ResultModels.GenericMethodReference)}, offset 0x18}" > 0
		System.Int64 local31 = 1

		if (local31 == 0)
            goto INSN_1847B9830
        endif

		ProjectM.PrefabGuidComponent component = .GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 count = component.Count

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		if (boolean5 == False)
            goto INSN_1847B9780
        endif

		[instruction error - managed method being called is null]

		INSN_1847B9780:

		System.Boolean isReferenceSet = local27.IsReferenceSet

		if (isReferenceSet == False)
            goto INSN_1847B97BB
        endif

		[instruction error - managed method being called is null]

		INSN_1847B97BB:

		System.Boolean boolean6 = .AddComponentData<ProjectM.VBloodConsumeSource>()

		ProjectM.SequenceGUID sequenceGUID = .Convert()
		System.Int32 local47 = sequenceGUID.GuidHash

		System.Boolean boolean7 = .AddComponentData<ProjectM.VBloodRewardSequence>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>> vBloodAbilityRewards = this.VBloodAbilityRewards

		INSN_1847B9830:

		if ( <= 0)
            goto INSN_1847B98F5
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockAbilityBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.TechUnlockAbilityBuffer>()
		System.Int64 local52 = 32

		while (local28 < )
		    ulong local53 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = dynamicBuffer2.

		    [instruction error - managed method being called is null]
		    Unity.Entities.BufferHeader* local55 = dynamicBuffer2.m_Buffer

		    System.Int32 int322 = .Add(local55) //(T elem)
		    local28 += 1
		    local52 += 8
		endwhile
        
		goto INSN_1847B98FB
        
		System.Int64 local57 = 32

		INSN_1847B98FB:

		if ( <= 0)
            goto INSN_1847B99B7
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockPassiveBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.TechUnlockPassiveBuffer>()

		while (local28 < )
		    ulong local60 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = dynamicBuffer3.

		    [instruction error - managed method being called is null]
		    Unity.Entities.BufferHeader* local62 = dynamicBuffer3.m_Buffer

		    System.Int32 int323 = .Add(local62) //(T elem)
		    local28 += 1
		    local57 += 8
		endwhile
        

		if ( <= 0)
            goto INSN_1847B9A75
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> dynamicBuffer4 = .AddBuffer<ProjectM.ProgressionBookShapeshiftElement>()

		while (local28 < )
		    ulong local66 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = dynamicBuffer4.

		    [instruction error - managed method being called is null]
		    Unity.Entities.BufferHeader* local68 = dynamicBuffer4.m_Buffer

		    System.Int32 int324 = .Add(local68) //(T elem)
		    local28 += 1
		    local57 += 8
		endwhile
        

		if ( <= 0)
            goto INSN_1847B9B2B
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.VBloodUnlockTechBuffer> dynamicBuffer5 = .AddBuffer<ProjectM.VBloodUnlockTechBuffer>()

		while (local28 < )
		    ulong local72 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = dynamicBuffer5.

		    [instruction error - managed method being called is null]
		    Unity.Entities.BufferHeader* local74 = dynamicBuffer5.m_Buffer

		    System.Int32 int325 = .Add(local74) //(T elem)
		    local28 += 1
		    local57 += 8
		endwhile
        
		return
		throw new System.NullReferenceException()

		INSN_1847B9B44:



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeSourceComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.BloodConsumeSource>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeSourceComponent
	System.Void .ctor()

		base..ctor()
		return


